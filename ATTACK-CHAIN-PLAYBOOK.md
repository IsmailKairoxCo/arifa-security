# Arifaa Pack — Attacker's Kill-Chain Playbook (Local, Authorized)

**What this is:** the same steps a real attacker follows to go from "I found your site" to
"I own your server," walked end-to-end against **your own** Arifaa Pack stack on `localhost`, so you
can run each step, see what succeeds, and close it.

**Target:** `http://localhost:8000` (FastAPI) + Postgres + Redis + Docker, on your own Windows machine.

> ⚠️ **Authorization & law.** This only stays legal because the target is *your* machine. The moment any
> of this points at a system you don't own and don't have **written** permission to test, it's a crime
> (unauthorized access). Keep it on `localhost`. Never run the "takeover / persistence" steps against
> anything you don't own.

> **Reality check.** "Take over the website like a hacker" is not one magic tool — it's a *chain*. Each
> link only works if the previous one found a weakness. A well-built app breaks the chain early, and
> yours already does several things right (per-app DB roles, read-only containers, 127.0.0.1 binding).
> The value here is finding **where the chain can advance** and cutting it.

---

## The kill chain (the 7 phases)

```
1 RECON        → map everything reachable
2 ACCESS       → get a foothold (a valid session / token, or an unauth endpoint)
3 EXPLOIT      → turn the foothold into data or code (BOLA, injection, upload, SSRF)
4 ESCALATE     → go from low user → admin, or app → database
5 LATERAL       → reach other services (Postgres, Redis, S3, mail) from the app
6 TAKEOVER      → code execution / full data control ("own it")
7 PERSIST/EXFIL → keep access, pull data out
                 ───────────────────────────────
   DEFEND        every phase has a "cut the chain here" box
```

An attacker needs to win **every** phase. You need to block **any one** of them. That asymmetry is your advantage.

---

# PHASE 0 — Build the attack box (install once)

Pick WSL2 Ubuntu for the Linux tools, keep Burp + Postman native on Windows.

```powershell
# Windows side
winget install --id Chocolatey.Chocolatey
choco install -y nmap wireshark trivy gitleaks jq curl
# Burp Suite Community  -> portswigger.net/burp/communitydownload
wsl --install -d Ubuntu
```
```bash
# Inside WSL2 Ubuntu
sudo apt update && sudo apt install -y nmap nikto hydra ffuf gobuster sqlmap \
     netcat-openbsd postgresql-client redis-tools jq python3-pip git
pipx install sqlmap semgrep  2>/dev/null || pip3 install sqlmap semgrep
# ProjectDiscovery suite (recon/scan)
sudo apt install -y golang-go
go install github.com/projectdiscovery/httpx/cmd/httpx@latest
go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
# A safe punching bag to practice the whole chain on first:
docker run -d -p 3000:3000 bkimminich/juice-shop
```

**Per-phase tool map (what each link in the chain needs):**

| Phase | Primary tools | Package / install |
|---|---|---|
| 1 Recon | nmap, httpx, ffuf, gobuster, your OpenAPI | `apt install nmap ffuf gobuster`, `go install httpx` |
| 2 Access | Burp Suite, Postman/newman, hydra | Burp (native), `apt install hydra`, `npm i -g newman` |
| 3 Exploit | Burp Repeater, sqlmap, Autorize ext, curl | `apt install sqlmap`; Burp BApp "Autorize" |
| 4 Escalate | Burp, jwt_tool, psql | `git clone jwt_tool`, `apt install postgresql-client` |
| 5 Lateral | psql, redis-cli, netcat, SSRFmap | `apt install redis-tools netcat-openbsd` |
| 6 Takeover | sqlmap `--os-shell`, msfvenom, netcat | `apt install metasploit-framework` (later) |
| 7 Persist/Exfil | curl, psql `COPY`, gitleaks | already installed |

---

# PHASE 1 — Reconnaissance

**Goal:** know every door before knocking.

```bash
# 1. What ports/services are live on your box
nmap -sV -sC -p- 127.0.0.1

# 2. What the API exposes (FastAPI hands you the whole map for free)
curl -s http://localhost:8000/openapi.json | jq '.paths | keys[]'   # every route
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/docs # Swagger exposed?

# 3. Brute-force hidden paths the schema doesn't list
ffuf -u http://localhost:8000/FUZZ -w /usr/share/wordlists/dirb/common.txt -mc 200,301,401,403
gobuster dir -u http://localhost:8000 -w /usr/share/seclists/Discovery/Web-Content/api/api-endpoints.txt
```

**What you're hunting:** admin routes, `/debug`, `/metrics`, old `/v0` endpoints, anything returning
200 without a token.

> 🛡️ **Cut the chain:** disable `/docs` `/redoc` `/openapi.json` in production; return uniform 404 for
> unknown paths; don't ship `/metrics` or debug routes on the public listener.

