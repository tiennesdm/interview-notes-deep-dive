# Cyber Security: From Zero to Mastery
## A Complete Hands-On Learning Course Book (Beginner → Intermediate → Advanced → Mastery)

> **How to use this book:** This is a *tutorial textbook*, not a Q&A interview sheet. Read each module in order, run every lab command on a machine you own, copy the templates into your own workspace, and complete the exercises before peeking at the worked solutions in Module 6. Every concept starts with a plain-English analogy, builds to a mental model, and finishes with concrete artifacts or code you can immediately apply.

---

## Course Overview

Cyber security is the discipline of protecting digital systems, networks, and data from unauthorized access, alteration, or disruption—while still letting legitimate users get their work done. Whether you are a software developer, DevOps engineer, QA specialist, IT administrator, or aspiring security engineer, this course takes you from "What does a firewall actually do?" to designing Zero Trust architectures, writing NIST-aligned incident response playbooks, and navigating modern compliance frameworks like **NIST CSF 2.0**, **SOC 2**, **ISO 27001**, **GDPR**, and **PCI-DSS**.

### Who This Book Is For
- Developers who want to stop shipping preventable vulnerabilities (OWASP Top 10:2025).
- Aspiring security analysts, AppSec engineers, and cloud security practitioners.
- Technical leads and architects responsible for threat modeling, authentication design, and compliance readiness.

### Prerequisites
- Comfort reading basic command-line output (Bash or PowerShell).
- Basic familiarity with how websites work (typing a URL loads a page).
- Curiosity and a willingness to test *only* systems you own or have explicit written permission to test.

> **Ethics & Legal Rule #1:** Never scan, probe, or attempt to exploit any website, IP address, or Wi-Fi network you do not own or hold written authorization to test. Use local Docker containers, `localhost`, or intentionally vulnerable practice labs (like OWASP Juice Shop running locally).

### Recommended 8-Week Study Timeline

| Weeks | Focus Area | Module | Target Time | Milestone |
| :--- | :--- | :--- | :--- | :--- |
| Week 1 | Mental models, risk thinking, first security audit | Module 1 | 4–5 hrs | Personal security baseline & risk register |
| Week 2 | Networking, OS hygiene, crypto basics, HTTP security | Module 2 | 6–8 hrs | Hardened local workstation & header inspector |
| Weeks 3–4 | OWASP Top 10:2025, STRIDE, OAuth2/PKCE/JWT, TLS, SDLC | Module 3 | 10–12 hrs | Threat model + patched Express/Python API |
| Weeks 5–6 | Zero Trust, mTLS/SPIFFE, K8s/Cloud, Supply Chain, SOC/IR, Compliance | Module 4 | 10–12 hrs | Signed container pipeline + IR playbook |
| Week 7 | End-to-end capstone labs | Module 5 | 8–10 hrs | 3 completed progressive mini-projects |
| Week 8 | Deliberate practice & gap audit | Modules 6–7 | 6–8 hrs | 10/10 exercises solved + mastery checklist |

### Learning Objectives
By the end of this course, you will be able to:
1. Explain confidentiality, integrity, availability, and risk using quantitative and qualitative terms.
2. Inspect network traffic, OS permissions, TLS certificates, and HTTP security headers confidently.
3. Differentiate hashing, encryption, encoding, and digital signatures—and pick the right primitive for any problem.
4. Identify and remediate all **OWASP Top 10:2025** vulnerability classes in real code.
5. Run a structured **STRIDE** threat modeling session and design secure **OAuth 2.1 / PKCE / JWT** flows.
6. Architect Zero Trust networks with **mTLS/SPIFFE**, harden containers/Kubernetes, and secure CI/CD supply chains with **SBOMs, SLSA, and Cosign**.
7. Triage alerts in a SOC/SIEM, execute a **NIST Incident Response** playbook, and map controls to **NIST CSF 2.0**, **ISO 27001**, **SOC 2**, **GDPR**, and **PCI-DSS**.

---

## Table of Contents

