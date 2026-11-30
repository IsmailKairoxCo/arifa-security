# Attacker Workstation — Tools, Install & Full Workflow

**Companion to:** `SECURITY-TESTING-GUIDE.md`
**Target:** your own Arifaa Pack stack on `http://localhost:8000` (Windows 11 host)
**Purpose:** set up a real pentester toolkit and follow the same workflow a professional uses to find loopholes.

> ⚠️ **Authorization:** this is *your* machine and *your* app on localhost. That's what makes it legal.
> Never run any of this against a system you don't own without **written** permission.

---

## Part A — How a "cyber person" actually works (the mindset)

A pentester isn't random. They follow a repeatable loop:

```
RECON ──▶ MAP ──▶ ATTACK ──▶ EXPLOIT ──▶ DOCUMENT ──▶ FIX ──▶ RETEST
  │        │        │          │           │
 what     list     poke       prove       write it
 exists   routes   inputs     impact       down
```

The core move, repeated thousands of times: **take one working request, change exactly one thing, send it, compare the response.** Loopholes live in the difference between what you expected and what came back.

---

## Part B — Install the toolkit (Windows 11)

You have two good options. **Option 1 (recommended)** keeps your app on Windows and runs the hacking tools in a Linux sandbox (WSL2 / Kali). **Option 2** installs everything natively on Windows.

### Step 1 — Package managers first (install these once)

```powershell
# Chocolatey (Windows package manager) — run PowerShell as Administrator
Set-ExecutionPolicy Bypass -Scope Process -Force
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

# Scoop (alternative, no admin needed) — optional
irm get.scoop.sh | iex
```

You already have: **Python**, **Node.js/npm**, **Docker Desktop**, **git**. Confirm:
```powershell
python --version ; node --version ; docker --version ; git --version
```

### Step 2 — WSL2 + Kali Linux (recommended sandbox for the tools)

```powershell
wsl --install                      # installs WSL2 + Ubuntu by default
wsl --install -d kali-linux        # add Kali (ships many tools preinstalled)
```
Then inside Kali:
```bash
sudo apt update && sudo apt -y full-upgrade
# Kali "headless" metapackage = the common pentest tools in one shot:
sudo apt -y install kali-linux-headless
```
From WSL/Kali you reach your Windows app at `http://localhost:8000` directly (WSL2 shares localhost).

---

### Step 3 — The tools, by category

#### 1. Intercepting proxy — your primary weapon
| Tool | What it does | Install |
|---|---|---|
| **Burp Suite Community** | Intercept, modify, replay every HTTP request (Proxy, Repeater, Intruder, Decoder) | `choco install burp-suite-free-edition` or download from portswigger.net |
| **OWASP ZAP** | Free full alternative to Burp, has an automated scanner | `choco install zap` |
| **mitmproxy** | Scriptable CLI proxy (great for APIs) | `pip install mitmproxy` |

> Burp is the tool you'll live in. Browser proxy → `127.0.0.1:8080`, install Burp's CA cert, then everything flows through it.

#### 2. HTTP / API testing (you already use these)
| Tool | Purpose | Install |
|---|---|---|
| **Postman + newman** | Reuse your `postman/*.collection.json` for auth + regression | `npm i -g newman` |
| **curl / httpie** | Quick manual requests from the terminal | `pip install httpie` (curl is built in) |
| **jq** | Parse JSON responses | `choco install jq` |

#### 3. Recon / content discovery (find hidden endpoints)
| Tool | Purpose | Install |
|---|---|---|
| **ffuf** | Fast fuzzer — brute-force paths & parameters | `go install github.com/ffuf/ffuf/v2@latest` or `choco install ffuf` |
| **gobuster / dirsearch** | Directory & endpoint brute force | `sudo apt install gobuster` / `pip install dirsearch` |
| **nmap** | Port scan — what's listening on localhost | `choco install nmap` |
| **nuclei** | Templated vuln scanner (thousands of checks) | `go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest` |
| **SecLists** | Wordlists for all the above | `sudo apt install seclists` or clone from github.com/danielmiessler/SecLists |

#### 4. Vulnerability-specific tools
| Tool | Finds | Install |
|---|---|---|
| **sqlmap** | SQL injection (automated) | `pip install sqlmap` |
| **nikto** | Web server misconfigurations | `sudo apt install nikto` / `choco install nikto` |
| **jwt_tool** | JWT weaknesses (if you use JWTs) | `pip install jwt-tool` or clone ticarpi/jwt_tool |
| **XSStrike** | XSS detection | clone s0md3v/XSStrike |
| **Commix** | Command injection | clone commixproject/commix |

#### 5. Infrastructure / container / dependency scanning
| Tool | Scans | Install |
|---|---|---|
| **trivy** | Docker images + filesystem for CVEs | `choco install trivy` |
| **pip-audit** | Python dependency CVEs | `pip install pip-audit` |
| **npm audit** | Node dependency CVEs (CMS/frontend) | built into npm (`npm audit`) |
| **gitleaks** | Secrets committed to git | `choco install gitleaks` |
| **grype + syft** | SBOM + vuln scan | `choco install grype syft` |

#### 6. Password / hash tooling (for testing your own auth strength)
| Tool | Purpose | Install |
|---|---|---|
| **hashcat** | Crack hashes (test your hashing strength) | `choco install hashcat` |
| **john (John the Ripper)** | Same, CPU-based | `sudo apt install john` |
| **hydra** | Online brute-force (test rate limits/lockout) | `sudo apt install hydra` |