---

# PHASE 2 — Initial Access (get a foothold)

**Goal:** a valid token, or any endpoint that acts without one.

**2a. Credential attack (your `lockout` user is built to test this):**
```bash
# Does login rate-limit / lock out? If this ever succeeds or never 429s, that's the finding.
hydra -l lockout@example.com -P /usr/share/wordlists/rockyou.txt \
  127.0.0.1 -s 8000 http-post-form \
  "/api/v1/auth/login:email=^USER^&password=^PASS^:Invalid credentials"
```

**2b. The legitimate way (you have test creds) — then attack from inside:**
```bash
# Normal login + MFA to get a real token (you own these accounts)
curl -s -X POST http://localhost:8000/api/v1/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"sales1@example.com","password":"TestPass-2026!"}'
# complete TOTP step, capture the access token -> use it in every later phase
```

**2c. MFA bypass probe:** after the password step, try an authenticated endpoint **before** doing TOTP.
Reaches data = broken MFA gate. Replay a used TOTP code = should be rejected.

> 🛡️ **Cut the chain:** rate-limit + lockout on login (verify `lockout` actually locks), single-use
> TOTP codes, no authenticated route reachable before MFA completes, generic "invalid credentials"
> (no user-enumeration), short access-token TTL.

---

# PHASE 3 — Exploitation (foothold → data/code)

This is where most CRM breaches actually happen. **BOLA is your #1.**

**3a. BOLA / IDOR — the money shot for a multi-tenant CRM:**
```bash
# As sales1, note an object you own:
curl -s http://localhost:8000/api/v1/clients/<A> -H "Authorization: Bearer $SALES1" | jq .id
# As sales2, request sales1's object:
curl -s -o /dev/null -w "%{http_code}\n" \
  http://localhost:8000/api/v1/clients/<A> -H "Authorization: Bearer $SALES2"
#   200 -> OWNED (horizontal takeover)   403/404 -> safe
```
Automate it across the whole API with **Burp → Autorize** (load `sales2`'s token, browse as `sales1`,
it flags every request that still succeeds). Repeat for orders, quotes, uploads, messages — and for
**PATCH/DELETE**, not just GET.

**3b. Mass assignment (privilege escalation via a field):**
```bash
curl -s -X PATCH http://localhost:8000/api/v1/users/me \
  -H "Authorization: Bearer $SALES1" -H 'Content-Type: application/json' \
  -d '{"role":"admin","is_verified":true}'
# Re-read your profile. Did role change? -> you just made yourself admin.
```

**3c. SQL injection (you use async SQLAlchemy — check raw/sort/filter params):**
```bash
sqlmap -u "http://localhost:8000/api/v1/clients?search=x&sort=name" \
  --headers="Authorization: Bearer $SALES1" --batch --level=3 --risk=2 --dbms=postgresql
```

**3d. File upload → web shell (you have upload endpoints / `test-media/`):**
upload `shell.php` renamed `.jpg`, SVG with `<script>`, oversized file, `../../` in the filename.

