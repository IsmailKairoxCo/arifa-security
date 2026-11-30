# Arifaa Pack — Local Security Testing & Hardening Guide

**Target:** your own Arifaa Pack / Kairox stack running on `http://localhost:8000`
**Scope:** localhost only. You own this system, so this is authorized testing.
**Goal:** test the API like an attacker, find real weaknesses, fix them, retest.

> ⚠️ **Rule #1 — stay legal.** Everything here targets `localhost` / `127.0.0.1` on *your* machine.
> Never point these tools or techniques at a server you don't own or don't have **written**
> permission to test. Same tools, but without authorization it's a crime.

---

## 0. What your stack looks like (know the target)

| Thing | Value | Why it matters for testing |
|---|---|---|
| API base URL | `http://localhost:8000` | All HTTP tests hit here |
| Auth | Email + password **+ TOTP MFA**, token-based | You must script login+MFA to get a token |
| Roles | `admin`, `manager`, `md`, `sales` | The basis for access-control tests |
| Two same-role users | `sales1`, `sales2` | **The IDOR/BOLA test pair** |
| Postgres | `127.0.0.1:5432`, per-app roles (`pack_crm_app`…) | Least privilege already partly done — verify it |
| Redis | `127.0.0.1:6379`, **no password** | Check nothing sensitive is reachable |
| Databases | `pack_crm`, `pack_automation`, `pack_agents`, `pack_cms` | Multi-tenant → tenant isolation matters |
| Observability | SigNoz (OTLP) | Your logging/alerting evidence source |
| Binding | every port on `127.0.0.1` only | Good default — confirm it stays that way |

**Test accounts** (from `postman/test-users.json`): `admin`, `manager`, `md`, `sales1`, `sales2`, `lockout`, `nomfa`.
The `sales1` vs `sales2` pair (same role, different owner) is what you use to prove access-control bugs.

---

## 1. Setup — the toolkit (30–45 min, one time)

### Start the app
```bash
cd "d:/ARIFA PACK/aarifa"
docker compose up -d postgres redis
# then run the API (per your LOCAL_DEV docs), e.g.:
uv run kx api        # or however you normally start it
curl -i http://localhost:8000/health   # confirm it's up
```

### Install the tools
| Tool | Purpose | Install |
|---|---|---|
| **Burp Suite Community** | Intercept/modify requests (your main weapon) | portswigger.net |
| **Postman + newman** | You already have collections — reuse them | `npm i -g newman` |
| **sqlmap** | Automated SQL injection testing | `pip install sqlmap` |
| **ffuf** | Endpoint & parameter fuzzing | github.com/ffuf/ffuf |
| **nikto** | Quick web misconfig scan | `apt/choco install nikto` |
| **trivy** | Scan Docker images for CVEs | github.com/aquasecurity/trivy |
| **pip-audit** | Scan Python deps | `pip install pip-audit` |
| **nuclei** | Templated vuln scanning | github.com/projectdiscovery/nuclei |
| **jwt_tool** (if JWT) | Inspect/attack tokens | github.com/ticarpi/jwt_tool |

### Point your browser through Burp
Browser proxy → `127.0.0.1:8080` → install Burp's CA cert → browse the app.
Now every request lands in Burp's **Proxy → HTTP history**. Send interesting ones to **Repeater**.

---

## 2. Reconnaissance — map the attack surface (1–2 hrs)

You can't test what you haven't mapped. Build an endpoint inventory.

1. **Use what you already have.** Your `postman/Arifaa-All-Endpoints.postman_collection.json` *is* an
   API inventory. Export the route list:
   ```bash
   cd "d:/ARIFA PACK/postman"
   node -e "const c=require('./Arifaa-All-Endpoints.postman_collection.json');
     const walk=(i,p='')=>i.forEach(x=>x.item?walk(x.item,p):
       console.log(x.request.method, x.request.url.raw));
     walk(c.item)" | sort -u > endpoints.txt
   ```
2. **Check the OpenAPI schema** (FastAPI auto-generates it):
   ```bash
   curl -s http://localhost:8000/openapi.json > openapi.json
   curl -s http://localhost:8000/docs    # Swagger UI — should this be exposed in prod? (finding)
   ```
3. **Classify each endpoint:** public / needs-auth / needs-admin. This drives every later test.