> For your app, hashcat/john matter only to confirm you use **bcrypt/argon2** (slow, uncrackable in bulk) and not MD5/SHA1.

---

### Step 4 — One-shot install blocks

**Windows (PowerShell as Admin):**
```powershell
choco install -y burp-suite-free-edition zap nmap jq trivy gitleaks hashcat ffuf nikto
pip install sqlmap mitmproxy httpie pip-audit jwt-tool
npm i -g newman
```

**Inside WSL/Kali:**
```bash
sudo apt update
sudo apt -y install kali-linux-headless gobuster nikto hydra john seclists
pip install sqlmap dirsearch
go install github.com/ffuf/ffuf/v2@latest
go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
```

---

## Part C — The full workflow against *your* app

Start the target first:
```bash
cd "d:/ARIFA PACK/aarifa"
docker compose up -d postgres redis
uv run kx api                     # start the API however you normally do
curl -i http://localhost:8000/health
```

### Phase 1 — Recon (what exists?)
```bash
# What ports are open on localhost?
nmap -sV -p 1-10000 127.0.0.1

# Pull the API's own map (FastAPI gives you this free)
curl -s http://localhost:8000/openapi.json > openapi.json
curl -s http://localhost:8000/docs            # is Swagger exposed? (note it)

# Turn your Postman collection into an endpoint list
cd "d:/ARIFA PACK/postman"
node -e "const c=require('./Arifaa-All-Endpoints.postman_collection.json');
  const walk=(i)=>i.forEach(x=>x.item?walk(x.item):console.log(x.request.method,x.request.url.raw));
  walk(c.item)" | sort -u > endpoints.txt
```

### Phase 2 — Discover hidden routes
```bash
ffuf -u http://localhost:8000/FUZZ \
  -w /usr/share/seclists/Discovery/Web-Content/api/api-endpoints.txt \
  -H "Authorization: Bearer <token>" -mc 200,201,301,401,403
```

### Phase 3 — Get an authenticated session (handle MFA)
Your login needs password **+ TOTP**. Script it so you can reuse the token. You already have the
TOTP helper (`postman/totp-code.mjs`) and secrets in `test-users.json`:
```bash
cd "d:/ARIFA PACK/postman"
node totp-code.mjs <sales1-secret>      # generates the current 6-digit code
# use password + that code against the login/MFA endpoints to get a token
```
Grab a token for **sales1** and another for **sales2** — you need both for the access-control tests.

### Phase 4 — Attack (run the checklists in `SECURITY-TESTING-GUIDE.md`)
Priority order for finding real loopholes:

1. **BOLA/IDOR** — request sales1's object with sales2's token. 200 = loophole.
2. **Privilege escalation** — call an admin route as `sales`.
3. **Mass assignment** — add `"role":"admin"` to a PATCH body.
4. **Auth** — brute force the `lockout` user; replay a used TOTP code; use an expired token.
5. **Injection** — `sqlmap` on search/sort/filter params.
6. **SSRF** — feed `http://169.254.169.254/` to any URL-fetching endpoint.
7. **Upload** — disguised file types, SVG with script, path traversal.

```bash
# Example automated passes:
sqlmap -u "http://localhost:8000/api/v1/clients?search=x" \
  --headers="Authorization: Bearer <token>" --batch --level=2 --risk=2

nuclei -u http://localhost:8000 -H "Authorization: Bearer <token>"
nikto -host http://localhost:8000
```

### Phase 5 — Infrastructure
```bash
trivy image kairox/app:local          # image CVEs
cd "d:/ARIFA PACK/aarifa" && pip-audit # python deps
cd "d:/ARIFA PACK" && gitleaks detect  # secrets in git history
docker exec -it <pg_container> psql -U pack_crm_app -d pack_crm   # verify least privilege
redis-cli -h 127.0.0.1 keys '*'        # anything sensitive unprotected?
netstat -ano | findstr "5432 6379 8000"  # confirm 127.0.0.1-only binding
```

### Phase 6 — Document → Fix → Retest
Every confirmed loophole gets a report block (Finding / Severity / Evidence / Reproduce / Fix / Retest) —
format is in `SECURITY-TESTING-GUIDE.md` §5. Fix it, **re-send the identical request**, mark ✅.

---

## Part D — Minimum viable setup (if you only install 7 things)

If the full list is too much, this gets you 90% of the way:

1. **Burp Suite Community** — intercept & replay
2. **newman** — reuse your Postman collections + handle MFA login
3. **sqlmap** — injection
4. **nuclei** — broad automated vuln scan
5. **trivy** — container CVEs
6. **gitleaks** — leaked secrets
7. **nmap** — what's actually listening

```powershell
choco install -y burp-suite-free-edition nmap trivy gitleaks
pip install sqlmap
npm i -g newman
go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
```

---

## Part E — Golden rules

- **Scope = localhost.** You own it; that's the whole difference between testing and a crime.
- **One change per request.** The loophole is in the diff.
- **Automated scanners find the easy stuff; the real bugs (BOLA, logic, mass assignment) need you.**
- **A finding isn't done until the retest passes.**
- **Keep the app running in Docker; keep the tools in WSL/Kali** so you never confuse attacker and target.
- Snapshot your DB before destructive tests: `docker compose exec postgres pg_dump ...` (you have a `backups/` folder).
