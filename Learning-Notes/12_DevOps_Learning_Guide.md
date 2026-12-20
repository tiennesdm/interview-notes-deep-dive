# DevOps Learning Guide: Zero to Mastery

> **A step-by-step tutorial textbook** — written in plain English with analogies, progressive runnable commands, YAML/HCL configs, expected outputs, ASCII architecture diagrams, mini-projects, and hands-on exercises with complete solutions. This is *not* an interview Q&A sheet; follow it in order, run the commands in a safe lab folder, and verify every step.

---

## Course Overview

**DevOps** is the engineering discipline that turns code on a laptop into **reliable, secure, observable software running for real users** — quickly, repeatably, and without 3 a.m. heroics.

Think of a modern software team like a **restaurant**:
- **Developers** invent the recipe (application code).
- **DevOps / Platform Engineers** build the automated kitchen, health inspections, delivery fleet, gas/electricity supply, and smoke alarms so every dish leaves the pass identically at scale.

- **Audience:** Developers, IT engineers, and beginners moving into DevOps, Cloud, SRE, or Platform Engineering.
- **Estimated Total Time:** 8 weeks at 60–90 minutes/day.
- **Companion Volume:** Pair with `10_DevOps_Interview_Notes.md` once you finish this textbook to practice rapid-fire Q&A.

### Prerequisites

- Comfort opening a terminal / command prompt.
- Zero prior Linux, Docker, Kubernetes, or Terraform experience required for Module 1.
- A macOS, Linux, or Windows (WSL2 Ubuntu) machine; free Docker Desktop or Colima recommended.

### Recommended 8-Week Study Timeline

| Week | Focus | Outcome |
| :--- | :--- | :--- |
| **Week 1** | Module 1 (DevOps mindset, terminal setup, first Bash script) | Comfortable navigating the CLI and scripting basics |
| **Week 2** | Module 2 (Linux files, permissions, processes, networking, Git) | Can diagnose running services and collaborate safely with Git |
| **Week 3** | Module 2 (Bash scripting + Docker & Compose) | Can containerize any app with a clean multi-stage Dockerfile |
| **Week 4** | Module 3 (GitHub Actions CI/CD + keyless OIDC) | Automated build/test/push pipeline with zero static cloud keys |
| **Week 5** | Module 3 (Kubernetes core + Terraform IaC & remote state) | Can deploy, expose, autoscale, and provision infrastructure as code |
| **Week 6** | Module 4 (Helm, ArgoCD GitOps, K8s security, Observability, SRE, DevSecOps) | Understands production-grade security, monitoring, and supply chain |
| **Week 7** | Module 5 (Build all 3 Mini-Projects) | End-to-end portfolio repo with Bash, CI/CD, Terraform & K8s |
| **Week 8** | Module 6 & 7 (10 Exercises + Mistakes Audit + Checklist) | Verified operational mastery |

### Learning Objectives

By the end of this course, you will be able to:

1. Navigate Linux confidently, manage permissions/processes, and debug DNS/TCP/HTTP issues.
2. Write safe, defensive Bash scripts using `set -euo pipefail` and clean Git workflows.
3. Containerize applications with lean, non-root, multi-stage `Dockerfile`s and `docker-compose.yml`.
4. Build CI/CD pipelines in **GitHub Actions** using keyless **OIDC** authentication.
5. Deploy and operate workloads on **Kubernetes** (Deployments, Services, Ingress, Probes, HPA, ConfigMaps/Secrets).
6. Provision repeatable infrastructure using **Terraform** modules and locked remote state.
7. Operate production safely using **Helm**, **ArgoCD GitOps**, **RBAC/NetworkPolicies**, **Prometheus/Grafana/Loki/OpenTelemetry**, **SLI/SLOs**, and **Trivy/SBOM/Cosign**.

---

## Table of Contents