**Recon findings to note immediately:**
- Is `/docs`, `/redoc`, `/openapi.json` reachable? Fine locally, a **finding** if exposed in production.
- Any endpoint returning stack traces, versions, or internal hostnames?

---

## 3. The attack playbook — test these in order

Work the highest-value classes first. For each, the pattern is:
**baseline request → change one thing → compare response → decide if it's a bug.**

### 3.1 Authentication (`nomfa`, `lockout` accounts exist for this)
- [ ] **Brute force / rate limit:** fire 20 wrong passwords at login. Does the `lockout` user actually lock? Is there a 429? *(No limit = Broken Authentication.)*
- [ ] **MFA bypass:** after password step, can you reach an authenticated endpoint **without** completing TOTP? Try skipping the MFA call. Replay an old TOTP code — is it rejected (codes must be single-use)?
- [ ] **nomfa account:** should a user with MFA disabled be allowed at all? Policy question.
- [ ] **Token lifetime:** does the access token expire? Use one after its stated lifetime — still accepted = bug.
- [ ] **Logout:** after logout, is the old token truly dead?
- [ ] **Password reset:** can you reset another user's password? Is the reset token guessable / reusable?

### 3.2 Access Control — **BOLA/IDOR (your #1 priority)**
This is the single most important test for a multi-tenant CRM.

```
1. Log in as sales1 → note a resource you own, e.g. GET /api/v1/clients/{A}  → 200
2. Log in as sales2 → GET /api/v1/clients/{A}  (sales1's object)
   • 200 + data  → ❌ BOLA / horizontal privilege escalation
   • 403 / 404    → ✅ correct
```
- [ ] Repeat for **every** object type: clients, orders, quotes, documents, uploads, messages.
- [ ] Test **all verbs**, not just GET: can `sales2` **PATCH** or **DELETE** `sales1`'s object?
- [ ] **Vertical escalation:** as `sales`, call an admin-only route (`/admin/...`, user management, settings). 403 expected.
- [ ] **Tenant isolation:** can a user from one company/tenant read another tenant's data? (Multi-DB `pack_*` → this is critical.) Change any tenant/company identifier in the request.
- [ ] **Mass assignment / BOPLA:** in a PATCH body, add fields you shouldn't control:
  ```json
  PATCH /api/v1/users/me
  {"role":"admin","is_verified":true,"owner_id":"<someone-else>"}
  ```
  If any extra field "sticks," the input schema is too permissive.

### 3.3 Injection
- [ ] **SQL injection** (you use async SQLAlchemy — mostly parameterized, but check raw queries/filters/sort params):
  ```bash
  sqlmap -u "http://localhost:8000/api/v1/clients?search=test" \
    --headers="Authorization: Bearer <token>" --batch --level=2 --risk=2
  ```
  Also test `order_by`, `sort`, `filter` params manually: `?sort=name;DROP` style.
- [ ] **NoSQL/Redis:** any user input used in a Redis key or Lua? (usually low, but note it)
- [ ] **Command/template injection:** anywhere input feeds a shell, filename, or template.

### 3.4 SSRF (high value — you're on AWS/cloud with R2 storage)
Any endpoint that **fetches a URL you supply** (webhooks, image-from-URL, callbacks, WhatsApp/CMS integrations):
```
POST ... {"url":"http://169.254.169.254/latest/meta-data/"}   # cloud metadata
POST ... {"url":"http://localhost:5432"}                      # internal port scan
POST ... {"url":"http://redis:6379"}                          # internal service
```
If the server fetches these, that's **SSRF** → can lead to cloud credential theft. *Fix: allowlist domains, block private IP ranges.*

### 3.5 File upload (you have `test-media/` → upload endpoints exist)
- [ ] Upload a `.php`/`.html`/`.svg` renamed as `.jpg` — is content validated, or just the extension?
- [ ] Upload an SVG with embedded `<script>` — stored XSS when viewed?
- [ ] Oversized file — is there a size cap? (Unrestricted Resource Consumption)
- [ ] Can you access another user's uploaded file by guessing/altering its URL/ID? (IDOR on storage)
- [ ] Path traversal in filename: `../../etc/passwd`.