- [Module 1: Absolute Beginner — Thinking Like a Defender](#module-1-absolute-beginner--thinking-like-a-defender)
  - [1.1 The House Security Analogy & The CIA Triad](#11-the-house-security-analogy--the-cia-triad)
  - [1.2 Risk, Threats, Vulnerabilities, and Controls](#12-risk-threats-vulnerabilities-and-controls)
  - [1.3 Essential Security Vocabulary](#13-essential-security-vocabulary)
  - [1.4 First Practical Lab: Your Personal Security Audit & Risk Register](#14-first-practical-lab-your-personal-security-audit--risk-register)
- [Module 2: Core Foundations — How Computers & Networks Break and Defend](#module-2-core-foundations--how-computers--networks-break-and-defend)
  - [2.1 Networking Basics for Security (IP, DNS, Ports, TCP vs UDP)](#21-networking-basics-for-security-ip-dns-ports-tcp-vs-udp)
  - [2.2 Linux & Windows Security Hygiene](#22-linux--windows-security-hygiene)
  - [2.3 Encoding vs Hashing vs Encryption vs Signing](#23-encoding-vs-hashing-vs-encryption-vs-signing)
  - [2.4 Passwords, Password Managers, and MFA (TOTP vs FIDO2)](#24-passwords-password-managers-and-mfa-totp-vs-fido2)
  - [2.5 HTTP Security Basics & Essential Response Headers](#25-http-security-basics--essential-response-headers)
- [Module 3: Intermediate Builder Level — Securing Real Applications](#module-3-intermediate-builder-level--securing-real-applications)
  - [3.1 OWASP Top 10:2025 Hands-On (Vulnerable vs Fixed Code)](#31-owasp-top-102025-hands-on-vulnerable-vs-fixed-code)
  - [3.2 Threat Modeling with STRIDE](#32-threat-modeling-with-stride)
  - [3.3 AuthN & AuthZ Deep Dive (OAuth 2.0/2.1, PKCE, JWT, RBAC/ABAC)](#33-authn--authz-deep-dive-oauth-2021-pkce-jwt-rbacabac)
  - [3.4 TLS/HTTPS, Certificates, and PKI](#34-tlshttps-certificates-and-pki)
  - [3.5 Firewalls, Reverse Proxies, WAF, and Rate Limiting](#35-firewalls-reverse-proxies-waf-and-rate-limiting)
  - [3.6 Secure SDLC: SAST, DAST, SCA, and Secret Scanning](#36-secure-sdlc-sast-dast-sca-and-secret-scanning)
- [Module 4: Advanced Mastery — Architecture, Detection & Governance](#module-4-advanced-mastery--architecture-detection--governance)
  - [4.1 Zero Trust Architecture](#41-zero-trust-architecture)
  - [4.2 Workload Identity: mTLS & SPIFFE/SPIRE](#42-workload-identity-mtls--spiffespire)
  - [4.3 Container, Kubernetes, and Cloud Security](#43-container-kubernetes-and-cloud-security)
  - [4.4 Software Supply Chain Security (SBOM, SLSA, Cosign)](#44-software-supply-chain-security-sbom-slsa-cosign)
  - [4.5 SOC, SIEM & NIST Incident Response Playbooks](#45-soc-siem--nist-incident-response-playbooks)
  - [4.6 Governance, Risk & Compliance (NIST CSF 2.0, ISO 27001, SOC 2, GDPR, PCI-DSS)](#46-governance-risk--compliance-nist-csf-20-iso-27001-soc-2-gdpr-pci-dss)
- [Module 5: 3 Progressive Mini-Projects / Case Labs](#module-5-3-progressive-mini-projects--case-labs)
- [Module 6: 10 Practice Exercises WITH Complete Solutions](#module-6-10-practice-exercises-with-complete-solutions)
- [Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist](#module-7-common-beginner-mistakes--self-assessment-mastery-checklist)

---

## Module 1: Absolute Beginner — Thinking Like a Defender

### 1.1 The House Security Analogy & The CIA Triad

Imagine you own a house. You want three things to be true at all times:
1. **Strangers cannot read your private diary** inside the house (**Confidentiality**).
2. **Nobody can secretly rewrite your bank check** left on the kitchen table (**Integrity**).
3. **You can actually unlock the front door and get inside** when you come home (**Availability**).

In cyber security, those three pillars are called the **CIA Triad**. Almost every security tool, policy, or attack targets one or more of them.

```mermaid
graph TD
    CIA["The CIA Triad"]
    C["Confidentiality\n(Only authorized people can read)"]
    I["Integrity\n(Data is not altered improperly)"]
    A["Availability\n(Systems work when needed)"]
    CIA --> C
    CIA --> I
    CIA --> A
```

| Pillar | Plain-English Meaning | Example Attack | Primary Defenses |
| :--- | :--- | :--- | :--- |
| **Confidentiality** | Keep secrets secret | Database leak, phishing, eavesdropping on public Wi-Fi | Encryption (TLS/AES), access control, MFA |
| **Integrity** | Keep data accurate & untampered | Altering an invoice amount, tampering with software updates | Hashing, digital signatures, audit logs, input validation |
| **Availability** | Keep services up and reachable | DDoS flood, ransomware locking servers, accidental outage | Backups, redundancy, rate limiting, auto-scaling |

**The Usability Trade-off:** If you buried your house under 10 feet of concrete with no doors, confidentiality and integrity would be 100%, and availability would be 0%. Good security is *risk management*, not maximum paranoia.

### 1.2 Risk, Threats, Vulnerabilities, and Controls

Beginners often mix up *threat*, *vulnerability*, and *risk*. Think of a rainy day:

- **Asset:** Something valuable you want to protect (your hardwood floor / your customer database).
- **Threat:** Something that *could* cause harm (a rainstorm / a ransomware gang).
- **Vulnerability:** A weakness a threat can exploit (a hole in the roof / an unpatched server).
- **Likelihood:** How probable is it that the threat exploits the vulnerability?
- **Impact:** How bad is the damage if it happens?
- **Risk:** The combination of likelihood and impact:

$$\text{Risk} = \text{Likelihood} \times \text{Impact}$$

- **Control (Safeguard):** A measure that reduces risk (patching the roof / installing MFA and backups).

#### Four Classic Ways to Treat Risk
1. **Mitigate (Reduce):** Add controls to lower likelihood or impact (e.g., enable MFA, patch software).
2. **Transfer (Share):** Shift financial impact to another party (e.g., cyber insurance, using a PCI-compliant payment processor like Stripe).
3. **Avoid (Eliminate):** Stop doing the risky activity (e.g., stop storing raw credit card numbers you do not need).
4. **Accept (Retain):** Consciously accept the risk when the cost of fixing exceeds the potential loss (e.g., minor cosmetic issue on an internal wiki).

### 1.3 Essential Security Vocabulary

- **Attack Surface:** Every door, window, API endpoint, open port, USB plug, and employee inbox where an attacker could try to get in.
- **Defense in Depth:** Layering multiple independent controls (lock on the gate + deadbolt + alarm + safe) so one failure does not cause total compromise.
- **Least Privilege:** Giving every user and program *only* the minimum access needed to do their job, and nothing more.
- **Authentication (AuthN):** Proving *who you are* (username + password + passkey).
- **Authorization (AuthZ):** Checking *what you are allowed to do* (can you delete this invoice, or only view it?).
- **Zero-Day:** A vulnerability that is unknown to the vendor and has no patch yet.
- **Patching:** Applying vendor software updates to fix known vulnerabilities.
- **Social Engineering / Phishing:** Tricking a human into handing over passwords, approving fake MFA prompts, or running malware.

### 1.4 First Practical Lab: Your Personal Security Audit & Risk Register

**Goal:** Build a real, reusable **Risk Register** template using your own laptop, phone, and online accounts.

**Step 1 — Inventory 5 high-value assets.**
Examples: primary email account, banking app, laptop SSD, GitHub/work account, password manager.

**Step 2 — Score Likelihood (1–5) and Impact (1–5).**
Multiply them to get the Risk Score (1–25). Prioritize anything ≥ 12 first.

| Asset | Threat | Vulnerability | L (1–5) | I (1–5) | Score | Treatment | Control Action |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| Primary Email | Account takeover | Reused password, no phishing-resistant MFA | 4 | 5 | **20** | Mitigate | Unique 20-char passphrase + hardware passkey / authenticator app |
| Laptop SSD | Theft / loss | Unencrypted disk | 2 | 5 | **10** | Mitigate | Enable FileVault (macOS) or BitLocker (Windows) |
| Banking Card | Fraudulent charge | Stored on multiple e-commerce sites | 3 | 3 | **9** | Transfer | Use virtual card numbers + SMS/push spend alerts |
| GitHub Account | Malicious code push | Long-lived personal access token | 3 | 5 | **15** | Mitigate | Fine-grained expiring tokens + 2FA + commit signing |
| Old Forum Login | Credential stuffing | Dormant account with old email | 4 | 1 | **4** | Avoid | Delete the dormant account |

**Step 3 — Quick verification commands (macOS / Linux).**

```bash
# Check disk encryption status on macOS
fdesetup status

# Check macOS firewall state
/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate

# Check pending security updates on Ubuntu/Debian
sudo apt list --upgradable 2>/dev/null | head -n 20
```

> **Lesson Takeaway:** You just did real security engineering: *asset inventory → threat identification → risk scoring → prioritized mitigation*. Everything in Modules 2–4 is a deeper, more technical version of this exact loop.

---

## Module 2: Core Foundations — How Computers & Networks Break and Defend

### 2.1 Networking Basics for Security (IP, DNS, Ports, TCP vs UDP)

Think of the internet like a global postal system:
- **IP Address:** The street address of a building (e.g., `192.0.2.10` in IPv4, `2001:db8::1` in IPv6).
- **DNS (Domain Name System):** The phonebook that translates human-friendly names (`example.com`) into IP addresses.
- **Port:** The apartment number inside the building (0–65535). One server can run a website on port `443`, SSH remote login on port `22`, and a database on port `5432`.
- **TCP (Transmission Control Protocol):** Registered mail with delivery confirmation (three-way handshake: `SYN` → `SYN-ACK` → `ACK`). Reliable, used for HTTP, SSH, databases.
- **UDP (User Datagram Protocol):** Postcards dropped in the mailbox—fast, no confirmation. Used for DNS, video calls, gaming.

```text
Client                     Server (example.com / 93.184.216.34)
  |  ---- SYN ---------->   |   (1. Can we talk?)
  |  <--- SYN-ACK -------   |   (2. Yes, ready!)
  |  ---- ACK ---------->   |   (3. Great, let's send data)
  |  ==== Encrypted HTTP => |   (Port 443 / HTTPS)
```

#### Common Ports Every Defender Must Memorize

| Port | Protocol | Service | Security Note |
| :---: | :---: | :--- | :--- |
| 22 | TCP | SSH | Remote admin; disable password login, use SSH keys |
| 53 | UDP/TCP | DNS | Name resolution; restrict zone transfers |
| 80 | TCP | HTTP | Unencrypted web traffic; redirect to 443 |
| 443 | TCP | HTTPS | Encrypted web traffic (TLS) |
| 3306 / 5432 | TCP | MySQL / PostgreSQL | **Never** expose directly to the public internet |
| 6379 | TCP | Redis | Often unauthenticated by default; bind to localhost/private VPC |

**Hands-on lab — inspect DNS and listening ports on your own machine:**

```bash
# Resolve a domain to its IP address
dig +short example.com

# Show ports currently listening on your local machine (Linux)
ss -tulnp

# Show ports currently listening on your local machine (macOS)
lsof -iTCP -sTCP:LISTEN -n -P
```

### 2.2 Linux & Windows Security Hygiene

Operating systems separate *regular users* from *administrators* (`root` on Linux/macOS, `SYSTEM`/`Administrator` on Windows). If malware runs as you, it owns your files; if it runs as `root`, it owns the entire machine.

#### Essential Linux File Permissions
Every file has three permission groups: **Owner (u)**, **Group (g)**, **Others (o)**, with bits **r (4)**, **w (2)**, **x (1)**.

```bash
ls -la ~/.ssh/id_ed25519
# Output: -rw------- 1 alice staff 411 ... id_ed25519
#          ^^^
#          600 = Owner can read/write ONLY. Group and Others have NO access.

# Fix overly permissive SSH private key:
chmod 600 ~/.ssh/id_ed25519

# Check sudoers usage and avoid running daily apps as root
whoami
id
```

#### Quick Hygiene Checklist (Linux & Windows)
1. **Disable unused services** and close unnecessary listening ports.
2. **Use non-admin accounts** for everyday browsing; escalate with `sudo` or UAC only when needed.
3. **Enable automatic OS security patches** (`unattended-upgrades` on Ubuntu, Windows Update).
4. **Enable host firewall** (`ufw enable` on Ubuntu, Windows Defender Firewall).
5. **Turn on audit logging** and rotate logs so attackers cannot quietly erase tracks.
6. **SSH hardening** (`/etc/ssh/sshd_config`): `PermitRootLogin no`, `PasswordAuthentication no`.

### 2.3 Encoding vs Hashing vs Encryption vs Signing

One of the most common mistakes in beginner code is mixing up these four concepts. Use this table as your permanent cheat sheet:

| Concept | Reversible? | Needs a Secret Key? | Primary Purpose | Examples |
| :--- | :---: | :---: | :--- | :--- |
| **Encoding** | Yes (by anyone) | No | Format conversion for transport/display | Base64, URL encoding, Hex |
| **Hashing** | **No** (one-way) | No | Integrity checks, password storage (with salt & slow KDF) | SHA-256 (files), **Argon2id / bcrypt** (passwords) |
| **Symmetric Encryption** | Yes | Yes (same key) | Fast bulk data confidentiality | **AES-256-GCM**, ChaCha20-Poly1305 |
| **Asymmetric Encryption** | Yes | Public + Private key | Secure key exchange & identity | RSA, ECDH (X25519) |
| **Digital Signature** | Verifiable | Private signs, Public verifies | Integrity + Authenticity + Non-repudiation | Ed25519, ECDSA |

> **Critical Rule:** Base64 is **NOT** encryption! Anyone can decode `c2VjcmV0` back to `secret` in one millisecond. And **SHA-256** is **too fast** for passwords—use **Argon2id**, **scrypt**, or **bcrypt** with a unique per-user random salt.

**Hands-on lab — see the difference in your terminal:**

```bash
# 1. Encoding (reversible by anyone, NO security)
echo -n "hello-world" | base64
# aGVsbG8td29ybGQ=
echo -n "aGVsbG8td29ybGQ=" | base64 --decode

# 2. Hashing (one-way fingerprint; changing 1 bit completely changes output)
echo -n "hello-world" | shasum -a 256
echo -n "hello-worlD" | shasum -a 256

# 3. Authenticated symmetric encryption using OpenSSL (AES-256-CBC with PBKDF2 demo)
echo "top secret message" | openssl enc -aes-256-cbc -pbkdf2 -salt -base64 -pass pass:StrongDemoPass!
```

### 2.4 Passwords, Password Managers, and MFA (TOTP vs FIDO2)

Attackers rarely "guess" passwords one by one on a login screen—they steal a database dump from one breached website and replay those email/password pairs on thousands of other sites (**credential stuffing**).

**The Modern Password Formula:**
- **Length beats complexity:** `correct horse battery staple river` (34 chars) is far stronger and easier to remember than `P@ssw0rd!`.
- **Unique per site:** Use a password manager so no two sites share a password.
- **MFA (Multi-Factor Authentication)** combines at least two different factors:
  1. *Something you know* (password / PIN)
  2. *Something you have* (phone, hardware security key)
  3. *Something you are* (fingerprint, Face ID)

#### Comparing MFA Methods (Weakest → Strongest)
1. **SMS One-Time Codes:** Better than nothing, but vulnerable to SIM-swapping and phishing.
2. **Authenticator App (TOTP — RFC 6238):** Generates 6-digit codes every 30 seconds locally. Much stronger than SMS, though still phishable on a fake real-time proxy site.
3. **Passkeys / FIDO2 (WebAuthn):** Uses public-key cryptography bound to the exact website domain (`bank.com`). Even if you click a fake link (`bank-login.evil.com`), the browser *refuses* to sign in. **Gold standard.**

### 2.5 HTTP Security Basics & Essential Response Headers

When your browser visits a website, the server sends back **HTTP Response Headers**—instructions that tell the browser how strictly to protect you.

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
Content-Security-Policy: default-src 'self'; script-src 'self'; frame-ancestors 'none'
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax
```

- **`Strict-Transport-Security` (HSTS):** Tells the browser, "Only ever talk to me over HTTPS, never HTTP."
- **`Content-Security-Policy` (CSP):** An allowlist of where scripts, images, and frames may load from—your strongest browser defense against **Cross-Site Scripting (XSS)**.
- **`X-Content-Type-Options: nosniff`:** Stops browsers from guessing a file's type and executing an uploaded text file as JavaScript.
- **`frame-ancestors 'none'`:** Prevents clickjacking (embedding your site inside a hidden attacker iframe).
- **Cookie Flags:**
  - `HttpOnly` → JavaScript (`document.cookie`) cannot read the cookie.
  - `Secure` → Sent only over HTTPS.
  - `SameSite=Lax` (or `Strict`) → Protects against Cross-Site Request Forgery (CSRF).

**Hands-on lab — inspect real HTTP security headers:**

```bash
curl -sI https://example.com | grep -iE "strict-transport|content-security|x-content-type|referrer-policy|set-cookie"
```

---
## Module 3: Intermediate Builder Level — Securing Real Applications

### 3.1 OWASP Top 10:2025 Hands-On (Vulnerable vs Fixed Code)

The **OWASP Top 10:2025** is the industry-standard awareness list of the most critical web application security risks. Notice what changed in 2025: **A01** now absorbs Server-Side Request Forgery (SSRF), **A03** expands into *Software Supply Chain Failures*, and **A10** is a brand-new category covering *Mishandling of Exceptional Conditions* (fail-open errors and edge cases).

| ID | Category (2025) | Plain-English Risk |
| :--- | :--- | :--- |
| **A01:2025** | Broken Access Control (incl. SSRF) | Users act outside their permissions, or the server fetches internal URLs on an attacker's behalf |
| **A02:2025** | Security Misconfiguration | Default credentials, open S3 buckets, verbose stack traces, missing headers |
| **A03:2025** | Software Supply Chain Failures | Compromised dependencies, malicious packages, tampered CI/CD builds |
| **A04:2025** | Cryptographic Failures | Plaintext secrets, weak ciphers, missing TLS, fast unsalted password hashes |
| **A05:2025** | Injection | Untrusted input interpreted as code (SQLi, Command Injection, XSS) |
| **A06:2025** | Insecure Design | Flawed business logic (e.g., no rate limit on coupon redemption, negative prices) |
| **A07:2025** | Authentication Failures | Weak login, session fixation, credential stuffing, broken MFA |
| **A08:2025** | Software or Data Integrity Failures | Accepting unsigned updates, unsafe deserialization |
| **A09:2025** | Security Logging and Alerting Failures | No audit trail or alerts when attacks happen |
| **A10:2025** | Mishandling of Exceptional Conditions | Errors cause "fail-open" auth bypasses, leaked internals, or crashes |

#### Hands-On 1 — A01:2025 Broken Access Control (IDOR) & SSRF
```javascript
// VULNERABLE: Trusts URL param :id with no ownership check (IDOR)
app.get('/api/invoices/:id', requireAuth, async (req, res) => {
  const invoice = await db.invoices.findById(req.params.id);
  res.json(invoice);
});

// FIXED: Enforce ownership on the server side (deny by default)
app.get('/api/invoices/:id', requireAuth, async (req, res) => {
  const invoice = await db.invoices.findOne({
    id: req.params.id,
    tenantId: req.user.tenantId,
    ownerId: req.user.id,
  });
  if (!invoice) return res.status(404).json({ error: 'Not found' });
  res.json(invoice);
});
```

For **SSRF**, never let user input drive a raw server `fetch(req.query.url)`—an attacker can pass `http://169.254.169.254/latest/meta-data/` to steal cloud credentials. Fix it with a **strict domain allowlist**, blocking private/link-local IP ranges after DNS resolution, and enforcing **IMDSv2** on AWS.

#### Hands-On 2 — A05:2025 SQL Injection (Parameterized Queries)
```python
# VULNERABLE: String concatenation lets input rewrite the SQL query
# Input: "' OR '1'='1" dumps the entire users table!
query = f"SELECT id, email FROM users WHERE email = '{email}'"
cursor.execute(query)

# FIXED: Parameterized query treats input strictly as DATA, never SQL syntax
query = "SELECT id, email FROM users WHERE email = %s"
cursor.execute(query, (email,))
```

#### Hands-On 3 — A05:2025 Cross-Site Scripting (XSS)
```javascript
// VULNERABLE: Raw HTML injection executes attacker <script> tags
element.innerHTML = `<p>Welcome, ${userProvidedName}</p>`;

// FIXED: Safe text binding escapes <, >, &, ", ' automatically
element.textContent = `Welcome, ${userProvidedName}`;
```

#### Hands-On 4 — A10:2025 Mishandling of Exceptional Conditions (Fail-Open vs Fail-Closed)
```python
# VULNERABLE: Fail-open! If the permission service times out, access is GRANTED!
def can_delete_user(actor, target):
    try:
        return authz_client.check(actor, "delete", target)
    except Exception:
        return True  # CATASTROPHIC fail-open bug

# FIXED: Fail-closed! Deny access on any error and log an alert
def can_delete_user(actor, target):
    try:
        return bool(authz_client.check(actor, "delete", target))
    except Exception as exc:
        logger.error("authz_check_failed", actor=actor.id, err=str(exc))
        return False
```

### 3.2 Threat Modeling with STRIDE

**Threat modeling** is asking *"What could go wrong?"* **before** writing code—when fixing a flaw costs 10 minutes instead of \$100,000 in production.

**The 4-Question Framework (Adam Shostack):**
1. What are we working on? *(Draw a Data Flow Diagram / DFD.)*
2. What can go wrong? *(Apply STRIDE to every arrow and box.)*
3. What are we going to do about it? *(Pick controls.)*
4. Did we do a good enough job? *(Review and update.)*

| Letter | Threat | Violated Property | Example | Mitigation |
| :---: | :--- | :--- | :--- | :--- |
| **S** | **Spoofing** | Authenticity | Attacker pretends to be an admin | MFA, FIDO2, signed JWTs, mTLS |
| **T** | **Tampering** | Integrity | Attacker changes price from `$100` to `$1` in transit | TLS, server-side price lookup, HMAC/signatures |
| **R** | **Repudiation** | Non-repudiation | User denies placing an order | Immutable audit logs with timestamps & user IDs |
| **I** | **Information Disclosure** | Confidentiality | API leaks another user's phone number | Encryption, IDOR checks, strip sensitive fields |
| **D** | **Denial of Service** | Availability | Bot floods `/login` until DB crashes | Rate limiting, caching, timeouts, WAF |
| **E** | **Elevation of Privilege** | Authorization | Regular user calls `/api/admin/delete` | RBAC/ABAC middleware, deny by default |

### 3.3 AuthN & AuthZ Deep Dive (OAuth 2.0/2.1, PKCE, JWT, RBAC/ABAC)

Think of **OAuth 2.0/2.1** like a **hotel valet key**: you give the valet a special key that can park the car, without giving them your master house key.

- **OAuth 2.1 (Authorization Code + PKCE):** The modern standard for web, SPA, and mobile apps (implicit flow is deprecated).
  1. App generates a random `code_verifier` and sends its SHA-256 hash (`code_challenge`) to the Identity Provider (IdP).
  2. User logs in & consents on the IdP.
  3. IdP redirects back with a short-lived one-time `code`.
  4. App exchanges `code` + original `code_verifier` for tokens. Even if someone steals `code`, it is useless without `code_verifier`.
- **OIDC (OpenID Connect):** A thin identity layer on top of OAuth that adds an **`id_token`** (who logged in).

#### Anatomy of a JWT (JSON Web Token)
A JWT has three Base64URL-encoded parts separated by dots: **`header.payload.signature`**.
> **Warning:** A standard JWT is **signed**, NOT encrypted! Anyone can decode the payload—never put passwords, SSNs, or secrets inside it.

**JWT Security Rules:**
- Pin the allowed signing algorithm explicitly (`RS256` or `ES256`)—never accept `alg: none`.
- Always verify `iss` (issuer), `aud` (audience), and `exp` (expiration).
- Keep access tokens short-lived (5–15 minutes); rotate refresh tokens on every use.
- Store browser tokens in `HttpOnly; Secure; SameSite=Lax` cookies, not `localStorage` (which XSS can read).

#### RBAC vs ABAC
- **RBAC (Role-Based Access Control):** Permissions tied to roles (`viewer`, `editor`, `admin`). Simple and great for 80% of apps.
- **ABAC (Attribute-Based Access Control):** Rules evaluated on attributes (`user.department == doc.department && time < 18:00`). Best for fine-grained enterprise policies.

### 3.4 TLS/HTTPS, Certificates, and PKI

**HTTPS** is simply HTTP wrapped inside **TLS 1.3** (Transport Layer Security). It solves three problems at once:
1. **Encryption:** Nobody on the Wi-Fi can read the traffic.
2. **Integrity:** Nobody can modify a response in transit.
3. **Authentication:** The server proves it really owns `bank.com` via a **digital certificate** signed by a trusted **Certificate Authority (CA)** (e.g., Let's Encrypt, DigiCert).

```mermaid
sequenceDiagram
    participant C as Browser (Client)
    participant S as Server (TLS 1.3)
    C->>S: ClientHello (supported ciphers + key share)
    S-->>C: ServerHello + Certificate + Signature + key share
    Note over C,S: Both derive shared symmetric session key (ECDHE)
    Note over C: Verify cert chain, domain & expiry against OS trust store
    C->>S: Encrypted HTTP Request (AES-GCM / ChaCha20)
    S-->>C: Encrypted HTTP Response
```

**Best Practices:**
- Disable TLS 1.0 and 1.1; enforce **TLS 1.2 (minimum) / TLS 1.3 (preferred)**.
- Automate certificate renewal (e.g., `certbot` / ACME) so certificates never expire silently.
- Turn on **HSTS** after verifying all subdomains support HTTPS.

### 3.5 Firewalls, Reverse Proxies, WAF, and Rate Limiting

Layer your perimeter like castle walls:
1. **Network Firewall (L3/L4):** Filters by IP address and port (e.g., allow `443`, block `5432` from the internet).
2. **Reverse Proxy / API Gateway:** Terminates TLS, hides internal server IPs, enforces timeouts and body size limits.
3. **WAF (Web Application Firewall — L7):** Inspects HTTP requests to block known SQLi, XSS, and bad bot patterns. *Remember: a WAF is a seatbelt, not a substitute for fixing buggy code.*
4. **Rate Limiting:** Protects `/login`, `/reset-password`, and expensive APIs from brute force and abuse (e.g., Token Bucket: 5 login attempts per minute per IP+account).

### 3.6 Secure SDLC: SAST, DAST, SCA, and Secret Scanning

Shift security **left**—catch bugs inside pull requests automatically instead of after a breach.

| Tool Type | What It Scans | When It Runs | Example Tools |
| :--- | :--- | :--- | :--- |
| **Secret Scanning** | Hardcoded API keys, tokens, private keys | Pre-commit & PR | Gitleaks, TruffleHog |
| **SAST** (Static) | Your source code for risky patterns (SQLi, eval) | Every PR | Semgrep, CodeQL, SonarQube |
| **SCA** (Dependencies) | Third-party packages with known CVEs | Every PR + daily | Trivy, Snyk, Dependabot, `npm audit` |
| **DAST** (Dynamic) | Running app from the outside (headers, XSS, auth) | Staging / nightly | OWASP ZAP, Nuclei |
| **IaC Scanning** | Terraform, Dockerfile, Kubernetes YAML | Every PR | Checkov, Trivy config |

**Minimal GitHub Actions Security Gate (conceptual snippet):**
```yaml
name: security-checks
on: [pull_request]
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Secret Scan (Gitleaks)
        uses: gitleaks/gitleaks-action@v2
      - name: Dependency & IaC Scan (Trivy)
        uses: aquasecurity/trivy-action@0.28.0
        with:
          scan-type: fs
          severity: HIGH,CRITICAL
          exit-code: '1'
```

---

## Module 4: Advanced Mastery — Architecture, Detection & Governance

### 4.1 Zero Trust Architecture

Traditional security used the **Castle-and-Moat** model: hard outside firewall, soft trusted inside network. Once an attacker phished one employee, they could move freely across the office network (**lateral movement**).

**Zero Trust** flips that rule: **"Never trust, always verify—assume breach."** Every request, whether from the coffee shop or inside the data center, must be:
1. **Explicitly authenticated & authorized** (identity + device health + context).
2. **Scoped to least privilege** (micro-segmentation, short-lived credentials).
3. **Encrypted in transit** and continuously logged & monitored.

### 4.2 Workload Identity: mTLS & SPIFFE/SPIRE

In normal TLS, *only the server* proves its identity. In **mTLS (Mutual TLS)**, **both** the client service and server service present cryptographic certificates and verify each other.

**Problem:** How do 500 ephemeral Kubernetes pods get certificates without humans manually issuing them?
**Solution — SPIFFE/SPIRE:**
- **SPIFFE** defines a universal workload ID format: `spiffe://example.org/ns/prod/sa/billing-api`.
- **SPIRE** automatically verifies each pod's identity (attestation) and rotates short-lived **X.509 SVID certificates** (e.g., valid for 1 hour) directly into memory—no static API keys in `.env` files!

### 4.3 Container, Kubernetes, and Cloud Security

#### Hardened Dockerfile Essentials
```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .

FROM gcr.io/distroless/nodejs22-debian12:nonroot
WORKDIR /app
COPY --from=build /app /app
USER nonroot
EXPOSE 8080
CMD ["server.js"]
```
Why this is strong: **minimal distroless base image** (no shell/curl for attackers), **multi-stage build**, and **runs as non-root (`USER nonroot`)**.

#### Kubernetes & Cloud Guardrails
- **Pod Security:** `runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, drop all Linux capabilities (`drop: ["ALL"]`).
- **NetworkPolicy:** Default-deny all pod-to-pod traffic; explicitly allow only required routes (e.g., `frontend → api → db`).
- **Secrets Management:** Store secrets in Vault / AWS Secrets Manager / GCP Secret Manager—never in plain ConfigMaps or Git.
- **Cloud IAM:** Enforce MFA + SSO, use short-lived IAM roles instead of long-lived access keys, block public S3/GCS buckets at the organization level, and enable CloudTrail/Audit Logs everywhere.

### 4.4 Software Supply Chain Security (SBOM, SLSA, Cosign)

Remember **SolarWinds** and **Log4j**? Even if *your* code is spotless, attackers can poison the packages or build pipeline that create your software (**OWASP A03:2025**).

Three pillars of a hardened supply chain:
1. **SBOM (Software Bill of Materials):** A machine-readable ingredient list (CycloneDX or SPDX) of every library inside your app—so when the next Log4j hits, you know within seconds which services are affected.
2. **SLSA (Supply-chain Levels for Software Artifacts):** A maturity framework (Levels 1–3) proving your build ran on a trusted, isolated, version-controlled CI system with signed provenance metadata.
3. **Artifact Signing (Sigstore / Cosign):** Cryptographically sign container images in CI and block unsigned images in Kubernetes using an admission controller (Kyverno / OPA Gatekeeper).

```bash
# Generate an SBOM with Syft
syft myorg/payments:1.4.0 -o cyclonedx-json > sbom.json

# Keyless-sign a container image with Cosign (OIDC identity from CI)
cosign sign ghcr.io/myorg/payments@sha256:<digest>

# Verify signature before deploying
cosign verify ghcr.io/myorg/payments@sha256:<digest> \
  --certificate-identity-regexp="https://github.com/myorg/.*" \
  --certificate-oidc-issuer="https://token.actions.githubusercontent.com"
```

### 4.5 SOC, SIEM & NIST Incident Response Playbooks

Prevention eventually fails—so maturity is measured by **MTTD** (Mean Time to Detect) and **MTTR** (Mean Time to Respond).

- **SOC (Security Operations Center):** The 24/7 team watching alerts, triaging threats, and coordinating response.
- **SIEM (Security Information and Event Management):** Central platform that collects logs from firewalls, cloud IAM, endpoints, and apps, correlates patterns, and fires alerts (e.g., *impossible travel login*, *mass S3 deletion*).
- **EDR (Endpoint Detection & Response):** Monitors laptop/server processes to catch ransomware and suspicious commands in real time.

#### The NIST Incident Response Lifecycle (SP 800-61)
```mermaid
flowchart LR
    P["1. Preparation\n(Playbooks, logs, backups)"] --> D["2. Detection & Analysis\n(Triage, scope, severity)"]
    D --> C["3. Containment, Eradication\n& Recovery"]
    C --> L["4. Post-Incident Activity\n(Blameless lessons learned)"]
    L -.-> P
```

**Mini Playbook: Suspected Compromised API Key**
1. **Detect:** Alert fires for unusual IP or high-volume reads using key `pk_live_...`.
2. **Contain (Minutes 0–10):** Revoke/rotate the key immediately; block offending IP; preserve logs (do *not* delete evidence).
3. **Eradicate (Minutes 10–60):** Scan Git history and CI logs to find where the key leaked; check IAM/database audit logs for any secondary backdoors or new users created.
4. **Recover:** Deploy new key via secrets manager; verify app health; notify affected stakeholders/customers per legal obligations.
5. **Post-Incident (Within 48 hrs):** Run a blameless post-mortem; add pre-commit secret scanning and shorten key TTLs so the class of incident cannot recur.

### 4.6 Governance, Risk & Compliance (NIST CSF 2.0, ISO 27001, SOC 2, GDPR, PCI-DSS)

Compliance is not security—it is the *verifiable proof* that your security program meets agreed standards.

#### NIST CSF 2.0 (The 6 Core Functions)
In 2024, NIST added **Govern (`GV`)** as the overarching foundation tying the classic five functions together:
1. **Govern (`GV`):** Strategy, roles, policy, supply chain oversight, and risk appetite.
2. **Identify (`ID`):** Asset inventory, risk assessment.
3. **Protect (`PR`):** Access control, awareness, data security, hardening.
4. **Detect (`DE`):** Continuous monitoring, anomaly/event detection.
5. **Respond (`RS`):** Analysis, containment, communication, mitigation.
6. **Recover (`RC`):** Backups, restoration plans, post-incident improvements.

| Framework | Scope / Region | Who Needs It? | Key Focus |
| :--- | :--- | :--- | :--- |
| **ISO/IEC 27001** | Global | Enterprises & SaaS vendors | Risk-based Information Security Management System (ISMS) + Annex A controls |
| **SOC 2 (Type I / II)** | Primarily North America / SaaS | B2B cloud/SaaS companies | Trust Services Criteria (Security, Availability, Confidentiality, etc.) audited over time (Type II) |
| **GDPR** | EU (and anyone handling EU residents' data) | Global companies serving EU users | Lawful basis, data minimization, right to erasure, **72-hour breach notification** |
| **PCI-DSS v4.0** | Global | Anyone storing, processing, or transmitting cardholder data | Network segmentation, encryption, strict access control, regular pen-testing |

---
## Module 5: 3 Progressive Mini-Projects / Case Labs

### Mini-Project 1 (Beginner): Local Workstation & Repository Hardening Kit

**Goal:** Audit your own development machine and a Git repository to eliminate the most common accidental leaks.

**Deliverable:** A reusable Bash check script (`security-baseline.sh`) plus a signed-off checklist.

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "=== 1. Check SSH key permissions ==="
if [ -d "$HOME/.ssh" ]; then
  stat -f "%Sp %N" "$HOME"/.ssh/* 2>/dev/null || stat -c "%a %n" "$HOME"/.ssh/*
fi

echo "=== 2. Check for accidentally tracked .env files ==="
git ls-files | grep -E '(^|/)\.env(\.|$)' || echo "OK: No .env files tracked in git."

echo "=== 3. Quick secret pattern check in staged diff ==="
git diff --cached | grep -iE '(api_key|secret_key|password|private_key)=' \
  && echo "WARNING: Potential secret found!" \
  || echo "OK: No obvious hardcoded secrets in staged changes."

echo "=== 4. Check TLS expiry for a domain you own ==="
DOMAIN="${1:-example.com}"
echo | openssl s_client -servername "$DOMAIN" -connect "$DOMAIN:443" 2>/dev/null \
  | openssl x509 -noout -dates
```

**Success Criteria:** All `.ssh` private keys show mode `600`, zero `.env` files are tracked in Git, and your certificate expiry date is at least 30 days away.

---

### Mini-Project 2 (Intermediate): Threat Model & Harden a Multi-Tenant Notes API

**Scenario:** You are launching a SaaS Notes API where teams create, share, and export private notes to PDF.

**Step 1 — Architecture & Trust Boundaries:**
```text
[Browser / Mobile SPA] --HTTPS/TLS 1.3--> [API Gateway + WAF + Rate Limit]
                                                  |
                                        [Notes API (Node/Express)]
                                           /        |         \
                                [PostgreSQL]   [Redis]   [Object Storage]
```

**Step 2 — Complete Worked STRIDE Table:**

| Component | Threat (STRIDE) | Concrete Scenario | Implemented Control |
| :--- | :--- | :--- | :--- |
| Login Endpoint | **S**poofing | Credential stuffing with leaked passwords | Argon2id hashes, rate limit (5/min), FIDO2/TOTP MFA |
| `GET /notes/:id` | **I**nfo Disclosure | User A changes URL ID to read User B's note (IDOR) | Query always scopes by `tenant_id` AND `owner_id` (deny by default) |
| `POST /notes/export` | **T**ampering / SSRF | User embeds internal URL inside PDF generator | Disable external network calls in renderer; strict domain allowlist |
| Admin Action API | **E**levation | Regular member sends `role: "admin"` in PATCH body | Explicit field allowlist (Zod schema) + server-side RBAC check |
| Delete Note API | **R**epudiation | Insider denies deleting critical contract | Append-only audit log with `actor_id`, `action`, `ip`, `timestamp` |
| Search Endpoint | **D**oS | Huge wildcard regex freezes database | Query length cap, pagination max `50`, parameterized queries, timeout |

**Step 3 — Hardened Express Middleware Snippet:**
```javascript
import helmet from 'helmet';
import rateLimit from 'express-rate-limit';
import { z } from 'zod';

app.use(helmet({
  contentSecurityPolicy: {
    directives: { defaultSrc: ["'self'"], frameAncestors: ["'none'"] },
  },
}));

const loginLimiter = rateLimit({
  windowMs: 60 * 1000,
  max: 5,
  standardHeaders: true,
  legacyHeaders: false,
});
app.post('/api/auth/login', loginLimiter, loginHandler);

// Strict input validation (prevents mass assignment & unexpected types)
const updateNoteSchema = z.object({
  title: z.string().min(1).max(120),
  body: z.string().max(50_000),
}).strict();
```

---

### Mini-Project 3 (Advanced): Cloud-Native Supply Chain & Incident Response Blueprint

**Scenario:** A FinTech team runs 12 microservices on Kubernetes processing customer payments (PCI-DSS scope). Design the release security gate + breach containment runbook.

**Architecture Deliverable:**
1. **CI/CD Supply Chain Pipeline:**
   - Pre-merge: `gitleaks` (secrets) + `semgrep` (SAST) + `trivy` (SCA + IaC).
   - Build: Multi-stage distroless image built on ephemeral GitHub-hosted runner.
   - Attestation: `syft` generates CycloneDX SBOM; `cosign sign` attaches keyless signature tied to repo OIDC identity.
2. **Cluster Admission Control (Kyverno Policy excerpt):**
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: verify-image-signature
spec:
  validationFailureAction: Enforce
  rules:
    - name: require-cosign-signature
      match:
        resources:
          kinds: ["Pod"]
          namespaces: ["prod"]
      verifyImages:
        - imageReferences: ["ghcr.io/fintech/*"]
          attestors:
            - entries:
                - keyless:
                    subject: "https://github.com/fintech/*"
                    issuer: "https://token.actions.githubusercontent.com"
```
3. **Runtime Isolation:**
   - SPIRE issues short-lived mTLS SVIDs; Envoy sidecars enforce service-to-service authorization (`checkout → payments`, never `reporting → payments`).
   - Kubernetes `NetworkPolicy` defaults to deny-all ingress/egress.
4. **Incident Response Readiness:**
   - Cloud audit logs + pod logs + WAF events stream to SIEM with automated alerts for: privileged pod creation, IAM policy changes, >100 failed logins/min, and outbound connections to unknown IPs.
   - Quarterly **tabletop exercise** walking through the "Compromised API Key" and "Ransomware" playbooks within a 15-minute containment target.

---

## Module 6: 10 Practice Exercises WITH Complete Solutions

Try solving each exercise on paper or in your terminal *before* reading the solution below it.

### Exercise 1 (Beginner): Classify by CIA Triad
Match each scenario to **Confidentiality**, **Integrity**, or **Availability**:
(a) A ransomware gang encrypts hospital scheduling servers.
(b) A rogue contractor changes a payroll deposit amount by \$2,000.
(c) A misconfigured cloud bucket exposes 50,000 customer resumes publicly.

**Solution:**
- **(a) Availability** — legitimate staff cannot access the systems they need.
- **(b) Integrity** — financial data was altered without authorization.
- **(c) Confidentiality** — private data was disclosed to unauthorized viewers.

---

### Exercise 2 (Beginner): Calculate & Prioritize Risk
Asset A has Likelihood = 5, Impact = 2. Asset B has Likelihood = 2, Impact = 5. Asset C has Likelihood = 4, Impact = 4. Which do you fix first, and how do you break the tie between A and B?

**Solution:**
- Risk Scores: **C = 16**, **A = 10**, **B = 10**.
- Fix **Asset C first** (highest risk score).
- Between A (score 10, frequent low damage) and B (score 10, rare catastrophic damage), most organizations prioritize **B** if its impact could cause existential loss (bankruptcy, data breach, safety harm), or pair it with a fast preventive control while automating fixes for A.

---

### Exercise 3 (Beginner): Encoding vs Hashing vs Encryption
Your teammate stores user passwords with Base64 and stores uploaded invoice checksums with AES-256. What is wrong with both choices, and what should they use instead?

**Solution:**
- **Base64 for passwords is completely insecure:** Base64 is reversible encoding with no secret key. **Fix:** Use **Argon2id** (or bcrypt/scrypt) with a unique random salt per user.
- **AES-256 for checksums is the wrong tool:** AES is encryption for *confidentiality*, requiring key management. A checksum only needs *integrity*. **Fix:** Use **SHA-256** (or SHA-512) to verify file integrity.

---

### Exercise 4 (Core): Decode Linux Permissions
What does `chmod 750 deploy.sh` allow for Owner, Group, and Others?

**Solution:**
- `7` = `4 + 2 + 1` = **rwx** (Owner can read, write, and execute).
- `5` = `4 + 0 + 1` = **r-x** (Group can read and execute, cannot modify).
- `0` = `0 + 0 + 0` = **---** (Others have zero access).

---

### Exercise 5 (Core): Harden Session Cookies
Identify the 3 bugs in this HTTP header:
`Set-Cookie: sid=98af32; Path=/`

**Solution:**
Missing three critical flags:
1. **`HttpOnly`** — prevents XSS JavaScript from reading `document.cookie`.
2. **`Secure`** — ensures the browser never sends the session cookie over plaintext HTTP.
3. **`SameSite=Lax`** (or `Strict`) — mitigates Cross-Site Request Forgery (CSRF).
**Fixed header:** `Set-Cookie: sid=98af32; Path=/; HttpOnly; Secure; SameSite=Lax`

---

### Exercise 6 (Intermediate): Fix SQL Injection
Rewrite this vulnerable Node.js query safely:
```javascript
const sql = `SELECT * FROM orders WHERE status = '${req.query.status}' AND user_id = ${req.user.id}`;
```

**Solution:**
Use parameterized placeholders (and validate `status` against an allowlist):
```javascript
const ALLOWED = new Set(['open', 'shipped', 'delivered']);
const status = ALLOWED.has(req.query.status) ? req.query.status : 'open';
const sql = 'SELECT id, total, status FROM orders WHERE status = $1 AND user_id = $2';
const result = await db.query(sql, [status, req.user.id]);
```

---

### Exercise 7 (Intermediate): Spot the OAuth / JWT Flaws
A SPA stores a 30-day JWT inside `localStorage`, accepts any `alg` header, and skips PKCE. List the 3 risks and their fixes.

**Solution:**
1. **`localStorage` + 30-day TTL:** Any XSS attack steals a month-long admin token. **Fix:** Use short-lived access tokens (5–15 min) + rotating refresh tokens in `HttpOnly; Secure; SameSite=Lax` cookies.
2. **Accepting any `alg`:** Vulnerable to `alg: none` or algorithm-confusion attacks. **Fix:** Explicitly allowlist `RS256` or `ES256` in your JWT verifier.
3. **Skipping PKCE:** Leaves authorization codes vulnerable to interception. **Fix:** Enforce **OAuth 2.1 Authorization Code + PKCE (`S256`)**.

---

### Exercise 8 (Intermediate): Identify OWASP Top 10:2025 Categories
Map each bug to its OWASP Top 10:2025 category:
(a) An app lets users pass `?imageUrl=http://169.254.169.254/latest/meta-data/`.
(b) A catch block returns `return true` when the authorization service crashes.
(c) A build installs an unverified typosquatted npm package that steals CI secrets.

**Solution:**
- **(a) A01:2025 – Broken Access Control** (absorbs SSRF in the 2025 edition).
- **(b) A10:2025 – Mishandling of Exceptional Conditions** (fail-open error handling).
- **(c) A03:2025 – Software Supply Chain Failures**.

---

### Exercise 9 (Advanced): Zero Trust vs Castle-and-Moat
Your company requires VPN access for all internal microservices, and once on the VPN, every service can query the production billing database directly with a shared password. Identify 3 Zero Trust improvements.

**Solution:**
1. **Replace flat network trust with identity:** Put every service behind **mTLS / SPIFFE** workload identities so each call is mutually authenticated.
2. **Enforce micro-segmentation & least privilege:** Only the `billing-api` service gets network and database access to the billing DB; all others are denied.
3. **Eliminate shared static passwords:** Use short-lived dynamic database credentials (e.g., Vault / IAM DB Auth) rotated automatically, with full query audit logging.

---

### Exercise 10 (Advanced): Incident Containment Order
A developer accidentally commits an active AWS secret access key to a public GitHub repository. Put these actions in the **correct priority order**:
(A) Rewrite Git history with `git filter-repo`
(B) Rotate/revoke the exposed IAM key in AWS
(C) Check CloudTrail logs for unauthorized API calls using that key
(D) Enable Gitleaks pre-commit scanning

**Solution:**
Correct order: **`B → C → A → D`**.
1. **`B` (First — seconds):** Revoke/deactivate the key immediately! Bots scrape public GitHub repos within *seconds*—rewriting Git history first wastes precious time while the key stays live.
2. **`C` (Second — minutes):** Inspect CloudTrail to verify whether the attacker created IAM users, launched crypto-mining instances, or read S3 data.
3. **`A` (Third):** Scrub the dead key from repository history for hygiene.
4. **`D` (Fourth):** Add automated secret scanning and switch to short-lived OIDC IAM roles so it cannot happen again.

---

## Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist

### 10 Common Beginner Mistakes (And How to Avoid Them)
1. **Treating Base64 or client-side validation as security.** Always enforce controls on the *server*.
2. **Rolling your own cryptography.** Use battle-tested libraries (`libsodium`, Web Crypto, OpenSSL, Argon2id, AES-256-GCM).
3. **Relying on "Security by Obscurity."** Hiding `/admin-secret-99` does not replace authentication and authorization.
4. **Failing open on errors.** When auth, rate limits, or input checks throw an exception, **deny** and log—never silently allow.
5. **Checking only the happy path.** Attackers send negative numbers, empty arrays, 50 MB strings, and unexpected JSON keys.
6. **Sharing credentials across environments.** Never use production secrets on a developer laptop or CI test branch.
7. **Forgetting to rotate or revoke after a leak.** Deleting a commit does *not* invalidate a leaked API key.
8. **Ignoring logging & alerting.** If you have no audit logs, you cannot detect or investigate a breach.
9. **Assuming a WAF or firewall fixes buggy code.** Defense in depth layers them; it never excuses missing parameterized queries or IDOR checks.
10. **Practicing on unauthorized targets.** Always stick to local labs and explicitly authorized environments.

### Self-Assessment Mastery Checklist

Check off each skill as you can perform it *without looking up notes*:

**Level 1 — Beginner**
- [ ] Explain CIA Triad, risk = likelihood × impact, and the 4 risk treatments with real examples.
- [ ] Build a prioritized Risk Register for a personal or team system.

**Level 2 — Core Foundations**
- [ ] Explain IP, DNS, TCP handshake, common ports (22, 53, 80, 443, 5432, 6379), and Linux permissions (`600`, `644`, `750`).
- [ ] Correctly choose between encoding, hashing, symmetric encryption, asymmetric encryption, and digital signatures.
- [ ] Configure secure cookies (`HttpOnly`, `Secure`, `SameSite`) and core HTTP security headers (HSTS, CSP, `nosniff`).

**Level 3 — Intermediate Builder**
- [ ] Spot and fix all OWASP Top 10:2025 categories (including SSRF under A01, supply chain A03, and fail-open A10).
- [ ] Run a 4-question STRIDE threat modeling session using a Data Flow Diagram.
- [ ] Implement OAuth 2.1 + PKCE and validate JWTs safely (`alg` pinning, `iss`, `aud`, `exp`).
- [ ] Add automated SAST, SCA, secret scanning, and IaC checks into a CI pipeline.

**Level 4 — Advanced Mastery**
- [ ] Design a Zero Trust workload architecture using mTLS/SPIFFE, NetworkPolicies, and non-root distroless containers.
- [ ] Generate an SBOM, sign images with Cosign, and enforce signature verification at Kubernetes admission time.
- [ ] Execute a NIST SP 800-61 incident response playbook (Detect → Contain → Eradicate → Recover → Post-Incident).
- [ ] Map concrete technical controls to **NIST CSF 2.0 (`Govern`)**, **ISO 27001**, **SOC 2**, **GDPR**, and **PCI-DSS**.

> **Next Step:** Re-run Mini-Project 2 against a real side project you own, fix every finding, and add its threat model directly into your repository's `docs/security/` folder!