- [Module 1: Absolute Beginner](#module-1-absolute-beginner)
- [Module 2: Core Foundations](#module-2-core-foundations)
- [Module 3: Intermediate Builder Level](#module-3-intermediate-builder-level)
- [Module 4: Advanced Mastery](#module-4-advanced-mastery)
- [Module 5: 3 Progressive Mini-Projects](#module-5-3-progressive-mini-projects)
- [Module 6: 10 Practice Exercises with Complete Solutions](#module-6-10-practice-exercises-with-complete-solutions)
- [Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist](#module-7-common-beginner-mistakes--self-assessment-mastery-checklist)

---

## Module 1: Absolute Beginner

### 1.1 The DevOps Loop (CALMS)

DevOps stands on **CALMS**: **C**ulture, **A**utomation, **L**ean, **M**easurement, **S**haring. Tools matter, but *removing manual, error-prone handoffs* is the real goal.

```text
  [Plan] ──► [Code] ──► [Build] ──► [Test]
    ▲                                  │
    │                                  ▼
  [Monitor] ◄── [Operate] ◄── [Deploy] ◄── [Release]
```

Every time a developer pushes code, the pipeline should automatically build it, test it, scan it for vulnerabilities, deploy it safely, and watch metrics so a broken release is caught in seconds — not by angry customers on Twitter.

### 1.2 Local Lab Setup

```bash
# Check core tools (macOS/Linux/WSL2)
git --version
docker --version
curl --version

# Configure your Git identity once
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global pull.rebase true

# Generate a modern Ed25519 SSH key for GitHub / servers
ssh-keygen -t ed25519 -C "you@example.com"
```

### 1.3 Your First Automation Script

Create `system_check.sh`, make it executable, and run it:

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "=== System Health Snapshot ==="
echo "Host:   $(hostname)"
echo "User:   $(whoami)"
echo "Date:   $(date -u '+%Y-%m-%d %H:%M:%S UTC')"
echo "Disk /: $(df -h / | awk 'NR==2 {print $5 " used (" $4 " free)"}')"
```

```bash
chmod +x system_check.sh
./system_check.sh
```

**Expected Output:**

```text
=== System Health Snapshot ===
Host:   dev-laptop
User:   alex
Date:   2026-12-20 11:45:00 UTC
Disk /: 42% used (180Gi free)
```

---

## Module 2: Core Foundations

### 2.1 Linux Essentials: Filesystem, Pipes & Text Tools

Everything in Linux is a file, organized as a single tree rooted at `/`:

| Directory | Purpose |
| :--- | :--- |
| `/etc` | System & service configuration files (e.g., `/etc/nginx/nginx.conf`) |
| `/var/log` | Application and system logs |
| `/usr/local/bin` | User-installed CLI binaries |
| `/home/<user>` | Personal files & dotfiles |
| `/tmp` | Temporary files (cleared on reboot) |

**Pipes (`|`) and Redirection (`>`, `>>`, `2>&1`):**
Chain small tools like Lego bricks instead of writing giant scripts:

```bash
# Find the top 5 IP addresses hitting an nginx access log
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head -n 5

# Filter JSON output cleanly with jq
curl -s https://api.github.com/zen
echo '{"service":"api","status":"healthy","latency_ms":24}' | jq -r '.service + ": " + .status'

# Save both stdout and stderr to a file
./deploy.sh > deploy.log 2>&1
```

### 2.2 Permissions, Ownership & Users

Every Linux file has three permission groups: **Owner (`u`)**, **Group (`g`)**, **Others (`o`)**. Each gets **r**ead (4), **w**rite (2), e**x**ecute (1).

```text
-rwxr-xr--   1 deploy ops   1024 Dec 20 10:00 deploy.sh
 │└┬┘└┬┘└┬┘
 │ │  │  └── Others: r-- (4) = read only
 │ │  └───── Group:  r-x (5) = read + execute
 │ └──────── Owner:  rwx (7) = read + write + execute
 └────────── Type:   '-' file, 'd' directory, 'l' symlink
```

```bash
chmod 755 deploy.sh             # Executable script (rwxr-xr-x)
chmod 600 ~/.ssh/id_ed25519     # Private SSH key (owner read/write ONLY!)
chmod 644 config.yaml           # Standard config file
chown appuser:appgroup /data    # Change owner and group
```

> **Security Rule:** Never run `chmod 777` to "fix" a permission error. It makes files world-writable for every process on the machine.

### 2.3 Processes, Signals & Services

```bash
ps aux | grep nginx             # List running processes matching nginx
top                             # Live CPU / memory view (or htop)
kill -15 <pid>                  # SIGTERM: polite graceful shutdown (try first!)
kill -9 <pid>                   # SIGKILL: immediate forced kill (last resort)

# systemd services (Linux servers)
sudo systemctl status nginx
sudo systemctl restart nginx
sudo journalctl -u nginx -n 50 --no-pager
```

### 2.4 Networking Basics for Debugging

When an app "can't connect," check layers **from bottom to top**:

```bash
# 1. DNS: Does the hostname resolve to an IP?
dig +short example.com

# 2. Listening port: Is the service actually running and bound to 0.0.0.0?
ss -tulpn | grep 8080

# 3. Reachability / HTTP status + headers + timing
curl -i -sS -m 5 -w "\nTime: %{time_total}s\n" https://httpbin.org/status/200

# 4. TLS certificate expiry check
echo | openssl s_client -servername example.com -connect example.com:443 2>/dev/null \
  | openssl x509 -noout -dates
```

### 2.5 Git Workflows (Collaborate Without Losing Work)

Use **feature branches + pull requests** and keep `main` always deployable:

```bash
git checkout -b feat/add-health-check
git add app.py
git commit -m "feat(api): add /health readiness endpoint"
git push -u origin feat/add-health-check
```

**Conventional Commits** make history and automated changelogs readable: `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`, `ci:`.

**Undoing safely:**
- **`git revert <sha>`:** Creates a *new* commit that undoes an old one. **Safe on shared branches (`main`)!**
- **`git reset --hard <sha>`:** Rewrites history and destroys uncommitted work. **Only use on private local branches.**

### 2.6 Defensive Bash Scripting

Start **every** production Bash script with the unofficial strict mode:

```bash
#!/usr/bin/env bash
set -euo pipefail
# -e : exit immediately on any failing command
# -u : treat unset variables as an error
# -o pipefail : fail a pipeline if ANY command in it fails

readonly APP_NAME="${1:-my-api}"
readonly LOG_FILE="/tmp/${APP_NAME}.log"

log() {
  echo "[$(date -u '+%H:%M:%S')] $*" | tee -a "$LOG_FILE"
}

main() {
  local retries=3
  for ((i = 1; i <= retries; i++)); do
    log "Health check attempt ${i}/${retries} for ${APP_NAME}"
    sleep 1
  done
  log "Done."
}

main
```

Always **double-quote** variables (`"$var"`) so spaces never split words unexpectedly, and lint scripts with `shellcheck script.sh`.

### 2.7 Docker Basics: Images, Containers, Multi-Stage `Dockerfile` & Compose

> **Analogy:** A Docker **image** is like a *class* (or a frozen shipping container blueprint). A **container** is a running *instance* created from that image.

**Write a lean, secure multi-stage `Dockerfile`:**

```dockerfile
# ---- Stage 1: Builder (heavy build tools stay here!) ----
FROM node:22-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# ---- Stage 2: Runtime (tiny, clean, non-root!) ----
FROM node:22-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production

COPY --from=builder /app/package*.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY --from=builder /app/dist ./dist

USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

**Why order matters:** Docker caches layers top-to-bottom. Copying `package*.json` and running `npm ci` *before* `COPY . .` means code edits don't force a full dependency reinstall!

**Everyday Docker Commands:**

```bash
docker build -t my-api:1.0 .
docker run --rm -p 3000:3000 --name api my-api:1.0
docker logs -f api
docker exec -it api sh
docker ps -a
```

**Local Multi-Service Stack (`docker-compose.yml`):**

```yaml
services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgres://app:secret@db:5432/appdb
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: appdb
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d appdb"]
      interval: 5s
      timeout: 3s
      retries: 5

volumes:
  pgdata:
```

Run: `docker compose up --build -d` and tear down with `docker compose down` (add `-v` only if you want to wipe database volumes).

---

## Module 3: Intermediate Builder Level

### 3.1 CI/CD Pipelines with GitHub Actions & Keyless OIDC

**CI (Continuous Integration):** Automatically lint, test, and build on every PR.
**CD (Continuous Delivery/Deployment):** Automatically package, scan, and deploy passing builds.

**Why OIDC instead of static cloud keys?**
Never paste long-lived `AWS_SECRET_ACCESS_KEY` tokens into GitHub Secrets — if leaked, attackers keep access forever. With **OIDC (OpenID Connect)**, GitHub asks your cloud (AWS/GCP/Azure) for a **short-lived, scoped token valid for ~1 hour**, tied strictly to your repo and branch.

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  id-token: write      # Required for OIDC!
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.13"
          cache: "pip"
      - run: pip install pytest ruff
      - run: ruff check .
      - run: pytest -q

  build-and-push:
    needs: test
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Configure AWS via keyless OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-deployer
          aws-region: us-east-1
      - name: Build & tag image with immutable commit SHA
        run: |
          IMAGE_TAG="${GITHUB_SHA::7}"
          docker build -t "my-api:${IMAGE_TAG}" .
          echo "Built my-api:${IMAGE_TAG}"
```

> **Pro Tip:** Always tag container images with the immutable **Git commit SHA** (not `:latest`). With `:latest`, you can't tell what's running or roll back reliably.

### 3.2 Kubernetes Core Architecture & Objects

Kubernetes is a **container orchestrator** — like an autopilot fleet manager that keeps your desired number of healthy containers running across a cluster of machines.

```text
+----------------------- Control Plane -----------------------+
|  API Server   |   Scheduler   |  Controller Mgr  |   etcd   |
+-------------------------------------------------------------+
                        │  schedules & reconciles
          ┌─────────────┴─────────────┐
          ▼                           ▼
+---- Worker Node 1 ----+   +---- Worker Node 2 ----+
|  kubelet / kube-proxy |   |  kubelet / kube-proxy |
|  [Pod]  [Pod]  [Pod]  |   |  [Pod]  [Pod]         |
+-----------------------+   +-----------------------+
```

**Core Building Blocks:**
- **Pod:** Smallest deployable unit (wraps 1+ containers sharing network & IP).
- **Deployment:** Declares desired replica count, rolling updates, and instant rollbacks.
- **Service:** Stable virtual IP & DNS name sitting in front of ephemeral Pods (`ClusterIP`, `NodePort`, `LoadBalancer`).
- **Ingress:** HTTP/HTTPS router mapping hostnames/paths (`/api`) to Services with TLS termination.
- **ConfigMap / Secret:** Non-sensitive config vs sensitive credentials injected as env vars or files.
- **Probes:**
  - `readinessProbe`: Is this Pod ready to receive user traffic?
  - `livenessProbe`: Is this Pod stuck and needs a restart?
  - `startupProbe`: Gives slow-booting apps extra time before liveness kicks in.
- **HPA (HorizontalPodAutoscaler):** Automatically scales Pod replicas up/down based on CPU or custom metrics.

```yaml
# k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-api
  labels:
    app: web-api
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  selector:
    matchLabels:
      app: web-api
  template:
    metadata:
      labels:
        app: web-api
    spec:
      containers:
        - name: api
          image: ghcr.io/acme/web-api:a1b2c3d
          ports:
            - containerPort: 8000
          envFrom:
            - configMapRef:
                name: web-api-config
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 15
            periodSeconds: 20
---
apiVersion: v1
kind: Service
metadata:
  name: web-api-svc
spec:
  selector:
    app: web-api
  ports:
    - port: 80
      targetPort: 8000
  type: ClusterIP
```

**Essential `kubectl` Commands:**

```bash
kubectl apply -f k8s/
kubectl get pods -o wide
kubectl describe pod <pod-name>
kubectl logs -f deployment/web-api --tail=100
kubectl rollout status deployment/web-api
kubectl rollout undo deployment/web-api       # Instant rollback!
```

### 3.3 Terraform Infrastructure as Code (IaC) & Remote State

Clicking around a cloud console doesn't scale and isn't auditable. **Terraform** lets you declare cloud infrastructure in `.tf` files (**HCL**), review diffs in pull requests, and apply safely.

**The Golden Workflow:** `terraform init` → `terraform fmt` → `terraform validate` → `terraform plan` → `terraform apply`.

```hcl
# main.tf
terraform {
  required_version = ">= 1.9"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.70"
    }
  }

  # ALWAYS use remote state + locking for teams (never commit terraform.tfstate!)
  backend "s3" {
    bucket         = "acme-terraform-state"
    key            = "prod/app/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}

provider "aws" {
  region = var.aws_region
}

variable "aws_region" {
  type    = string
  default = "us-east-1"
}

resource "aws_s3_bucket" "uploads" {
  bucket = "acme-prod-uploads-2026"
  tags = {
    Environment = "prod"
    ManagedBy   = "terraform"
  }
}

output "bucket_arn" {
  value = aws_s3_bucket.uploads.arn
}
```

> **State File Warning:** `terraform.tfstate` maps your `.tf` code to real cloud IDs and can contain secrets. Store it in an encrypted remote backend (S3 + DynamoDB lock, or GCS) — **never** commit it to Git!

---

## Module 4: Advanced Mastery

### 4.1 Helm: Package Manager for Kubernetes

Copy-pasting raw YAML for `dev`, `staging`, and `prod` creates drift fast. **Helm** bundles templates with environment-specific `values.yaml` files:

```text
charts/web-api/
├── Chart.yaml
├── values.yaml          # Default values
├── values-prod.yaml     # Prod overrides (replicas, limits, host)
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    └── ingress.yaml
```

```bash
helm upgrade --install web-api ./charts/web-api \
  -n prod --create-namespace -f values-prod.yaml --atomic --timeout 5m
helm rollback web-api 1 -n prod
```

`--atomic` automatically rolls back if the release fails readiness checks!

### 4.2 GitOps with ArgoCD

Traditional CI *pushes* changes into the cluster (requiring cluster-admin credentials inside CI). **GitOps** flips the model: **ArgoCD runs inside the cluster**, watches your Git repo, continuously compares live state vs desired state, and self-heals drift.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: web-api-prod
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/acme/platform-gitops.git
    targetRevision: main
    path: apps/web-api/prod
  destination:
    server: https://kubernetes.default.svc
    namespace: prod
  syncPolicy:
    automated:
      prune: true      # Delete resources removed from Git
      selfHeal: true   # Revert manual kubectl edits automatically!
```

### 4.3 Kubernetes Security: RBAC, NetworkPolicies & Pod Hardening

Follow **Least Privilege** at every layer:

1. **RBAC:** Give each app a dedicated `ServiceAccount`, `Role`, and `RoleBinding` — never `cluster-admin`.
2. **Pod Security Context:** Run as non-root, drop all Linux capabilities, make root filesystem read-only:

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]
```

3. **NetworkPolicy (Default-Deny + Explicit Allowlist):** By default in Kubernetes, every Pod can talk to every other Pod. Lock it down:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-to-api
  namespace: prod
spec:
  podSelector:
    matchLabels:
      app: web-api
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              name: ingress-nginx
      ports:
        - protocol: TCP
          port: 8000
```

### 4.4 Observability: Metrics, Logs, Traces & OpenTelemetry

Monitoring tells you *when* something broke; **observability** lets you ask *why* without redeploying.

| Pillar | Tool | Question It Answers |
| :--- | :--- | :--- |
| **Metrics** | **Prometheus + Grafana** | "Is error rate or p95 latency spiking?" |
| **Logs** | **Loki / JSON stdout** | "What exact error happened on request `req_94a`?" |
| **Traces** | **OpenTelemetry + Tempo/Jaeger** | "Which downstream service caused the 2-second delay?" |

**The Four Golden Signals (Google SRE):** **Latency**, **Traffic**, **Errors**, **Saturation**.

```promql
# Example PromQL: 5-minute HTTP 5xx error ratio (%)
100 * (
  sum(rate(http_requests_total{status=~"5.."}[5m]))
  /
  sum(rate(http_requests_total[5m]))
)
```

### 4.5 SRE: SLIs, SLOs, SLAs & Error Budgets

- **SLI (Indicator):** The *measurement* — e.g., `% of HTTP requests returning < 500 in < 300ms`.
- **SLO (Objective):** The internal *target* — e.g., `99.9% over 30 days`.
- **SLA (Agreement):** The legal *contract* with financial penalties (usually looser than your SLO).
- **Error Budget:** `100% - SLO`. At `99.9%` over 30 days, you have **~43.2 minutes** of allowed downtime per month. When budget runs low, freeze risky feature launches and prioritize reliability!

### 4.6 DevSecOps Supply Chain: Trivy, SBOM & Cosign

Shift security left into CI so bad containers never reach production:

```bash
# 1. Scan container image for CRITICAL/HIGH CVEs (fail CI on fixable criticals)
trivy image --severity HIGH,CRITICAL --exit-code 1 ghcr.io/acme/web-api:a1b2c3d

# 2. Generate a Software Bill of Materials (SBOM) in CycloneDX format
trivy image --format cyclonedx --output sbom.json ghcr.io/acme/web-api:a1b2c3d

# 3. Sign image cryptographically using Cosign (keyless via Sigstore/OIDC)
cosign sign --yes ghcr.io/acme/web-api@sha256:<digest>
```

### 4.7 Chaos Engineering & Incident Drills

Don't discover your runbooks are outdated during a real outage. Run quarterly **Game Days**:
1. Define a **steady-state hypothesis** (e.g., error rate < 0.1%).
2. Inject a controlled fault in staging (kill a Pod, add 200ms network latency, simulate AZ loss).
3. Verify alerts fire, autoscalers respond, and failover works automatically.
4. Write a **blameless postmortem** focused on *systems and guardrails*, never pointing fingers at individuals.

---

## Module 5: 3 Progressive Mini-Projects

### Mini-Project 1 (Beginner): Automated Backup & Rotation Bash Tool

**Goal:** Safely archive a folder, verify its SHA-256 checksum, log output, and prune backups older than 7 days.

```bash
#!/usr/bin/env bash
# backup.sh
set -euo pipefail

SRC_DIR="${1:-./data}"
BACKUP_DIR="${2:-./backups}"
RETENTION_DAYS="${3:-7}"
STAMP="$(date -u '+%Y%m%d_%H%M%S')"
ARCHIVE="${BACKUP_DIR}/backup_${STAMP}.tar.gz"

mkdir -p "$BACKUP_DIR"

if [[ ! -d "$SRC_DIR" ]]; then
  echo "ERROR: Source directory '$SRC_DIR' does not exist." >&2
  exit 1
fi

tar -czf "$ARCHIVE" -C "$SRC_DIR" .
sha256sum "$ARCHIVE" > "${ARCHIVE}.sha256" 2>/dev/null || shasum -a 256 "$ARCHIVE" > "${ARCHIVE}.sha256"

# Prune old archives safely
find "$BACKUP_DIR" -name 'backup_*.tar.gz*' -type f -mtime +"$RETENTION_DAYS" -delete

echo "SUCCESS: Created $ARCHIVE ($(du -h "$ARCHIVE" | cut -f1))"
```

Test it: `mkdir -p data && echo "hello" > data/test.txt && chmod +x backup.sh && ./backup.sh`

---

### Mini-Project 2 (Intermediate): Containerized API + Postgres + GitHub Actions CI

**Goal:** Ship a reproducible local stack with `docker-compose.yml` and validate the container build + Trivy scan in CI.

```yaml
# .github/workflows/container-ci.yml
name: Container Build & Scan
on: [push, pull_request]

jobs:
  build-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build Docker image
        run: docker build -t local/api:${{ github.sha }} .
      - name: Run Trivy vulnerability scan
        uses: aquasecurity/trivy-action@0.28.0
        with:
          image-ref: local/api:${{ github.sha }}
          severity: CRITICAL
          ignore-unfixed: true
          exit-code: "1"
```

Combine with the multi-stage `Dockerfile` and `docker-compose.yml` from Module 2.7 so developers run `docker compose up --build` locally and CI enforces the exact same image build plus CVE scanning.

---

### Mini-Project 3 (Advanced): Production Kubernetes Blueprint (Terraform + HPA + Alert Rule)

**Goal:** Tie IaC, autoscaling, and Prometheus alerting together.

```yaml
# k8s/hpa-and-alert.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-api-hpa
  namespace: prod
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-api
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
---
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: web-api-alerts
  namespace: prod
spec:
  groups:
    - name: web-api.rules
      rules:
        - alert: HighErrorRate
          expr: |
            (sum(rate(http_requests_total{app="web-api",status=~"5.."}[5m]))
             / sum(rate(http_requests_total{app="web-api"}[5m]))) > 0.02
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "web-api 5xx error rate above 2% for 5 minutes"
```

---

## Module 6: 10 Practice Exercises with Complete Solutions

### Exercise 1 (Beginner): Find Largest Files in a Directory
List the top 5 largest files inside `/var/log` (or `.`) sorted biggest-first.
<details><summary><strong>Solution</strong></summary>

```bash
du -ah . 2>/dev/null | sort -hr | head -n 5
```
</details>

### Exercise 2 (Beginner): Fix Overly Permissive SSH Key
Your SSH key throws `"UNPROTECTED PRIVATE KEY FILE"`. Fix the permissions.
<details><summary><strong>Solution</strong></summary>

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```
</details>

### Exercise 3 (Beginner): Count HTTP 500 Errors in an Access Log
Count how many lines in `access.log` contain `" 500 "`.
<details><summary><strong>Solution</strong></summary>

```bash
grep -c " 500 " access.log
```
</details>

### Exercise 4 (Beginner): Safe Undo on Shared `main` Branch
You pushed a bad commit `abc1234` to `main`. Undo it *without* rewriting shared history.
<details><summary><strong>Solution</strong></summary>

```bash
git revert abc1234 --no-edit
git push origin main
```
</details>

### Exercise 5 (Intermediate): Debug a Failing Bash Script
Add strict mode and quote variables in: `cd $DIR; rm -rf *`.
<details><summary><strong>Solution</strong></summary>

```bash
#!/usr/bin/env bash
set -euo pipefail
TARGET_DIR="${1:?Usage: script.sh <dir>}"
[[ -d "$TARGET_DIR" ]] || exit 1
rm -rf -- "${TARGET_DIR:?}"/*
```
</details>

### Exercise 6 (Intermediate): Optimize Docker Layer Caching
A Python `Dockerfile` copies `.` before running `pip install -r requirements.txt`. Fix it so code edits reuse the cached dependency layer.
<details><summary><strong>Solution</strong></summary>

```dockerfile
FROM python:3.13-slim
WORKDIR /app
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
```
</details>

### Exercise 7 (Intermediate): Inspect Why a Kubernetes Pod Is Stuck in `CrashLoopBackOff`
List the 3 commands you run first to diagnose it.
<details><summary><strong>Solution</strong></summary>

```bash
kubectl describe pod <pod-name> -n <ns>
kubectl logs <pod-name> -n <ns> --previous
kubectl get events -n <ns> --sort-by=.lastTimestamp | tail -n 20
```
</details>

### Exercise 8 (Intermediate): Add a Validation Rule to a Terraform Variable
Ensure `var.env` only accepts `"dev"`, `"staging"`, or `"prod"`.
<details><summary><strong>Solution</strong></summary>

```hcl
variable "env" {
  type = string
  validation {
    condition     = contains(["dev", "staging", "prod"], var.env)
    error_message = "env must be one of: dev, staging, prod."
  }
}
```
</details>

### Exercise 9 (Advanced): Least-Privilege Read-Only Kubernetes Role
Create a `Role` allowing a CI auditor to only `get` and `list` Pods in namespace `prod`.
<details><summary><strong>Solution</strong></summary>

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: prod
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list"]
```
</details>

### Exercise 10 (Advanced): PromQL p95 Latency Query
Write a PromQL query for the 95th percentile request latency over 5 minutes using histogram `http_request_duration_seconds_bucket`.
<details><summary><strong>Solution</strong></summary>

```promql
histogram_quantile(
  0.95,
  sum(rate(http_request_duration_seconds_bucket[5m])) by (le)
)
```
</details>

---

## Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist

### 7.1 Top 10 Common Beginner Mistakes (Wrong vs Right)

| # | Wrong | Right | Why |
| :--- | :--- | :--- | :--- |
| 1 | `chmod 777 file` | `chmod 644` / `755` / `600` | Never expose world-writable files |
| 2 | Tagging Docker images `:latest` | Tag with immutable Git SHA | Enables reproducible deploys & rollbacks |
| 3 | Running containers as `root` | Add `USER nonroot` + `runAsNonRoot: true` | Limits blast radius of container escapes |
| 4 | Committing `.env` or `terraform.tfstate` | Use `.gitignore` + secret manager + remote state | Prevents credential leaks |
| 5 | Static AWS keys in GitHub Secrets | Keyless **OIDC** federation | Short-lived tokens, zero key rotation |
| 6 | Bash scripts without `set -euo pipefail` | Always enable strict mode + quote `"$vars"` | Stops silent partial failures |
| 7 | `git reset --hard` on `main` | `git revert <sha>` | Preserves shared commit history |
| 8 | K8s Pods with no `requests`/`limits`/probes | Always set resources + readiness/liveness | Stops OOM cascades & bad traffic routing |
| 9 | Manual `kubectl edit` in prod | Commit changes to Git (ArgoCD syncs) | Eliminates invisible config drift |
| 10 | Alerting on every CPU spike | Alert on **SLO burn / user symptoms** | Prevents alert fatigue & 3 a.m. noise |

### 7.2 Self-Assessment Mastery Checklist

**Beginner**
- [ ] I can navigate Linux, inspect logs with `grep`/`awk`/`jq`, and fix file permissions properly.
- [ ] I can diagnose DNS, port binding, and HTTP/TLS issues using `dig`, `ss`, and `curl`.
- [ ] I can write safe Bash scripts with `set -euo pipefail` and use Git feature branches cleanly.

**Intermediate**
- [ ] I can write a cached, multi-stage, non-root `Dockerfile` and local `docker-compose.yml`.
- [ ] I can build a GitHub Actions CI/CD pipeline using keyless **OIDC** authentication.
- [ ] I can deploy, expose, probe, autoscale, and roll back workloads on **Kubernetes**.
- [ ] I can provision cloud resources with **Terraform** modules and locked remote state.

**Advanced & Mastery**
- [ ] I can package K8s apps with **Helm** and reconcile them continuously with **ArgoCD GitOps**.
- [ ] I enforce RBAC least privilege, NetworkPolicies, and hardened Pod security contexts.
- [ ] I can read golden-signal dashboards, write PromQL queries, and define **SLIs/SLOs/Error Budgets**.
- [ ] I run **Trivy** scans, generate SBOMs, sign images with **Cosign**, and run blameless postmortems.