### 3.6 XSS (mostly a concern for the CMS / frontend)
- [ ] Store `<script>alert(document.cookie)</script>` in any text field (client name, note, message), then view it in the CMS/CRM UI. Does it execute? → **Stored XSS**.
- [ ] Reflected: inject into query params echoed back in responses/errors.
- [ ] Check responses set `Content-Type: application/json` (not `text/html`) so payloads don't render.

### 3.7 Rate limiting & resource abuse (OWASP API4)
- [ ] Request a list endpoint with `?limit=100000` or `?page_size=999999` — is there a max?
- [ ] Hammer an expensive endpoint (search, export, AI/agent call) — any throttling?
- [ ] Trigger many emails/SMS/WhatsApp sends — abuse of a "sensitive business flow"?

### 3.8 Security misconfiguration
- [ ] **CORS:** does the API reflect any `Origin` and allow credentials?
  ```bash
  curl -s -i http://localhost:8000/api/v1/clients \
    -H "Origin: https://evil.com" | grep -i access-control
  ```
  Reflecting `evil.com` + `Allow-Credentials: true` = serious bug.
- [ ] **Security headers:** check for `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options`/CSP.
- [ ] **Error leakage:** force a 500 (bad JSON, wrong type) — do you get a stack trace / SQL / file paths?
- [ ] **Verbose auth errors:** does "user not found" differ from "wrong password"? (user enumeration)
- [ ] `nikto -host http://localhost:8000` for a quick sweep.

### 3.9 Secrets & data exposure
- [ ] Grep your own repo for committed secrets:
  ```bash
  cd "d:/ARIFA PACK"
  git log -p | grep -iE "password|secret|api[_-]?key|token" | head
  # and ensure .env is gitignored (it must be)
  ```