**3e. SSRF (high value — you're cloud/R2):** any "fetch this URL" endpoint →
`http://169.254.169.254/latest/meta-data/` (cloud creds), `http://redis:6379`, `http://postgres:5432`.

> 🛡️ **Cut the chain:** ownership+tenant filter on **every** query (`WHERE owner_id = current_user`);
> separate Pydantic input schemas (no mass assignment); parameterized queries + allowlisted sort/filter;
> validate upload content by magic bytes, store in R2, never execute; SSRF allowlist + block private IPs.

---

# PHASE 4 — Privilege Escalation

**Goal:** low user → admin, or app → DB owner.

- **Vertical:** as `sales`, call `/api/v1/admin/*`, user-management, platform settings. Any 200 = broken
  function-level authorization.
- **Token/JWT tampering:** decode the token (`jwt_tool <token>`), try `alg:none`, swap the user id, weak
  signing secret. If the server accepts a tampered token, that's full impersonation.
- **Horizontal → vertical:** chain a BOLA that exposes an admin's object + a mass-assignment to flip your role.

> 🛡️ **Cut the chain:** role dependency on every admin route (`Depends(require_role("admin"))`), verify
> JWT signature + algorithm server-side, reject `alg:none`, strong signing key in a secret store.

---

# PHASE 5 — Lateral Movement (reach the backend services)

**Goal:** from the app box, pivot to the data stores. This is why "least privilege" matters.

```bash
# Postgres: connect as the APP role (not postgres) and test its limits
psql "postgresql://pack_crm_app:dev@127.0.0.1:5432/pack_crm"
  \du                    -- is the app role a superuser? (it must NOT be)
  DROP TABLE clients;    -- must FAIL
  \c pack_automation     -- cross-tenant DB hop; must FAIL

# Redis: you flagged it on 0.0.0.0:6380 — anyone on the LAN can try this
redis-cli -h 127.0.0.1 -p 6380 ping
redis-cli -h 127.0.0.1 -p 6380 keys '*'    # sessions? tokens? PII sitting here?

# S3 mock / mail — reachable from the app network? enumerate buckets, open relays.
```

> 🛡️ **Cut the chain (you're mostly here already):** app connects only as `pack_*_app` (minimal grants,
> no DDL, no superuser), each package only its own DB, **Redis bound to 127.0.0.1 + password**, services
> on an internal Docker network, not published to the host unless required.

**⚠️ Live finding in your stack:** `redis` is published on `0.0.0.0:6380` (all interfaces, no password)
while everything else is `127.0.0.1`. That's a real Phase-5 door. Fix in `docker-compose.yml`:
```yaml
redis:
  ports:
    - "127.0.0.1:6380:6379"      # not 0.0.0.0
  command: ["redis-server","--requirepass","${KX_REDIS_PASSWORD}", ...]
```

---

# PHASE 6 — Takeover ("own it")

**Goal:** code execution or full data control. Only reachable if an earlier phase gave a lever.

Realistic paths **for this stack**:
- **SQLi → DB takeover:** if Phase 3c found injection, `sqlmap ... --os-shell` / `--sql-shell` or read/
  write files via Postgres (`COPY ... TO PROGRAM` if the role is over-privileged). Blocked by: no
  injection + minimal DB role.
- **Upload → web shell → RCE:** if Phase 3d stored and executed a shell. Blocked by: read-only container,
  no execution of uploads, R2 storage.
- **SSRF → cloud metadata → IAM creds → cloud account.** Blocked by: metadata v2 / allowlist.
- **Container escape:** only if `docker.sock` is mounted or the container runs privileged. Yours is
  `read_only: true` with tmpfs — good; confirm no `docker.sock` mount and non-root `USER`.

> 🛡️ **Cut the chain:** this phase is *downstream* — if Phases 2–5 hold, there's nothing to stand on.
> That's the point of defense-in-depth. Also: `trivy image kairox/app:local` for CVEs that grant RCE.

---

# PHASE 7 — Persistence & Exfiltration

**Goal (attacker):** keep access and steal data. **Goal (you):** make sure it would be *noticed*.

- **Persistence:** rogue admin user, extra API token/key, a scheduled job, an added SSH key (server).
- **Exfil:** `psql ... -c "COPY (SELECT * FROM clients) TO STDOUT CSV"`, dump via an over-returning API,
  pull files from storage.
- **Covering tracks:** deleting logs.

> 🛡️ **Cut the chain:** this is what your **SigNoz** logging is for. Log + **alert** on: auth failures,
> access-control denials (403 spikes), new admin/user creation, token issuance, bulk reads/exports.
> "Logging & Alerting Failures" is an OWASP 2025 category precisely because this phase goes unseen.
> Also: `gitleaks detect` so a stolen repo doesn't hand over `.env` secrets.

---

# Putting it together — a one-session run order

1. **Phase 1** — `nmap`, pull `openapi.json`, `ffuf` for hidden routes. (30 min)
2. **Phase 2** — log in as `sales1`/`sales2`, grab tokens; `hydra` the `lockout` user. (30 min)
3. **Phase 3** — Burp **Autorize** for BOLA across all routes; mass-assignment PATCH; `sqlmap` on list
   params; one upload test. *(This is where you'll find the most.)* (2–3 hrs)
4. **Phase 4** — admin routes as `sales`; `jwt_tool` on the token. (1 hr)
5. **Phase 5** — `psql` as `pack_crm_app`; `redis-cli` on `:6380`. (1 hr)
6. **Phases 6–7** — only chase if 3–5 gave a lever; otherwise note "chain broken here." (as needed)
7. **Write it up** — one Finding block each (Finding/Severity/Evidence/Reproduce/Fix/Retest), fix,
   **retest the identical request**, mark ✅.

**First thing to actually do:** practice the whole chain on **Juice Shop** (`localhost:3000`) once —
it's *designed* to fall — so the muscle memory is there before you test Arifaa. Then the single
highest-value real test is **Phase 3a BOLA with Burp Autorize** against your CRM.

---

### The honest summary
- There is no "one package that takes over a website." Takeover is a **chain**; tools just help you test
  each link.
- For your stack the realistic links are **BOLA, mass assignment, auth/MFA gaps, and the exposed Redis** —
  not exotic RCE. Fix those and the chain breaks at Phase 3–5, so Phases 6–7 never happen.
- Every offensive step above has a defensive twin. Run the attack, then apply the 🛡️ box. That loop —
  attack → observe → fix → retest — *is* the job.

See also: `security/SECURITY-TESTING-GUIDE.md` (the full checklist + tool arsenal this playbook draws on).