- [ ] Do API responses over-return data (password hashes, internal IDs, other users' fields)?
- [ ] Is the JWT/token payload leaking sensitive claims? (base64-decode it)

---

## 4. Infrastructure & container tests

### Postgres (verify least privilege — the key question)
> *"If the app account is compromised, what can it reach?"*
```bash
# Connect as the app role, NOT postgres superuser
docker exec -it <pg_container> psql -U pack_crm_app -d pack_crm
# Then probe:
\du                      -- roles & their attributes
SELECT * FROM pg_user;   -- can app role see too much?
DROP TABLE clients;      -- should FAIL for an app role
\c pack_automation       -- can crm_app reach another tenant's DB? should FAIL
```
- [ ] App role must **not** be superuser, must **not** have DROP/DDL, must not cross into other `pack_*` DBs.
- [ ] Postgres reachable only on `127.0.0.1` — confirm `KX_DEV_BIND` isn't `0.0.0.0`.

### Redis
```bash
redis-cli -h 127.0.0.1 ping          # no password = anyone local can read it
redis-cli -h 127.0.0.1 keys '*'      # what's stored? sessions? tokens? PII?
```
- [ ] Nothing sensitive (tokens, PII) sitting unprotected in Redis. Add a password for any non-local exposure.

### Docker images
```bash
cd "d:/ARIFA PACK/aarifa"
trivy image kairox/app:local          # CVEs in base image & packages
pip-audit                             # Python dependency CVEs
```
- [ ] Container runs as **non-root** (your compose uses `read_only: true` + tmpfs — good; confirm `USER`).
- [ ] No secrets baked into image layers (`docker history kairox/app:local`).
- [ ] `docker.sock` is **not** mounted into any container.

### Network binding (the M12 lesson in your compose)
```bash
# Windows:
netstat -ano | findstr LISTENING | findstr "5432 6379 8000"
```
- [ ] Every port shows `127.0.0.1:`, never `0.0.0.0:`. (Your compose comment already documents why — verify it holds.)

---

## 5. Reporting — turn findings into fixes

For **every** confirmed issue, write one block (this is the exact format from your roadmap's Phase 12):

```
Finding:     BOLA on GET /api/v1/clients/{id}
Severity:    High
Endpoint:    GET /api/v1/clients/{id}
Evidence:    sales2's token returned sales1's client 01a1f23e-... (attach request/response)
Impact:      Any sales user can read every other sales user's clients — full CRM data exposure
Reproduce:   1. Login sales1, note client ID X
             2. Login sales2, GET /api/v1/clients/X with sales2 token
             3. 200 + sales1's data returned
Fix:         Filter every query by owner/tenant: .where(Client.owner_id == current_user.id)
             Add an authorization dependency on the route, deny by default.
Retest:      ✅ After fix returns 404; verified 2026-xx-xx
```

**Severity guide:** Critical = full account/data takeover or RCE · High = cross-user data access, auth bypass · Medium = misconfig with real impact · Low = info leak, missing header.

Keep all findings in one tracking doc under `reports/`.

---

## 6. Enhance security — the fixes (map each to a finding)

| Weakness | Fix in your stack |
|---|---|
| BOLA/IDOR | Ownership + tenant filter on **every** query; a reusable FastAPI auth dependency; deny by default |
| Mass assignment | Separate Pydantic **input** schemas; never bind request body straight to the ORM model |
| Broken function-level auth | Role dependency on admin routes (`Depends(require_role("admin"))`) |
| Weak auth | Rate limit login, lock after N fails (you have `lockout` — ensure it works), single-use TOTP, short token TTL + refresh rotation |
| SQL injection | Keep everything parameterized; never f-string user input into queries; validate `sort`/`filter` against an allowlist |
| SSRF | Allowlist outbound domains; block `169.254.169.254`, `localhost`, private ranges; no raw user URLs to `fetch` |
| File upload | Validate real content (magic bytes), re-name files, store in R2 outside web root, cap size, never execute |
| XSS | JSON responses + `nosniff`; output-encode in the CMS/frontend; CSP header |
| CORS | Explicit origin allowlist, never reflect arbitrary `Origin` with credentials |
| Misconfig | Disable `/docs` in prod, generic error messages, add security headers, no debug mode |
| Secrets | Keep `.env` out of git; use a secrets manager on the server; rotate anything ever committed |
| Resource abuse | Max page size, rate limits, upload caps |
| DB privilege | Confirm `pack_*_app` roles are minimal; app never connects as `postgres` |
| Logging | Log auth failures + access-control denials to **SigNoz**, alert on spikes (closes the "logging failures" gap) |

**Workflow:** fix → **retest the exact same request** → mark finding ✅ in the report. A fix isn't done until the retest passes.

---

## 7. Suggested order for your first full pass

1. **Day 1 — Recon:** build `endpoints.txt`, pull `openapi.json`, classify routes, wire up Burp.
2. **Day 2 — Access control:** BOLA/IDOR with `sales1`/`sales2`, vertical escalation, tenant isolation. *(Highest payoff.)*
3. **Day 3 — Auth & MFA:** rate limit, lockout, MFA bypass, token lifetime, password reset.
4. **Day 4 — Injection, SSRF, uploads, XSS.**
5. **Day 5 — Misconfig, CORS, headers, error leakage, rate limits.**
6. **Day 6 — Infra:** Postgres privileges, Redis, trivy/pip-audit, network binding.
7. **Day 7 — Report + fix + retest**, then re-run the whole pass.

Automate the regression part with **newman** (your Postman collections) so every fix is re-checked on each run.

---

### One-line reminders
- Change **one thing** per request; compare to the baseline.
- A `500` or an extra field that "sticks" is often where the real bug is.
- Same role, different user (`sales1`/`sales2`) is your sharpest access-control probe.
- Fix → retest the identical request → only then mark it closed.
- Everything stays on `localhost`. You own it; keep it that way.

---
---

# APPENDIX A — The complete tool & package arsenal

This is the full kit real security teams and pentesters install. You do **not** need all of it — the
⭐ items are what you'll actually use for Arifaa Pack. The rest is "what the industry uses" so you know
the landscape. Everything targets **your own localhost**.

## A0. The base platform — pick ONE way to run the tools

| Option | What it is | Who uses it | How |
|---|---|---|---|
| ⭐ **Install tools on Windows directly** | Just add the tools you need | Fine for API testing | `winget`/`choco`/`pip`/`npm` per tool below |
| ⭐ **WSL2 + Ubuntu** | Real Linux on Windows | Most pros on Windows | `wsl --install -d Ubuntu` then `apt install` |
| **Kali Linux (VM or WSL)** | Distro with ~600 tools pre-installed | Pentesters' default | VMware/VirtualBox ISO, or `wsl --install kali-linux` |
| **Parrot Security OS** | Lighter Kali alternative | Privacy/pentest folks | VM ISO |
| **Docker for tools** | Run a tool as a container, no install | CI & clean environments | `docker run` per tool |

> **Recommendation for you:** install **WSL2 Ubuntu**, then `sudo apt install kali-linux-headless` or add
> the Kali repo — you get the Linux toolchain without a full VM. Keep Burp + Postman native on Windows.

```powershell
# Windows package managers (run once):
winget install --id Chocolatey.Chocolatey    # or install choco manually
wsl --install -d Ubuntu                        # WSL2 Linux
```

---

## A1. Reconnaissance & discovery (map the target)

| Tool | Purpose | Install |
|---|---|---|
| ⭐ **nmap** | Port/service/version scan | `choco install nmap` / `apt install nmap` |
| **masscan** | Very fast port scanner | `apt install masscan` |
| ⭐ **httpx** (ProjectDiscovery) | Probe live HTTP services | `go install github.com/projectdiscovery/httpx/cmd/httpx@latest` |
| **naabu** | Fast port scanner (PD) | `go install .../naabu@latest` |
| **subfinder / amass** | Subdomain enumeration (for real domains) | `go install .../subfinder`, `apt install amass` |
| **dnsx** | DNS toolkit | `go install .../dnsx@latest` |
| **whatweb / Wappalyzer** | Fingerprint the tech stack | `apt install whatweb` / browser ext |
| ⭐ **gobuster / ffuf / feroxbuster** | Directory & endpoint brute-force | `apt install gobuster`; `go install .../ffuf`; `cargo install feroxbuster` |
| **SecLists** | Wordlists for everything above | `git clone github.com/danielmiessler/SecLists` |

```bash
nmap -sV -sC -p- 127.0.0.1                      # full service scan of your box
ffuf -u http://localhost:8000/api/v1/FUZZ -w SecLists/Discovery/Web-Content/api/api-endpoints.txt
```

---

## A2. The web/API attack proxy (your core weapon)

| Tool | Purpose | Notes |
|---|---|---|
| ⭐ **Burp Suite Community** | Intercept, Repeater, Intruder, Decoder | Free; the #1 web tool |
| **Burp Suite Professional** | + active scanner, extensions | Paid (~$450/yr); what companies buy |
| ⭐ **OWASP ZAP** | Free full alternative to Burp Pro (has an active scanner) | `choco install zap` — great free scanner |
| **Caido** | Modern Burp alternative (Rust) | caido.io |
| **mitmproxy** | Scriptable CLI proxy | `pip install mitmproxy` |
| **Postman + newman** | ⭐ You already have collections → regression testing | `npm i -g newman` |

Burp extensions pros load (BApp Store): **Autorize** (auto BOLA/authz testing ⭐), **JWT Editor**,
**Param Miner**, **Logger++**, **Active Scan++**, **Turbo Intruder**.

> **Autorize is gold for you:** it replays every request with `sales2`'s token automatically and flags
> any that still succeed → finds BOLA/IDOR across your whole API in one browse-through.

---

## A3. Vulnerability scanners

| Tool | Scans for | Install |
|---|---|---|
| ⭐ **nuclei** | Templated CVEs/misconfigs (huge community template set) | `go install .../nuclei@latest` |
| ⭐ **OWASP ZAP** | Full web app scan | see above |
| **Nikto** | Quick web server misconfig | `apt install nikto` |
| **Nessus (Essentials)** | Network vuln scanner (free ≤16 IPs) | tenable.com |
| **OpenVAS / Greenbone** | Open-source network scanner | `apt install openvas` |
| **Wapiti** | Web app scanner | `pip install wapiti3` |
| **Nuclei + httpx combo** | Pipe live hosts into templates | PD toolchain |

```bash
nuclei -u http://localhost:8000 -t ~/nuclei-templates/
zap-cli quick-scan --self-contained http://localhost:8000
```

---

## A4. Injection & specialized exploitation

| Tool | Purpose |
|---|---|
| ⭐ **sqlmap** | Automated SQL injection (`pip install sqlmap`) |
| **NoSQLMap** | NoSQL injection |
| **commix** | Command injection |
| **tplmap** | Server-side template injection |
| **XSStrike / dalfox** | XSS discovery (`go install .../dalfox`) |
| **SSRFmap / Gopherus** | SSRF exploitation (relevant to your cloud/R2 setup) |
| **jwt_tool** | JWT tampering/cracking (`git clone .../jwt_tool`) |
| **ffuf / wfuzz** | Parameter & auth fuzzing |

---

## A5. Password, hash & auth attacks (test your login/MFA)

| Tool | Purpose | Install |
|---|---|---|
| ⭐ **hydra** | Online brute-force (login forms, SSH) | `apt install hydra` |
| **medusa / patator** | Alternative brute-forcers | `apt install medusa` |
| ⭐ **hashcat** | GPU hash cracking (test your bcrypt strength) | `choco install hashcat` |
| **john (John the Ripper)** | CPU hash cracking | `apt install john` |
| **CeWL** | Build wordlists from a site | `apt install cewl` |
| **Hashid / hash-identifier** | Identify hash type | `pip install hashid` |

```bash
# Test your login rate-limit/lockout (your 'lockout' user):
hydra -l lockout@example.com -P rockyou.txt localhost -s 8000 http-post-form \
  "/api/v1/auth/login:email=^USER^&password=^PASS^:Invalid"
```

---

## A6. Network & traffic analysis

| Tool | Purpose |
|---|---|
| ⭐ **Wireshark** | Packet capture/analysis (`choco install wireshark`) |
| **tcpdump** | CLI packet capture (`apt install tcpdump`) |
| **tshark** | Wireshark CLI |
| **netcat (nc) / socat** | Raw connections, listeners |
| **Responder** | LLMNR/NBT-NS poisoning (internal networks) |
| **bettercap / ettercap** | MITM on a LAN |

---

## A7. Infrastructure, container & cloud security (your Docker/Postgres/AWS)

| Tool | Scans | Install |
|---|---|---|
| ⭐ **Trivy** | Docker image + filesystem + IaC CVEs | `choco install trivy` |
| **Grype** | Container CVE scanner | `brew/scoop install grype` |
| **Dockle** | Dockerfile/image best-practice linter | github release |
| **Docker Bench for Security** | CIS Docker benchmark | `git clone .../docker-bench-security` |
| **kube-bench / kube-hunter** | Kubernetes (if you move there) | — |
| ⭐ **Prowler** | AWS security audit (hundreds of checks) | `pip install prowler` |
| **ScoutSuite** | Multi-cloud audit | `pip install scoutsuite` |
| **Pacu** | AWS exploitation framework | `pip install pacu` |
| **CloudSploit** | Cloud config scanning | npm |
| ⭐ **Lynis** | Linux/Ubuntu server hardening audit | `apt install lynis` |

```bash
trivy image kairox/app:local                    # your app image
trivy fs "d:/ARIFA PACK/aarifa"                 # repo + IaC misconfigs
prowler aws                                      # when you audit the AWS side
lynis audit system                               # on the Ubuntu EC2 host
```

---

## A8. Secrets & code scanning (SAST / supply chain)

| Tool | Finds | Install |
|---|---|---|
| ⭐ **gitleaks** | Secrets in git history | `choco install gitleaks` |
| **trufflehog** | Secrets (with verification) | `pip install trufflehog` |
| ⭐ **pip-audit** | Vulnerable Python deps | `pip install pip-audit` |
| **safety** | Python dep CVEs | `pip install safety` |
| ⭐ **npm audit / osv-scanner** | JS deps (your Next.js CMS/CRM/frontend) | built-in / `go install .../osv-scanner` |
| ⭐ **Semgrep** | Static code analysis (SAST) for Python/JS | `pip install semgrep` |
| **Bandit** | Python-specific SAST | `pip install bandit` |
| **CodeQL** | Deep SAST (GitHub) | gh CLI |
| **Snyk** | Commercial dep+code+container (free tier) | `npm i -g snyk` |
| **Dependency-Track / OWASP Dependency-Check** | SBOM & supply chain | — |

```bash
gitleaks detect --source "d:/ARIFA PACK"
semgrep --config auto aarifa/
bandit -r aarifa/apps/arifaa-pack/src
cd frontend && npm audit
```

---

## A9. Frameworks & exploitation platforms (the "company-grade" kit)

| Tool | Purpose | Note |
|---|---|---|
| **Metasploit Framework** | Exploit/payload framework | `apt install metasploit-framework` — learn *after* the web stuff |
| **sliver / Cobalt Strike** | C2 (red team) | Cobalt Strike is paid/enterprise; out of scope for you now |
| **Impacket** | Windows/AD protocol toolkit | `pip install impacket` |
| **BloodHound** | Active Directory attack paths | for AD environments |
| **CrackMapExec / NetExec** | AD/network swiss-army | — |
| **Exploit-DB / searchsploit** | Public exploit database | `apt install exploitdb` |

> These are what full-scope pentest firms use for internal/AD/network engagements. For an API on
> localhost you won't touch most of them yet — they belong to later phases of your roadmap.

---

## A10. Reporting, tracking & collaboration (what teams actually use)

| Tool | Purpose |
|---|---|
| **Dradis / Faraday / PlexTrac** | Pentest reporting & collaboration platforms |
| **Serpico / Ghostwriter** | Report generation |
| **CVSS calculator** (first.org) | Standardized severity scoring |
| **DefectDojo** | Vulnerability management (track findings over time) ⭐ open-source |
| **OWASP Threat Dragon** | Threat modeling diagrams |
| **Obsidian / CherryTree / Notion** | Note-taking during engagements |

For you, a markdown file in `reports/` + **DefectDojo** (if you want a dashboard) is plenty.

---

## A11. Learning / practice targets (hack these legally, not just your app)

| Target | What it teaches |
|---|---|
| ⭐ **PortSwigger Web Security Academy** | Free labs for every web vuln (your roadmap's main source) |
| **OWASP Juice Shop** | Deliberately vulnerable app — `docker run bkimminich/juice-shop` |
| **DVWA** | Damn Vulnerable Web App |
| **crAPI** | Deliberately vulnerable **API** (perfect match for you) — `docker compose up` |
| **VAmPI** | Vulnerable REST API |
| **HackTheBox / TryHackMe** | Guided hacking labs |
| **VulnHub** | Downloadable vulnerable VMs |

> **Do this:** `docker run -d -p 3000:3000 bkimminich/juice-shop` and practice your Burp workflow there
> first — breaking an app *designed* to be broken builds the instinct before you test Arifaa.

---

## A12. The minimal install list for YOUR project (start here)

Don't boil the ocean. Install exactly this, in this order:

```powershell
# --- Windows (native) ---
winget install Chocolatey.Chocolatey
choco install -y nmap wireshark trivy gitleaks
# Burp Suite Community  -> download from portswigger.net
# Postman               -> you already have it

# --- Python tools ---
pip install sqlmap semgrep bandit pip-audit prowler

# --- Node tools (regression + JS deps) ---
npm i -g newman osv-scanner

# --- WSL2 Ubuntu for the rest ---
wsl --install -d Ubuntu
# then inside Ubuntu:
sudo apt update && sudo apt install -y nikto hydra ffuf gobuster lynis
go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest

# --- A safe practice target ---
docker run -d -p 3000:3000 bkimminich/juice-shop
```

**That's the whole kit for an API/web pentest of Arifaa Pack.** Burp + sqlmap + nuclei + Autorize
(for BOLA) + trivy/gitleaks/semgrep/pip-audit (for the code & containers) covers 95% of what you'll find.

---

## A13. How the tools map to the workflow (one glance)

```
RECON          nmap, ffuf, httpx, OpenAPI export       →  endpoint inventory
INTERCEPT      Burp Suite / ZAP                         →  see & modify every request
ACCESS CONTROL Burp Autorize (sales1 vs sales2)         →  BOLA/IDOR  ★ your #1
AUTH/MFA       hydra, jwt_tool, manual Repeater         →  brute force, token, MFA bypass
INJECTION      sqlmap, dalfox, commix, SSRFmap          →  SQLi / XSS / SSRF
SCAN           nuclei, ZAP, nikto                       →  known CVEs & misconfig
CODE (SAST)    semgrep, bandit, gitleaks                →  bugs & secrets in source
DEPENDENCIES   pip-audit, npm audit, osv-scanner, trivy →  supply-chain CVEs
CONTAINER/CLOUD trivy, dockle, prowler, lynis           →  Docker/AWS/Ubuntu hardening
REPORT         markdown + CVSS + DefectDojo             →  Finding/Severity/Fix/Retest
```

Each row = one phase of Section 3–6 above. Install a row's tools only when you reach that phase.
