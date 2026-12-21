# DevOps, Kubernetes & SRE — Complete Interview Preparation Notes

**Target Roles:** DevOps Engineer, Site Reliability Engineer (SRE), Platform Engineer, Cloud Infrastructure Engineer, Staff Infrastructure Engineer
**Difficulty Progression:** `Basic → Intermediate → Advanced → Staff / Architect`

## Table of Contents

1. [Fundamentals (Basic)](#1-fundamentals-basic)
2. [Core Mechanics & Architecture (Intermediate)](#2-core-mechanics--architecture-intermediate)
3. [Advanced & Production Patterns](#3-advanced--production-patterns)
4. [Architecture Diagram](#4-architecture-diagram)
5. [Top 24 Interview Questions & Deep Answers](#5-top-24-interview-questions--deep-answers)
6. [Common Pitfalls & Anti-Patterns](#6-common-pitfalls--anti-patterns)
7. [2-Minute Quick Revision Cheat Sheet](#7-2-minute-quick-revision-cheat-sheet)

---

## 1. Fundamentals (Basic)

### 1.1 The DevOps Mental Model
DevOps is the convergence of software development (`Dev`) and IT operations (`Ops`) around three core principles (*The Three Ways*):
1. **Flow (Left → Right):** Accelerate delivery from commit to production using small batch sizes, automation, and eliminating handoff bottlenecks.
2. **Feedback (Right → Left):** Surface failures immediately via CI checks, automated tests, observability, and alerting so defects are fixed before reaching users.
3. **Continual Learning & Experimentation:** Foster blameless postmortems, game days, chaos engineering, and shared ownership (`you build it, you run it`).

### 1.2 Linux Essentials for DevOps
Understanding Linux processes, filesystems, networking, and signals is non-negotiable in interviews.

| Area | Essential Commands | What to Know |
|---|---|---|
| **Process & Signals** | `ps aux`, `top`/`htop`, `kill -15 <pid>`, `kill -9 <pid>` | `SIGTERM (15)` allows graceful shutdown (close DB pools, drain HTTP); `SIGKILL (9)` cannot be caught or ignored |
| **Memory & CPU** | `free -h`, `uptime`, `vmstat 1`, `lscpu`, `sar` | Load average is runnable + uninterruptible (`D` state, often I/O wait) tasks over 1/5/15m |
| **Disk & I/O** | `df -h`, `df -i`, `du -sh *`, `iostat -xz 1`, `lsof +L1` | Disk full can be **inode exhaustion** (`df -i`) or **deleted-but-open files** (`lsof +L1`) |
| **Networking** | `ss -tulpn`, `ip a`, `dig`, `curl -v`, `tcpdump`, `mtr` | `ss` replaces `netstat`; inspect TCP states (`SYN_SENT`, `TIME_WAIT`, `CLOSE_WAIT`) |
| **Systemd & Logs** | `systemctl status`, `journalctl -u app -f --since "10m ago"` | Unit files live in `/etc/systemd/system/`; `Restart=on-failure` keeps daemons alive |
| **Permissions** | `chmod`, `chown`, `umask`, `setuid/setgid`, `stat` | `chmod 600` for SSH keys; avoid `777` in production |

```bash
# Classic incident triage one-liners
lsof +L1 | grep deleted                      # Find open unlinked files holding disk space
ss -s                                        # Summary of TCP socket states
ss -tlnp | grep :8080                        # Which PID is listening on 8080?
curl -w "dns:%{time_namelookup} conn:%{time_connect} ttfb:%{time_starttransfer} total:%{time_total}\n" -o /dev/null -s https://api.example.com/health
```

### 1.3 Git Workflows

| Workflow | Branching Model | Best For | Trade-off |
|---|---|---|---|
| **Trunk-Based Development** | Short-lived feature branches (<1 day) merged into `main` behind feature flags | High-velocity SaaS, continuous deployment, DORA Elite teams | Requires strong automated tests & feature flagging |
| **GitHub Flow** | Feature branches off `main`, PR review, merge → deploy | Web apps & microservices | Simple, poor fit when maintaining multiple release versions |
| **GitFlow** | `main`, `develop`, `feature/*`, `release/*`, `hotfix/*` | Versioned packaged software, strict regulatory release trains | Long-lived branches, painful merge conflicts |

- **Merge vs Rebase:** `git merge` preserves exact DAG history (use `--no-ff` or squash merge on PRs). `git rebase` replays commits linearly onto a new base — **never rebase shared/public branches** (`main`, release branches).
- **`git revert` vs `git reset`:** `revert` creates a new inverse commit (safe on shared branches); `reset --hard` rewrites history (local-only or emergency force-with-lease).

### 1.4 Docker Basics & Multi-Stage Builds
Containers are **Linux processes** isolated by kernel primitives — not lightweight VMs (they share the host kernel).

```dockerfile
# Stage 1: Build stage (contains compiler, dev deps, build cache)
FROM node:22-alpine AS builder
WORKDIR /app
# Copy manifests first to maximize layer cache hits
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build && npm prune --omit=dev

# Stage 2: Minimal runtime stage (no build tools, non-root user)
FROM node:22-alpine AS runtime
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
WORKDIR /app
COPY --from=builder --chown=appuser:appgroup /app/dist ./dist
COPY --from=builder --chown=appuser:appgroup /app/node_modules ./node_modules
COPY --from=builder --chown=appuser:appgroup /app/package.json ./
USER appuser
EXPOSE 3000
ENTRYPOINT ["node", "dist/server.js"]
```

**Image optimization rules:**
- Order instructions from **least frequently changing** (`apk add`, `package.json`) to **most frequently changing** (`COPY . .`).
- Use `distroless`, `scratch`, or `alpine` base images to shrink attack surface and pull latency.
- Always run as non-root (`USER`), pin base image digests (`@sha256:...`), and use `.dockerignore` (exclude `.git`, `node_modules`, `.env`).
- Prefer **exec form** `ENTRYPOINT ["node", "server.js"]` over shell form so the app runs as PID 1 and receives `SIGTERM` directly.

---

## 2. Core Mechanics & Architecture (Intermediate)

### 2.1 Container Internals (Under the Hood)
Docker Engine sits atop `containerd` → `runc` (OCI runtime). When you run `docker run`, the kernel uses:

| Kernel Primitive | Responsibility | Example / Interview Detail |
|---|---|---|
| **Namespaces** | **Isolation** (what a process can *see*) | `pid` (process tree), `net` (NICs, ports, routing), `mnt` (mount points), `ipc` (shared mem), `uts` (hostname), `user` (UID/GID mapping), `cgroup` |
| **cgroups (v2)** | **Resource limiting & accounting** (what a process can *use*) | CPU shares/quota (`cpu.max`), memory hard limit (`memory.max` → triggers **OOMKiller** with exit code `137`), PID limit (`pids.max`) |
| **OverlayFS (UnionFS)** | **Copy-on-Write (CoW) layered filesystem** | `lowerdir` (immutable read-only image layers), `upperdir` (writable container layer), `merged` (unified view) |
| **Capabilities & Seccomp** | **Least-privilege syscalls** | Drop `CAP_ALL`, add only `NET_BIND_SERVICE`; seccomp blocks dangerous syscalls (`ptrace`, `reboot`, `mount`) |

> **Container vs VM:** Containers share the host kernel (ms boot, MB overhead, weaker isolation boundary). VMs run a full guest kernel atop a hypervisor (seconds boot, GB overhead, strong hardware isolation). MicroVMs (Firecracker, Kata Containers) blend both.

### 2.2 CI/CD Pipeline Architecture
A production CI/CD pipeline separates **CI (Continuous Integration: build, test, scan, package immutable artifact)** from **CD (Continuous Delivery/Deployment: promote artifact across environments with verification)**.

```yaml
# Production GitHub Actions CI pipeline (abbreviated)
name: ci-build-and-promote
on:
  push:
    branches: [main]
permissions:
  contents: read
  id-token: write       # OIDC federation (no long-lived cloud keys!)
  security-events: write

jobs:
  build-test-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run unit tests & lint
        run: npm ci && npm run lint && npm test -- --ci
      - name: Build container image
        run: docker build -t ghcr.io/org/api:${{ github.sha }} .
      - name: Scan image (Trivy)
        uses: aquasecurity/trivy-action@0.28.0
        with:
          image-ref: ghcr.io/org/api:${{ github.sha }}
          exit-code: '1'
          severity: 'CRITICAL,HIGH'
      - name: Sign & push (Cosign + SHA tag, never mutable :latest)
        run: |
          docker push ghcr.io/org/api:${{ github.sha }}
          cosign sign --yes ghcr.io/org/api:${{ github.sha }}
```

| CI/CD Tool | Architecture | Strengths | Watch-outs |
|---|---|---|---|
| **GitHub Actions** | YAML workflows, hosted/self-hosted runners | Native PR/OIDC integration, huge marketplace | Runner minutes cost; pin actions to commit SHAs for supply-chain security |
| **GitLab CI** | `.gitlab-ci.yml`, GitLab Runners, built-in registry | All-in-one DevSecOps platform, strong DAG (`needs:`) | Self-hosted maintenance overhead |
| **Jenkins** | Controller + dynamic agents, Groovy `Jenkinsfile` | Extreme flexibility, legacy plugin ecosystem | Plugin sprawl, controller SPOF, high operational toil |

### 2.3 Kubernetes Architecture & Core Primitives

**Control Plane:**
- `kube-apiserver`: Single REST gateway & source of truth; authenticates, authorizes, runs admission webhooks, persists to etcd.
- `etcd`: Distributed Raft-backed key-value store containing all cluster state (must be backed up + encrypted at rest).
- `kube-scheduler`: Watches unscheduled Pods, runs **Filtering** (nodeSelector, taints/tolerations, affinity, resource requests) → **Scoring** (spread, bin-pack) → binds Pod to Node.
- `kube-controller-manager`: Reconciliation loops (`desired state` == `actual state`), e.g., Deployment, ReplicaSet, Node, EndpointSlice controllers.

**Worker Node:**
- `kubelet`: Node agent; pulls container images via CRI (`containerd`), reports Pod/Node health, executes probes.
- `kube-proxy` (or **Cilium eBPF**): Programs `iptables`/`IPVS`/eBPF rules to route Service virtual IPs (ClusterIP) to healthy Pod IPs.
- **CNI plugin** (Calico, Cilium, Flannel): Allocates Pod IPs and enforces `NetworkPolicy`.

**Key Workloads & Objects Comparison:**

| Object | Primary Use Case | Identity / Storage |
|---|---|---|
| **Deployment** | Stateless web/API apps | Ephemeral Pod names, shared PVC rarely used, ReplicaSet-managed |
| **StatefulSet** | Databases, Kafka, ZooKeeper | Sticky DNS (`pod-0.svc`), ordered start/stop, unique PVC per ordinal via `volumeClaimTemplates` |
| **DaemonSet** | Log collectors (Fluent Bit), node exporters, CNI | Exactly 1 Pod per (matching) Node |
| **Job / CronJob** | Batch processing, backups, migrations | Runs to completion (`completions`, `backoffLimit`, `concurrencyPolicy: Forbid`) |
| **ConfigMap / Secret** | Non-sensitive config / credentials | Secrets are **base64-encoded, NOT encrypted** by default! Enable KMS encryption at rest or use External Secrets Operator |

**Service Types:**
- `ClusterIP`: Internal virtual IP reachable only inside the cluster (default).
- `NodePort`: Opens static port `30000–32767` on every Node (rarely used directly in prod).
- `LoadBalancer`: Provisions cloud L4/L7 load balancer (ALB/NLB/CLB).
- `Headless Service (clusterIP: None)`: Returns Pod IPs directly via DNS — used with StatefulSets and gRPC client-side load balancing.
- `Ingress` / **Gateway API**: L7 HTTP/HTTPS routing (host/path rules, TLS termination). Gateway API is the modern successor to Ingress with role-oriented `GatewayClass` → `Gateway` → `HTTPRoute`.

### 2.4 Kubernetes Probes, Resources & RBAC

| Probe | Failure Action | Best For |
|---|---|---|
| **startupProbe** | Kills container if it fails past `failureThreshold * periodSeconds` (disables liveness/readiness until passing) | Slow-starting apps (JVM, ML model loading) |
| **livenessProbe** | **Restarts** the container | Detecting deadlocks / wedged event loops (never check external DB here!) |
| **readinessProbe** | **Removes Pod IP from Service endpoints** (no restart) | Temporary dependency unavailability or warmup/graceful shutdown |

```yaml
resources:
  requests: { cpu: "250m", memory: "256Mi" }   # Used by Scheduler + HPA
  limits:   { memory: "512Mi" }                # Omit CPU limits to avoid CFS throttling! (or size carefully)
```
> **Requests vs Limits:** Memory is **incompressible** — exceeding `limits.memory` triggers OOMKill (`137`). CPU is **compressible** — exceeding `limits.cpu` causes CFS quota throttling (latency spikes). Many high-scale shops set `requests.cpu` accurately and omit `limits.cpu` (or use `requests == limits` for `Guaranteed` QoS).

**RBAC Hierarchy:** `Subject` (`User`, `Group`, `ServiceAccount`) ← `RoleBinding` / `ClusterRoleBinding` → `Role` (namespaced) / `ClusterRole` (cluster-wide). Always follow least privilege (`get/list/watch` only when needed; never grant wildcard `*` on `secrets` or `pods/exec`).

### 2.5 Production-Grade Kubernetes Manifest Blueprint
Every stateless microservice in production should ship with these reliability & security defaults:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payments-api
  namespace: prod
spec:
  replicas: 3
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0          # Never drop below desired capacity
      maxSurge: 1
  selector:
    matchLabels: { app: payments-api }
  template:
    metadata:
      labels: { app: payments-api }
    spec:
      serviceAccountName: payments-api-sa
      terminationGracePeriodSeconds: 45
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels: { app: payments-api }
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        seccompProfile: { type: RuntimeDefault }
      containers:
        - name: api
          image: ghcr.io/org/payments-api:sha-9f3a1c2
          ports: [{ containerPort: 8080 }]
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
          lifecycle:
            preStop:
              exec: { command: ["sh", "-c", "sleep 5"] }  # Drain kube-proxy/ALB race
          resources:
            requests: { cpu: "250m", memory: "256Mi" }
            limits:   { memory: "512Mi" }                 # No CPU limit to avoid CFS throttle
          startupProbe:
            httpGet: { path: /healthz, port: 8080 }
            failureThreshold: 30
            periodSeconds: 2
          readinessProbe:
            httpGet: { path: /readyz, port: 8080 }
            periodSeconds: 5
            failureThreshold: 3
          livenessProbe:
            httpGet: { path: /healthz, port: 8080 }
            periodSeconds: 10
            failureThreshold: 3
          volumeMounts:
            - { name: tmp, mountPath: /tmp }
      volumes:
        - { name: tmp, emptyDir: { sizeLimit: 64Mi } }
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: payments-api-pdb
  namespace: prod
spec:
  minAvailable: 2                # Protects availability during node drains & upgrades
  selector:
    matchLabels: { app: payments-api }
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: payments-api-hpa
  namespace: prod
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: payments-api
  minReplicas: 3
  maxReplicas: 20
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: { type: Utilization, averageUtilization: 65 }
```

### 2.6 Essential PromQL & Multi-Window Burn-Rate Alerting
```promql
# Availability SLI (non-5xx ratio over 5m)
sum(rate(http_requests_total{service="payments",status!~"5.."}[5m]))
  / sum(rate(http_requests_total{service="payments"}[5m]))

# p99 request latency from histogram buckets
histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket{service="payments"}[5m])))

# Fast-burn alert (SLO = 99.9%, error budget = 0.001, 14.4x burn = 2% monthly budget in 1h!)
(
  sum(rate(http_requests_total{service="payments",status=~"5.."}[1h]))
  / sum(rate(http_requests_total{service="payments"}[1h])) > (14.4 * 0.001)
)
and
(
  sum(rate(http_requests_total{service="payments",status=~"5.."}[5m]))
  / sum(rate(http_requests_total{service="payments"}[5m])) > (14.4 * 0.001)
)
```

### 2.7 Incident Management & On-Call Lifecycle
1. **Detect & Triage:** Symptom-based page fires → Incident Commander (IC) assigned, dedicated incident channel opened.
2. **Mitigate First, Root-Cause Later:** Prioritize **rollback, feature-flag disable, traffic drain, or scale-up** over deep debugging during active outage.
3. **Communicate:** Status page & stakeholder updates on a fixed cadence (every 15–30 min for SEV-1).
4. **Resolve & Postmortem:** Blameless postmortem within 48h — timeline, customer impact, contributing factors, "what went well / got lucky", and concrete tracked remediation items.

---

## 3. Advanced & Production Patterns

### 3.1 Deployment Strategies

| Strategy | Downtime | Rollback Speed | Infra Cost | Traffic Control | Best For |
|---|---|---|---|---|---|
| **Rolling Update** | Zero | Slow-Medium | 1× (+`maxSurge`) | Coarse | Standard stateless updates |
| **Blue-Green** | Zero | Instant (flip LB) | **2×** | Binary (100% flip) | Critical releases needing instant cutover |
| **Canary** | Zero | Instant | ~1.05–1.1× | Fine (1% → 5% → 25% → 100%) | High-traffic services with SLO-gated progressive delivery (Argo Rollouts / Flagger) |
| **Recreate** | **Yes** | Slow | 1× | None | Singleton stateful schemas / legacy apps |

> **Database Expand-and-Contract Pattern:** Zero-downtime app deploys fail if migrations drop/rename columns immediately. Always: (1) **Expand** (add nullable column, dual-write), (2) backfill, (3) switch reads, (4) **Contract** (remove old column in a later release).

### 3.2 Terraform / OpenTofu (Infrastructure as Code)
- **State (`terraform.tfstate`):** Maps HCL resources to real cloud IDs and caches attributes. Always store in a **remote backend** (S3 + DynamoDB/S3 native lockfile, GCS with object locking) with versioning, encryption, and strict IAM.
- **State Locking:** Prevents concurrent `terraform apply` from corrupting state.
- **Drift Detection:** Run scheduled `terraform plan -detailed-exitcode` (exit code `2` = drift detected) and reconcile via Git PRs — never fix prod by clicking in the console ("ClickOps").
- **Workspaces vs Directory-per-Environment:** Prefer **separate root directories + separate state files/accounts** per env (`envs/dev`, `envs/prod`) over CLI workspaces so a blast-radius mistake in dev can never corrupt prod state.

```hcl
terraform {
  required_version = ">= 1.10"
  backend "s3" {
    bucket       = "acme-tf-state-prod"
    key          = "payments/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true   # Native S3 locking (Terraform 1.10+)
  }
}

module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.19.0"      # Always pin module versions
  name    = "prod-vpc"
  cidr    = "10.0.0.0/16"
}
```
- **Targeted rescue:** Use `moved {}` blocks when refactoring modules to avoid destroying/recreating stateful resources (like RDS!). Use `import {}` blocks (declarative) to adopt existing resources.

### 3.3 GitOps with Argo CD
In **Push-based CD**, CI holds cluster admin credentials and runs `kubectl apply` / `helm upgrade`. In **Pull-based GitOps**, an in-cluster controller (Argo CD / Flux) continuously reconciles cluster state against a Git repo:
- Git is the **single source of truth** (declarative, audited via PRs, trivial `git revert` rollback).
- Automatic **drift self-healing** (`selfHeal: true`, `prune: true`).
- **App-of-Apps** or **ApplicationSet** pattern scales across dozens of clusters and environments.
- CI never needs direct `kube-apiserver` credentials; CI updates the image tag in the GitOps config repo (often via Renovate / Argo CD Image Updater).

### 3.4 Observability (Three Pillars + OpenTelemetry)

| Pillar | Tooling | Purpose | Cardinality / Cost Trap |
|---|---|---|---|
| **Metrics** | Prometheus, VictoriaMetrics, Mimir, Grafana | Numerical time-series, alerting, SLO burn rates | **High-cardinality labels** (`user_id`, `request_id`, raw URL paths) explode TSDB memory |
| **Logs** | Loki, Elasticsearch/OpenSearch, Fluent Bit | Structured JSON event details | Logging raw payloads or unbounded stack traces inflates ingestion cost |
| **Traces** | OpenTelemetry Collector, Tempo, Jaeger, Honeycomb | End-to-end request waterfall across microservices | Use **tail-based sampling** (keep 100% of errors & slow traces, 1–5% of normal 200s) |

- **Golden Signals (Google SRE):** **Latency**, **Traffic**, **Errors**, **Saturation**.
- **RED Method (services):** Rate, Errors, Duration.
- **USE Method (resources):** Utilization, Saturation, Errors.

### 3.5 SRE: SLI, SLO, SLA & Error Budgets
- **SLI (Indicator):** Quantitative measure of user-facing reliability (e.g., `good_http_requests / total_http_requests` where good = status `< 500` and latency `< 300ms`).
- **SLO (Objective):** Internal target over a rolling window (e.g., **99.9% over 30 days**).
- **SLA (Agreement):** External contract with financial/legal penalty — always **looser** than the SLO (e.g., 99.5% SLA for a 99.9% SLO).
- **Error Budget:** `100% - SLO`. For 99.9% availability over 30 days (43,200 min), error budget = **43.2 minutes**.
  - **99% (two nines):** ~7.2 hours/month
  - **99.9% (three nines):** ~43.2 min/month
  - **99.95%:** ~21.6 min/month
  - **99.99% (four nines):** ~4.3 min/month
- **Multi-Window Multi-Burn-Rate Alerting:** Alert immediately if consuming budget at `14.4×` over 5m & 1h (pages on-call: 2% of monthly budget gone in 1 hour), ticket if `1×` over 3 days. Eliminates noisy static-threshold alerts.
- **Blameless Postmortems:** Focus on **systems and process gaps**, never individual blame; include timeline, root cause + contributing factors, detection gap, and owned action items with due dates.

### 3.6 DevSecOps & Supply Chain Security
- **Shift-Left Scanning:** SAST (Semgrep, CodeQL), SCA/dependency CVEs (Snyk, Dependabot), Secret scanning (Gitleaks, pre-commit hooks), IaC linting (Checkov, tfsec).
- **Container & Runtime:** Trivy/Grype image scanning, SBOM generation (Syft), image signing & admission verification (Sigstore Cosign + Kyverno / OPA Gatekeeper), runtime threat detection (Falco eBPF).
- **Kubernetes Hardening:** Pod Security Standards (`restricted`), `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `runAsNonRoot: true`, default-deny `NetworkPolicy`, mTLS service mesh (Istio / Cilium).

---

## 4. Architecture Diagram

```mermaid
flowchart LR
    Dev["Developer PR / Merge"] --> CI["CI Pipeline (GitHub Actions)<br/>Lint · Test · SAST · Trivy · Cosign"]
    CI -->|Push immutable SHA image| Reg["Container Registry<br/>(ECR / GAR / GHCR)"]
    CI -->|PR updates image tag| GitOps["GitOps Config Repo<br/>(Helm / Kustomize)"]
    GitOps -.->|Poll / Sync| Argo["Argo CD Controller<br/>(In-Cluster)"]
    Argo -->|Reconcile| K8s["Kubernetes Cluster<br/>Deployments · HPA · Gateway"]
    Reg -->|Pull image| K8s
    K8s --> OTel["OpenTelemetry Collector"]
    OTel --> Prom["Prometheus / Mimir"]
    OTel --> Loki["Loki Logs"]
    OTel --> Tempo["Tempo Traces"]
    Prom --> Graf["Grafana + SLO Burn Alerts"]
    TF["Terraform / OpenTofu<br/>(Remote State + Lock)"] -.->|Provisions| K8s
```

---

## 5. Top 24 Interview Questions & Deep Answers

### Basic
1. **What is the difference between `SIGTERM` and `SIGKILL`?**
   `SIGTERM (15)` is a polite termination signal the app can catch to drain in-flight requests, commit/close DB connections, and exit cleanly. `SIGKILL (9)` is handled directly by the kernel — it terminates the process immediately without cleanup. Kubernetes sends `SIGTERM` first, waits `terminationGracePeriodSeconds` (default 30s), then sends `SIGKILL`.
2. **How do you check why a Linux server is out of disk space when `du -sh /*` shows only 40% used?**
   Two common causes: (1) **Deleted-but-open files** — a process still holds a file descriptor to a deleted log file (`lsof +L1 | grep deleted`, fix by truncating/restarting that service), or (2) **Inode exhaustion** — millions of tiny files consumed all inodes (`df -i`).
3. **What is the difference between a Docker image and a container?**
   An image is an immutable, layered filesystem + metadata manifest stored in a registry. A container is a running Linux process instantiated from that image with its own namespaces, cgroups, and writable OverlayFS `upperdir`.
4. **Why should you avoid `:latest` image tags in production?**
   `:latest` is mutable and non-deterministic — you cannot tell what commit is running, rollbacks break, node pulls can run mixed versions during scaling, and Kubernetes caching (`imagePullPolicy: IfNotPresent`) silently runs stale builds. Always pin immutable SHA tags or `@sha256:` digests.
5. **What is the difference between a `Deployment` and a `StatefulSet`?**
   Deployments manage stateless, interchangeable Pods with random names and shared or no storage. StatefulSets give Pods deterministic sticky identities (`db-0`, `db-1`), ordered creation/deletion, headless DNS records, and dedicated PVCs per ordinal via `volumeClaimTemplates`.
6. **What is `ENTRYPOINT` vs `CMD` in a Dockerfile?**
   `ENTRYPOINT` sets the main executable that always runs; `CMD` provides default arguments that are overridden when args are passed to `docker run`. Using exec form `["app", "--flag"]` ensures the app runs as PID 1 and handles signals properly.

### Intermediate
7. **Explain `CrashLoopBackOff` and how you systematically debug it.**
   It is a *state* (not a root cause) meaning the container repeatedly starts and exits, with kubelet applying exponential backoff (10s → 20s → 40s… up to 5m). Debug order: `kubectl describe pod` (events, exit code: `137` = OOMKill, `143` = SIGTERM, `1` = app error) → `kubectl logs <pod> --previous` → check env/ConfigMap/Secret mounts, permissions, and probe timings.
8. **Why do Kubernetes Secrets NOT count as encrypted by default?**
   Secrets are only **base64-encoded** in `etcd` (encoding ≠ encryption). Anyone with `etcd` read access or `get secrets` RBAC can decode them trivially. In production, enable Envelope Encryption with KMS (`EncryptionConfiguration`), restrict RBAC, and inject secrets from AWS Secrets Manager / Vault / GCP Secret Manager using External Secrets Operator or CSI Driver.
9. **How does a Kubernetes `Service` route traffic to Pods?**
   When Pods matching the Service `selector` pass their `readinessProbe`, the `EndpointSlice` controller adds their `PodIP:port` to the Service's `EndpointSlice`. `kube-proxy` (or Cilium eBPF) watches `EndpointSlices` and programs `iptables`/`IPVS`/eBPF NAT rules on every Node so traffic sent to the virtual `ClusterIP` is load-balanced across ready Pods.
10. **What happens during a zero-downtime Pod rollout in Kubernetes?**
    On `SIGTERM`, the app receives the signal **in parallel** with `kube-proxy` updating iptables rules — so new requests can still arrive for a brief window! Fix: add a `preStop: exec: ["sh", "-c", "sleep 5"]` hook (lets endpoints propagate out of LB/iptables before the server stops accepting sockets), keep `terminationGracePeriodSeconds` > drain time, and handle `SIGTERM` gracefully.
11. **What is the difference between `readinessProbe` and `livenessProbe`?**
    A failing `readinessProbe` removes the Pod from Service endpoints (stops sending it traffic) without restarting it. A failing `livenessProbe` restarts the container. **Never put downstream DB checks inside a liveness probe**, or a brief DB blip will trigger a cluster-wide restart storm.
12. **How does Terraform prevent two engineers from corrupting state simultaneously?**
    Remote backends support **state locking** (e.g., S3 native lockfile / DynamoDB lock table, GCS lease). Terraform acquires a lock before `plan`/`apply`; concurrent runs fail fast until the lock is released.

### Advanced
13. **Why can setting Kubernetes CPU `limits` hurt p99 latency even when average CPU is 30%?**
    Linux **CFS (Completely Fair Scheduler) quota throttling**: if a container with `limits.cpu: 1000m` bursts across 4 threads for 25ms inside a 100ms CFS period, it exhausts its entire 100ms quota and gets **frozen for the remaining 75ms**. Result: huge tail-latency spikes at low average utilization. Set accurate `requests.cpu` for scheduling/HPA and either omit CPU limits or size them generously.
14. **How does Horizontal Pod Autoscaler (HPA) calculate desired replicas?**
    Formula: `desiredReplicas = ceil(currentReplicas * (currentMetricValue / desiredMetricValue))`. It includes a **stabilization window** (default 5m scale-down) to avoid thrashing. For event-driven queues (SQS, Kafka lag, Pub/Sub), use **KEDA** instead of CPU-only HPA.
15. **How do you migrate a Terraform resource into a module without destroying it?**
    Use a declarative **`moved {}` block** (`from = aws_db_instance.main`, `to = module.db.aws_db_instance.this`). Run `terraform plan` and verify it shows **`0 to add, 0 to change, 0 to destroy`**.
16. **Compare Push-based CD vs Pull-based GitOps (Argo CD).**
    Push CD exposes cluster credentials to CI runners and cannot detect manual out-of-band drift. Pull GitOps keeps credentials inside the cluster, continuously reconciles desired state from Git, auto-heals drift, and gives auditable PR-based rollbacks.
17. **What causes high cardinality in Prometheus, and how do you fix it?**
    Adding unbounded label values (e.g., `user_id`, `order_id`, full un-normalized URLs like `/users/12345`) creates a new time series for every unique combination, causing Prometheus OOM. Fix: normalize routes (`/users/:id`), move high-cardinality attributes to **logs/traces**, and enforce metric relabeling drop rules.
18. **What is the difference between SLO burn-rate alerts and static threshold alerts?**
    Static alerts (e.g., "CPU > 80%" or "5xx > 1%") cause alert fatigue and miss slow degradation. Multi-window burn-rate alerts fire only when errors are consuming the **user-facing error budget** fast enough to threaten the SLO (e.g., `14.4×` burn rate over both 5m and 1h windows = fast page; `1×` over 3d = ticket).

### Real-World Scenario / Debugging
19. **Scenario: A Pod is stuck in `Pending` for 10 minutes. How do you diagnose it?**
    Run `kubectl describe pod <name>` and inspect `Events` from `default-scheduler`. Common causes: (a) insufficient CPU/memory requests on nodes (check Cluster Autoscaler / Karpenter logs), (b) `taint`/`toleration` or `nodeSelector`/affinity mismatch, (c) unbound PVC (`WaitForFirstConsumer` or wrong StorageClass), (d) pod anti-affinity conflict.
20. **Scenario: Users report intermittent HTTP 502 Bad Gateway right after deployments.**
    Likely cause: race condition between Pod `SIGTERM` and LB/iptables endpoint removal, OR app `keepAliveTimeout` < ALB idle timeout (e.g., Node.js default 5s vs ALB 60s → ALB sends request on a socket the app just closed!). Fix: add `preStop: sleep 5`, handle `SIGTERM`, and set app `keepAliveTimeout` **higher** than LB idle timeout (e.g., 65s vs 60s).
21. **Scenario: Production Terraform apply wants to destroy and recreate your primary RDS instance!**
    **STOP immediately — do not apply.** Inspect the diff for `# forces replacement` attributes (e.g., `identifier`, `engine_version` jump, `availability_zone`, subnet group change, module path move). Use `moved {}` if refactored, `prevent_destroy = true` lifecycle guard on critical stateful resources, and perform immutable/blue-green DB upgrades out of band.
22. **Scenario: Disk fills up on a Kubernetes worker node, causing `DiskPressure` taint and Pod evictions.**
    Check `crictl images` (stale cached images), oversized container stdout logs (configure kubelet log rotation), or `emptyDir` without `sizeLimit`. Fix immediately by draining/cordoning or cleaning old images; prevent with `ephemeral-storage` requests/limits, log rotation, and containerd GC thresholds.
23. **Scenario: A microservice handles 10k RPS; p99 jumped from 40ms to 800ms after adding a new feature. No errors.**
    Use distributed traces (Tempo/Jaeger) to isolate the slow span → check for N+1 DB queries, missing index, synchronous retry storm, connection pool exhaustion, GC pauses, or Kubernetes CPU CFS throttling (`container_cpu_cfs_throttled_seconds_total`).
24. **Scenario: How would you design zero-downtime secret rotation?**
    Store versioned secrets in Vault/Secrets Manager → use **dual-active keys** (current + next) → app reloads via SIGHUP or CSI/External Secrets refresh interval → verify traffic uses new version → revoke old version. Never require manual simultaneous restarts across services.

---

## 6. Common Pitfalls & Anti-Patterns

| Pitfall (Bad) | Production Standard (Good) |
|---|---|
| `image: myapp:latest` with mutable tags | Immutable `myapp:sha-9f3a1c2` or `@sha256:...` digest |
| Storing long-lived AWS/GCP keys in GitHub Secrets | OIDC workload identity federation (short-lived STS tokens) |
| Checking downstream DB health inside `livenessProbe` | Put DB dependency checks in `readinessProbe`; keep `livenessProbe` lightweight |
| Setting `resources.limits.cpu` tightly on latency-sensitive apps | Accurate `requests.cpu`, omit/generously cap `limits.cpu` to prevent CFS throttling |
| One giant Terraform state file for VPC + RDS + K8s + all envs | Split state by **environment & blast radius** (`network`, `data`, `platform`, `app`) |
| Alerting on "CPU > 75%" and paging engineers at 3 AM | Symptom-based **SLO multi-window burn-rate** alerting |
| Running containers as `root` with writable rootfs | Non-root `USER`, `readOnlyRootFilesystem: true`, dropped Linux capabilities |
| Fixing prod manually with `kubectl edit` ("ClickOps") | All changes via PR → CI → GitOps reconciliation |

---

## 7. 2-Minute Quick Revision Cheat Sheet

- **Signals:** `SIGTERM (15)` = graceful drain; `SIGKILL (9)` = immediate kill; exit code `137` = OOMKill (`128 + 9`).
- **Containers:** Namespaces (**isolation**), cgroups (**limits**), OverlayFS (**CoW layers**). Shared host kernel.
- **K8s Probes:** `startup` (slow boot) · `readiness` (traffic gating, no restart) · `liveness` (deadlock, restarts).
- **K8s QoS:** `Guaranteed` (req == limit for all) · `Burstable` (req < limit) · `BestEffort` (none set, evicted first).
- **Zero-Downtime Shutdown:** `preStop: sleep 5` + graceful `SIGTERM` handler + app `keepAliveTimeout > LB idle timeout`.
- **Error Budgets:** `99.9%` = **43.2 min/mo** · `99.95%` = **21.6 min/mo** · `99.99%` = **4.3 min/mo**.
- **Observability:** Golden Signals = **Latency, Traffic, Errors, Saturation**; RED (services) vs USE (infra).
- **Terraform Golden Rules:** Remote locked state · split blast radius · pin modules · `moved {}` for refactors · `prevent_destroy = true` on DBs.
- **GitOps:** Pull-based reconciliation (Argo CD / Flux) · Git = single source of truth · auto drift heal.


---

# Deep Dive Part A: Internals & Under-the-Hood Mechanics

> Textbook-level Linux kernel internals, container runtime stack, Kubernetes control plane & networking architecture, Terraform graph/state internals, and observability cardinality/OTel pipelines.

## A1. Linux Kernel Internals for DevOps & SREs

### Virtual Memory, Page Cache & OOM Killer Scoring

- **Virtual Memory & Demand Paging:** Every Linux process sees a private virtual address space mapped to physical RAM pages via page tables (cached in the CPU **TLB**). `malloc()` allocates virtual address space; physical RAM is only faulted in on first write (minor page fault).
- **Page Cache:** Linux aggressively uses free RAM to cache disk reads/writes (`buff/cache` in `free -h`). That is **not** leaked memory—the kernel reclaims clean cache pages immediately under pressure. Look at the **`available`** column, never `free`.
- **OOM Killer (`oom_score` / `oom_score_adj`):** When RAM + swap are exhausted (or a container hits its cgroup `memory.max`), the kernel invokes the OOM killer. Score ranges from `0` (immune) to `1000` (+ `oom_score_adj` in `[-1000, 1000]`).
  - Kubernetes sets `oom_score_adj` automatically by QoS class:
    - Critical node daemons (`kubelet`, `containerd`): `-997` to `-999`
    - `Guaranteed` pods: `-997`
    - `BestEffort` pods: `+1000` (killed first!)
    - `Burstable` pods: `min(max(2, 1000 - (1000 * memRequest / nodeCapacity)), 999)`
- **Inodes Exhaustion:** Filesystems (`ext4`, `xfs`) separate file metadata (**inodes**) from data blocks. Millions of tiny cache/session files can fill **100% of inodes** while `df -h` still shows 80% free disk space! Diagnose with `df -i`.

### TCP Connection State Machine (`TIME_WAIT` vs `CLOSE_WAIT`)

```text
Active Close (client):  ESTABLISHED → FIN_WAIT_1 → FIN_WAIT_2 → TIME_WAIT (2*MSL = 60s) → CLOSED
Passive Close (server): ESTABLISHED → CLOSE_WAIT → LAST_ACK → CLOSED
```

| State | Meaning | Production Symptom | Fix |
|---|---|---|---|
| **`TIME_WAIT`** (thousands) | Normal cooldown (2×MSL, ~60s on Linux) preventing delayed packets from corrupting a reused port | Ephemeral port exhaustion (`Cannot assign requested address`) on proxies/load generators | Enable HTTP **keep-alive** / connection pooling, widen `ip_local_port_range`, set `tcp_tw_reuse=1` (never `tcp_tw_recycle`, removed in 4.12!) |
| **`CLOSE_WAIT`** (growing) | Remote peer sent `FIN`, kernel acked it, **local app has NOT called `close()`** | **Application fd/socket leak!** Service hits `ulimit -n` (`Too many open files`) | Fix missing `close()` / context manager in app code; restart only buys temporary relief |

### `epoll`, `systemd` & Production `sysctl` Tuning

- **`epoll` vs `select`/`poll`:** `select`/`poll` scan all `N` file descriptors linearly (`O(N)`) and copy fd sets kernel↔user on every call. `epoll` keeps an interest list in a kernel red-black tree and returns only ready fds from a linked list (`O(1)` per event)—enabling 100k+ concurrent connections in Nginx, Envoy, Node.js, and Python `asyncio`.
- **`systemd` Unit Hygiene:** Controls service lifecycle via cgroups, restart policies (`Restart=on-failure`, `RestartSec=5s`), `LimitNOFILE=65536`, watchdog pings, and structured journal logs (`journalctl -u myservice --since "10m ago"`).
- **High-Traffic Linux `sysctl` Baseline:**
  ```ini
  net.core.somaxconn = 65535                 # Max listen() backlog queue
  net.ipv4.tcp_max_syn_backlog = 65535       # Max half-open SYN_RECV connections
  net.ipv4.ip_local_port_range = 10240 65535 # More ephemeral ports for outbound proxy
  net.ipv4.tcp_tw_reuse = 1                  # Safe reuse of TIME_WAIT sockets (outbound)
  vm.max_map_count = 262144                  # Required by Elasticsearch / OpenSearch
  fs.file-max = 2097152                      # System-wide open file descriptor cap
  ```

---

## A2. Container Runtime Stack (`containerd`, `runc`, OCI, OverlayFS, cgroups v2)

Containers are **NOT** lightweight VMs—they are ordinary Linux processes isolated by kernel primitives:

```text
kubelet (CRI gRPC) → containerd (image pull, snapshots, lifecycle)
                        └── containerd-shim-runc-v2 (keeps stdio/exit code alive if containerd restarts!)
                              └── runc (OCI runtime: configures namespaces/cgroups/seccomp, execs app, EXITS)
```

| Primitive | Kernel Mechanism | Purpose |
|---|---|---|
| **Namespaces** | `pid`, `net`, `mnt`, `uts`, `ipc`, `user`, `cgroup` | What a process can **SEE** (own PID 1, eth0, hostname, rootfs) |
| **cgroups v2** | Unified hierarchy (`/sys/fs/cgroup`) | What a process can **USE** (CPU quota, memory max, PIDs max, I/O bandwidth) |
| **OverlayFS** | `lowerdir` (immutable image layers) + `upperdir` (writable layer) + `merged` | **Copy-on-Write (CoW)**: modifying a 1 KB line in a 500 MB file in `lowerdir` copies the whole 500 MB file up to `upperdir`! |
| **Seccomp / AppArmor** | BPF syscall filter / MAC path profiles | Blocks dangerous syscalls (`ptrace`, `mount`, `kexec_load`, `reboot`) |
| **Linux Capabilities** | Fine-grained root privileges | Drop `ALL`, add back only what's needed (e.g., `NET_BIND_SERVICE`) |

**Why `containerd-shim` Exists:** If `containerd` crashes or upgrades on a node, running containers must NOT die. `runc` exits immediately after `execve()`ing the container process, leaving the lightweight shim as the parent reaping exit codes and keeping stdin/stdout pipes open.

**OCI Image Spec:** An image is just a **manifest JSON** pointing to a **config JSON** (env, entrypoint, user, layer diffIDs) plus content-addressed **gzip/zstd tar layers** (`sha256:...`). Because layers are content-addressed, identical base layers are stored once per node.

---

## A3. Kubernetes Control Plane Deep Dive

```text
  kubectl / CI ──► kube-apiserver (AuthN → AuthZ/RBAC → Mutating → Validating Admission → Schema)
                        │
                        ├──► etcd (Raft consensus, MVCC key-value store, revision-based WATCH)
                        │
      ┌─────────────────┼──────────────────────┐
      ▼                 ▼                      ▼
kube-scheduler    kube-controller-mgr     kubelet (per node)
(Filter → Score)  (Reconcile loops)       (PLEG → CRI → CNI → CSI)
```

### `etcd` Raft Consensus & Watch Compaction
- `etcd` requires a quorum of `(N // 2) + 1` healthy members (`3` tolerates 1 failure; `5` tolerates 2; never run even numbers like `4`!).
- **Every object write increments a monotonic `revision` (MVCC).** Controllers do **NOT** poll—they open HTTP/2 **Watch** streams from the last seen revision.
- **Compaction & Defrag:** Without periodic compaction (`--auto-compaction-retention`), etcd keeps old revisions forever, hits the default 2 GB (max 8 GB) quota, raises `NOSPACE` alarm, and flips the **entire cluster read-only**! After compaction, run `etcdctl defrag` to reclaim BoltDB disk space.

### `kube-apiserver` Admission Pipeline
1. **Authentication (AuthN):** X.509 client certs, OIDC bearer tokens, ServiceAccount JWTs.
2. **Authorization (AuthZ):** RBAC (`Role`/`ClusterRole` + bindings), Node authorizer, Webhook.
3. **Mutating Admission Webhooks:** Can modify objects (e.g., Istio sidecar injection, Vault secret injection, default `LimitRange`). Run sequentially—can re-invoke.
4. **Object Schema Validation:** OpenAPI / CRD structural validation.
5. **Validating Admission Webhooks / ValidatingAdmissionPolicy (CEL):** Read-only gate (e.g., Kyverno/OPA Gatekeeper blocking `:latest`, root containers, missing labels). Built-in CEL policies avoid webhook network latency/outages!
6. **Persist to `etcd`.**

### `kube-scheduler` Filter → Score → Bind
- **Filtering (Predicates):** Drops ineligible nodes (`NodeResourcesFit`, `TaintToleration`, `NodeAffinity`, `VolumeBinding`).
- **Scoring (Priorities):** Ranks surviving nodes 0–100 (`ImageLocality`, `LeastAllocated`, `TopologySpreadConstraints`, `PodAffinity`).
- **Binding:** Writes `nodeName` to Pod via apiserver; **that** triggers the target node's `kubelet` to start pulling images.

### `kubelet`: PLEG, CRI, CNI, CSI
- **PLEG (Pod Lifecycle Event Generator):** Relists container states via CRI every 1s. If the container runtime stalls (slow disk/I/O), PLEG stops relisting within 3 minutes → node flips `NotReady` (`PLEG is not healthy`).
- **CRI:** Container Runtime Interface (`containerd`, `CRI-O`).
- **CNI:** Container Network Interface (Calico, Cilium, Flannel, AWS VPC CNI) — assigns Pod IP + routes/eBPF programs.
- **CSI:** Container Storage Interface (AWS EBS CSI, Rook/Ceph) — attach/mount block or file volumes.

---

## A4. Kubernetes Networking Deep Dive

### ClusterIP Dataplane: `iptables` vs `IPVS` vs `eBPF (Cilium)`

| Mode | Lookup Complexity | Rule Count at 5,000 Services | Key Advantage |
|---|---|---|---|
| **`iptables`** (legacy default) | **O(N)** linear chain scan | ~25,000–50,000 rules | Universal, zero extra deps; degrades badly past ~2k Services |
| **`IPVS`** | **O(1)** hash table | Hash bucket entries | Real load-balancing algorithms (`rr`, `lc`, `sh`, `sed`) |
| **`eBPF` (Cilium)** | **O(1)** kernel BPF map | Socket-level bypass | Replaces `kube-proxy` entirely, XDP DDoS drop, L7 HTTP/gRPC observability & identity-aware NetworkPolicy |

### The Classic CoreDNS `ndots:5` Latency Pitfall

Every Pod's default `/etc/resolv.conf` contains:
```text
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local ec2.internal
options ndots:5
```
When your app calls **`api.stripe.com`** (only **2 dots**, `< ndots:5`), musl/glibc treats it as a **relative** name and fires up to **10 DNS queries** (5 A + 5 AAAA):
1. `api.stripe.com.default.svc.cluster.local` → NXDOMAIN
2. `api.stripe.com.svc.cluster.local` → NXDOMAIN
3. `api.stripe.com.cluster.local` → NXDOMAIN
4. `api.stripe.com.ec2.internal` → NXDOMAIN
5. `api.stripe.com.` → **SUCCESS**

**Fix:** Set `dnsConfig.options: [{ name: ndots, value: "2" }]` on Pods making heavy external calls, use **trailing dots** (`api.stripe.com.`) for FQDN clients, or enable **NodeLocal DNSCache** to avoid conntrack UDP race timeouts.

---

## A5. Terraform Internals (DAG, State Schema, Lifecycle & State Surgery)

- **Dependency Graph (DAG):** Terraform parses HCL resources into a Directed Acyclic Graph using implicit references (`aws_subnet.main.id`) and explicit `depends_on`. Independent nodes execute concurrently (`-parallelism=10` default).
- **Refresh → Plan → Apply:**
  1. **Refresh:** Reads live cloud API attributes for every resource in `terraform.tfstate`.
  2. **Plan:** Computes diff between `desired (HCL)` vs `prior/refreshed state` → produces immutable binary plan file (`terraform plan -out=tfplan`).
  3. **Apply:** Executes graph CRUD operations against cloud APIs and atomically writes updated state serial (`serial + 1`) to remote backend (S3/GCS/TFC).
- **Safe State Surgery (Zero-Destruction Operations):**
  - `import {}` block (TF 1.5+): Declaratively adopts an existing manually-created cloud resource into state.
  - `moved {}` block (TF 1.1+): Refactors resource names or moves resources into modules without destroying them.
  - `removed {}` block (TF 1.7+, `lifecycle { destroy = false }`): Drops a resource from state **without** deleting it in the cloud.
  - `terraform state rm <addr>`: Imperative equivalent of `removed` (prefer declarative blocks in Git PRs).
  - `terraform force-unlock <LOCK_ID>`: Only after verifying NO CI pipeline is actively running `apply`!

---

## A6. Observability: Cardinality Explosion & OpenTelemetry Collector

**Cardinality Formula:**
`Total Active Time Series = Metric × ∏(unique values per label)`
Adding `user_id` (1M) × `status_code` (5) × `pod` (50) = **250,000,000 series** → Prometheus OOMs instantly (each active series consumes ~1.5–3 KB RAM).

**OpenTelemetry Collector Production Architecture:**
```text
Apps (OTLP gRPC :4317) ──► OTel Collector Agent (DaemonSet: batch, memory_limiter, k8sattributes)
                                  │
                                  ▼
                          OTel Collector Gateway (Deployment: tail_sampling, redact PII, route)
                                  ├──► Metrics → Prometheus / Mimir / VictoriaMetrics
                                  ├──► Traces  → Tempo / Jaeger (100% errors + slow >500ms, 5% baseline)
                                  └──► Logs    → Loki / Elasticsearch
```
- **Head-based sampling** decides at request start (misses rare errors). **Tail-based sampling** buffers traces for ~10–30s at the Gateway so you keep **100% of errors and high-latency traces** while dropping 95% of boring 200 OKs—cutting tracing bills by 80–90%!


---

# Deep Dive Part B: Complete Production Code & Config Blueprints

## B1. Hardened Multi-Stage Dockerfile (Non-Root, Minimal Attack Surface, Layer Cached)

```dockerfile
# syntax=docker/dockerfile:1.7

# ---- Stage 1: Builder ----
FROM python:3.12-slim-bookworm AS builder

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /build

# Install build-only C dependencies in builder stage (never shipped to prod!)
RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential libpq-dev curl \
    && rm -rf /var/lib/apt/lists/*

# Copy ONLY dependency files first so code edits never bust the install layer cache
COPY pyproject.toml uv.lock ./
RUN pip install --no-cache-dir uv \
    && uv export --frozen --no-dev -o requirements.txt \
    && pip wheel --wheel-dir /wheels -r requirements.txt

# ---- Stage 2: Minimal Runtime ----
FROM python:3.12-slim-bookworm AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/opt/venv/bin:$PATH"

# Only runtime shared libs; create unprivileged system user (UID >= 10001)
RUN apt-get update && apt-get install -y --no-install-recommends libpq5 tini \
    && rm -rf /var/lib/apt/lists/* \
    && groupadd --gid 10001 appgroup \
    && useradd --uid 10001 --gid appgroup --shell /usr/sbin/nologin --create-home appuser \
    && python -m venv /opt/venv

COPY --from=builder /wheels /wheels
RUN pip install --no-cache-dir --no-index --find-links=/wheels /wheels/* \
    && rm -rf /wheels

WORKDIR /app
COPY --chown=10001:10001 app/ ./app/

# Drop privileges permanently
USER 10001:10001
EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz')"

# tini as PID 1 forwards SIGTERM properly and reaps zombie child processes
ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "2"]
```

---

## B2. Production GitHub Actions CI/CD (OIDC, SBOM, Trivy Gate, Immutable Digest, Auto-Rollback)

```yaml
name: ci-cd-production

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  id-token: write   # Required for AWS/GCP OIDC short-lived federation (NO static keys!)
  contents: read
  security-events: write

env:
  AWS_REGION: us-east-1
  ECR_REPO: 123456789012.dkr.ecr.us-east-1.amazonaws.com/payments-api
  EKS_CLUSTER: prod-eks-01
  NAMESPACE: payments

jobs:
  test-and-lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
      - run: uv sync --frozen
      - run: uv run ruff check .
      - run: uv run pytest --cov=app --cov-fail-under=80

  build-scan-push:
    needs: test-and-lint
    runs-on: ubuntu-latest
    outputs:
      image_digest: ${{ steps.build.outputs.digest }}
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        if: github.event_name == 'push'
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-deploy
          aws-region: ${{ env.AWS_REGION }}

      - uses: docker/setup-buildx-action@v3
      - name: Build and push immutable SHA tag
        id: build
        uses: docker/build-push-action@v6
        with:
          context: .
          push: ${{ github.event_name == 'push' }}
          load: ${{ github.event_name == 'pull_request' }}
          tags: ${{ env.ECR_REPO }}:sha-${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          sbom: true        # Generate SPDX Software Bill of Materials
          provenance: true  # SLSA supply-chain attestation

      - name: Trivy vulnerability gate (fail on fixable CRITICAL/HIGH)
        uses: aquasecurity/trivy-action@0.28.0
        with:
          image-ref: ${{ env.ECR_REPO }}:sha-${{ github.sha }}
          severity: CRITICAL,HIGH
          ignore-unfixed: true
          exit-code: 1
          format: sarif
          output: trivy-results.sarif

      - uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: trivy-results.sarif

  deploy:
    needs: build-scan-push
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-deploy
          aws-region: ${{ env.AWS_REGION }}
      - run: aws eks update-kubeconfig --name "${{ env.EKS_CLUSTER }}" --region "${{ env.AWS_REGION }}"
      - name: Deploy by immutable digest with automatic rollback on timeout
        run: |
          IMAGE="${{ env.ECR_REPO }}@${{ needs.build-scan-push.outputs.image_digest }}"
          kubectl -n "${{ env.NAMESPACE }}" set image deployment/payments-api api="$IMAGE"
          if ! kubectl -n "${{ env.NAMESPACE }}" rollout status deployment/payments-api --timeout=180s; then
            echo "Rollout failed — triggering immediate rollback"
            kubectl -n "${{ env.NAMESPACE }}" rollout undo deployment/payments-api
            exit 1
          fi
```

---

## B3. Production Kubernetes Manifest Bundle (Deployment + HPA + PDB + NetworkPolicy)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payments-api
  namespace: payments
  labels:
    app: payments-api
spec:
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 25%
  selector:
    matchLabels:
      app: payments-api
  template:
    metadata:
      labels:
        app: payments-api
    spec:
      serviceAccountName: payments-api
      automountServiceAccountToken: false
      terminationGracePeriodSeconds: 45
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        fsGroup: 10001
        seccompProfile:
          type: RuntimeDefault
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: payments-api
      containers:
        - name: api
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/payments-api@sha256:REPLACE_WITH_DIGEST
          ports:
            - containerPort: 8000
              name: http
          envFrom:
            - configMapRef:
                name: payments-config
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"
              ephemeral-storage: "256Mi"
            limits:
              memory: "512Mi"   # Match request for predictable OOM behavior; omit tight CPU limit to avoid CFS throttling!
              ephemeral-storage: "1Gi"
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 5"]  # Wait for kube-proxy/ALB endpoint drain
          startupProbe:
            httpGet: { path: /healthz, port: http }
            failureThreshold: 30
            periodSeconds: 2
          readinessProbe:
            httpGet: { path: /readyz, port: http }  # Checks DB/Redis connectivity
            periodSeconds: 5
            failureThreshold: 2
          livenessProbe:
            httpGet: { path: /healthz, port: http } # Lightweight process check ONLY
            periodSeconds: 15
            failureThreshold: 3
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir:
            sizeLimit: 128Mi
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: payments-api-pdb
  namespace: payments
spec:
  minAvailable: "75%"
  selector:
    matchLabels:
      app: payments-api
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: payments-api-hpa
  namespace: payments
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: payments-api
  minReplicas: 3
  maxReplicas: 30
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Percent
          value: 25
          periodSeconds: 60
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 65
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: payments-api-zero-trust
  namespace: payments
spec:
  podSelector:
    matchLabels:
      app: payments-api
  policyTypes: ["Ingress", "Egress"]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
      ports:
        - protocol: TCP
          port: 8000
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
    - to:
        - ipBlock:
            cidr: 10.20.0.0/16  # Private DB subnet only
      ports:
        - protocol: TCP
          port: 5432
```

---

## B4. Terraform Remote Backend + Blast-Radius Split + `prevent_destroy`

```hcl
terraform {
  required_version = ">= 1.10.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.80"
    }
  }

  # Native S3 state locking (Terraform 1.10+) — no separate DynamoDB table required!
  backend "s3" {
    bucket       = "acme-prod-tfstate-us-east-1"
    key          = "platform/payments-db/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true
  }
}

resource "aws_db_instance" "payments" {
  identifier            = "payments-prod-pg16"
  engine                = "postgres"
  engine_version        = "16.4"
  instance_class        = "db.r7g.large"
  allocated_storage     = 200
  storage_encrypted     = true
  multi_az              = true
  backup_retention_period = 14
  deletion_protection   = true

  lifecycle {
    prevent_destroy = true
    ignore_changes  = [latest_restorable_time]
  }
}
```

---

## B5. Prometheus Multi-Window, Multi-Burn-Rate SLO Alerting Rules (99.9% SLO)

For a `99.9%` monthly SLO (error budget = `0.001` = 43.2 min/30 days):
- **Fast burn (`14.4×`)**: Consumes **2% of the entire monthly budget in 1 hour** → **PAGE immediately** (checks both `1h` and `5m` windows to avoid flapping).
- **Slow burn (`6×`)**: Consumes **5% of the monthly budget in 6 hours** → **PAGE** (`6h` and `30m`).
- **Low burn (`1×`)**: Steady leak → **Create Jira ticket** (`3d` and `6h`).

```yaml
groups:
  - name: slo-payments-api
    rules:
      - record: payments:error_ratio:rate5m
        expr: |
          sum(rate(http_requests_total{service="payments-api",status=~"5.."}[5m]))
          /
          sum(rate(http_requests_total{service="payments-api"}[5m]))

      - record: payments:error_ratio:rate1h
        expr: |
          sum(rate(http_requests_total{service="payments-api",status=~"5.."}[1h]))
          /
          sum(rate(http_requests_total{service="payments-api"}[1h]))

      - alert: PaymentsHighErrorBudgetBurnCritical
        expr: |
          (payments:error_ratio:rate1h > (14.4 * 0.001))
          and
          (payments:error_ratio:rate5m > (14.4 * 0.001))
        for: 2m
        labels:
          severity: page
          service: payments-api
        annotations:
          summary: "Payments API burning 99.9% error budget at >14.4x rate"
          runbook: "https://wiki.internal/runbooks/payments-5xx"
```


---

# Deep Dive Part C: Production War Stories & Troubleshooting Runbooks

## C1. Outage #1: `CrashLoopBackOff` / Silent `OOMKilled` (Exit Code 137)

- **Symptom:** Pods restart repeatedly every few minutes during peak traffic; application logs simply stop mid-request with zero Python/Node stack trace.
- **Diagnosis Commands:**
  ```bash
  kubectl get pods -n payments -o wide
  kubectl describe pod <pod> -n payments | grep -A 10 "Last State"
  # Confirm cgroup OOM kill on node kernel ring buffer
  dmesg -T | grep -iE "killed process|oom-kill" | tail -n 10
  # Check actual working set vs limit
  kubectl top pod <pod> -n payments --containers
  ```
- **Evidence:** `Last State: Terminated, Reason: OOMKilled, Exit Code: 137` (`128 + 9 SIGKILL`). Kernel kills the container immediately when cgroup `memory.current` crosses `memory.max`.
- **Root Cause:** JVM/Node/Python runtime ignored container cgroup limit (e.g., old JVM `-Xmx` defaulted to host RAM, or Node heap grew unbounded, or Pandas loaded a 1.5 GB CSV into a 512 MiB Pod).
- **Fix:** Set runtime heap flags explicitly (`NODE_OPTIONS="--max-old-space-size=384"`, JVM `-XX:MaxRAMPercentage=75.0`), stream large files instead of buffering in RAM, and right-size `resources.requests.memory == resources.limits.memory`.
- **Prevention:** Alert on `kube_pod_container_status_terminated_reason{reason="OOMKilled"}` and `container_memory_working_set_bytes / kube_pod_container_resource_limits{resource="memory"} > 0.85`.

## C2. Outage #2: Intermittent 502 Bad Gateway During Deployments & Traffic Bursts

- **Symptom:** 0.5%–2% of requests return `502 Bad Gateway` from AWS ALB / Nginx Ingress during rolling deploys and steady traffic.
- **Diagnosis Commands:**
  ```bash
  # Check ALB target connection errors vs 5xx
  aws cloudwatch get-metric-statistics --namespace AWS/ApplicationELB \
    --metric-name HTTPCode_ELB_502_Count --period 60 --statistics Sum ...
  # Inspect conntrack drops & TCP resets inside node/ingress pod
  ss -s
  nstat -az | grep -E "TcpExtListenOverflows|TcpExtListenDrops"
  ```
- **Evidence:** Spikes align identically with Pod termination events; during steady state, Node.js/Gunicorn closes idle keep-alive sockets after 5s while ALB keeps them pooled for 60s.
- **Root Cause:** Dual race condition: (1) App received `SIGTERM` and closed listening socket before `kube-proxy`/ALB removed its IP from endpoints. (2) App `keepAliveTimeout` (5s) < LB idle timeout (60s).
- **Fix:** Add `lifecycle.preStop.exec: ["sh", "-c", "sleep 5"]`, drain in-flight HTTP requests gracefully on `SIGTERM`, and configure app `keepAliveTimeout = 65s` (always **strictly greater** than LB idle timeout!).
- **Prevention:** Run load-test rolling deploys (k6/vegeta) verifying `0` non-2xx responses across a full rollout.

## C3. Outage #3: CoreDNS `ndots:5` Exhaustion & Conntrack UDP Races

- **Symptom:** External API calls intermittently stall for **exactly 5.0 seconds** before succeeding; `CoreDNS` CPU hits 100% despite modest RPS.
- **Diagnosis Commands:**
  ```bash
  # Exec into debug ephemeral container (works even on distroless/minimal images!)
  kubectl debug -it <pod> -n payments --image=nicolaka/netshoot --target=api
  # Inside netshoot: inspect DNS queries live
  tcpdump -i any port 53 -n
  # Check Linux conntrack insert failures on node
  conntrack -S
  ```
- **Evidence:** `tcpdump` shows 10 DNS queries per single external HTTPS request (`api.stripe.com.default.svc.cluster.local`, etc.). `conntrack -S` shows non-zero `insert_failed`!
- **Root Cause:** Default Kubernetes `ndots:5` multiplies DNS query volume 5–10×; parallel `A` + `AAAA` UDP packets race inside Linux netfilter `conntrack`, dropping one packet until glibc hits its **5-second DNS retry timeout**.
- **Fix:** Deploy **NodeLocal DNSCache** (switches upstream lookup to TCP + local node cache) and set `dnsConfig.options: [{ name: ndots, value: "2" }]` on high-egress Deployments.
- **Prevention:** Alert on `coredns_dns_request_duration_seconds_bucket` p99 > 50ms and `node_nf_conntrack_entries / node_nf_conntrack_entries_limit > 0.75`.

## C4. Outage #4: `etcd` `NOSPACE` Alarm Freezing the Entire Kubernetes Cluster

- **Symptom:** `kubectl apply`, `scale`, and Pod scheduling all fail with `etcdserver: mvcc: database space exceeded`. Existing running Pods stay up, **no changes succeed**.
- **Diagnosis Commands:**
  ```bash
  etcdctl endpoint status --write-out=table
  etcdctl alarm list
  ```
- **Evidence:** `DB SIZE` = `2.1 GB` (default quota `2 GB`), `alarm:NOSPACE` active across all 3 etcd members.
- **Root Cause:** A misbehaving controller/operator wrote thousands of Events/Lease/CRD updates per second without auto-compaction + periodic defragmentation.
- **Fix:**
  ```bash
  rev=$(etcdctl endpoint status --write-out="json" | jq -r '.[0].Status.header.revision')
  etcdctl compact "$rev"
  etcdctl defrag --cluster
  etcdctl alarm disarm
  ```
  Then fix/throttle the noisy controller creating excessive objects.
- **Prevention:** Enable `--auto-compaction-retention=1h`, raise quota to `8 GiB` for large clusters, monitor `etcd_mvcc_db_total_size_in_bytes` vs `etcd_server_quota_backend_bytes` (alert at 70%).

## C5. Outage #5: Terraform State Drift & Accidental Blast-Radius Lockout

- **Symptom:** CI fails with `Error acquiring the state lock`; after force-unlocking, `terraform plan` wants to destroy production subnets modified manually during an emergency incident.
- **Diagnosis Commands:**
  ```bash
  terraform state list
  terraform show -no-color tfplan | grep -E "forces replacement|destroy"
  ```
- **Evidence:** Emergency engineer added a NAT route via AWS Console ("ClickOps") and edited a security group rule manually; a previous cancelled CI job left a stale lock entry.
- **Root Cause:** Monolithic state file combining VPC + EKS + RDS + app SG rules, plus manual console mutations bypassing Git.
- **Fix:** Confirm no active CI runner holds the lock → `terraform force-unlock <ID>` → reconcile manual changes into HCL (or `import {}` / `terraform refresh`) until `plan` matches reality with `0 destroy`.
- **Prevention:** Split state by blast radius (`network/`, `data/`, `eks/`, `apps/`), restrict AWS Console IAM to **read-only** in prod (break-glass role with alert), enforce `prevent_destroy = true` on stateful resources.

---

# Deep Dive Part D: 26 Senior/Staff DevOps Interview Questions & Deep Answers

### Linux & Containers
1. **What does Linux Load Average `12.0` on a 4-core box mean if CPU usage is only 20%?**
   Linux load average counts processes in **`R` (runnable)** AND **`D` (uninterruptible I/O sleep)** states! Low CPU + high load average almost always means **disk I/O saturation, NFS hang, or swap thrashing**. Confirm with `iostat -xz 1` and `vmstat 1`.
2. **A file is deleted (`rm huge.log`) but `df -h` still shows disk 100% full. Why?**
   A running process still holds an **open file descriptor** to that inode—Linux frees disk blocks only when *both* link count AND open fd count drop to `0`. Find it with `lsof +L1` and gracefully reload/restart the process (or truncate with `: > huge.log` next time instead of `rm`).
3. **Why shouldn't your app run directly as PID 1 inside a Docker container?**
   Linux treats PID 1 specially: it **ignores default signal handlers** (`SIGTERM`, `SIGINT`) unless explicitly registered, AND it must **reap zombie child processes** (`waitpid`). Without `tini` or `dumb-init`, `docker stop` hangs for 10s then sends `SIGKILL`, and orphaned children accumulate as `<defunct>` zombies.
4. **What is the difference between `COPY` and `ADD` in a Dockerfile?**
   `COPY` strictly copies local files/directories (predictable, auditable). `ADD` also auto-extracts tarballs and fetches remote URLs (security/cache-invalidation footgun). Always prefer `COPY`.
5. **How does OverlayFS affect write-heavy databases running inside containers?**
   Container rootfs uses OverlayFS Copy-on-Write (`lowerdir`→`upperdir`), which hurts random write performance and bloats node ephemeral storage. Always mount a dedicated **Volume / PVC** (bypassing OverlayFS) for databases, Kafka, or caches.
6. **What is a `distroless` container image and its debugging trade-off?**
   Contains only the app binary and runtime libs—no `sh`, `bash`, `curl`, `apt`, or package manager (tiny attack surface & fewer CVEs). Debug in Kubernetes via **ephemeral containers**: `kubectl debug -it <pod> --image=busybox --target=<container>`.

### Kubernetes Deep Internals
7. **Explain what happens step-by-step when you run `kubectl apply -f deploy.yaml`.**
   `kubectl` validates schema & sends HTTPS PATCH to `kube-apiserver` → AuthN → AuthZ (RBAC) → Mutating/Validating admission → persists `Deployment` to `etcd` → **Deployment Controller** sees Watch event, creates `ReplicaSet` → **ReplicaSet Controller** creates `Pod` objects (`nodeName: ""`) → **`kube-scheduler`** Filters/Scores nodes and binds `nodeName` → target node's **`kubelet`** sees Watch event → calls **CRI (`containerd`)** to pull image, **CNI** for Pod IP/veth, **CSI** for volumes → starts container → runs probes → updates Service **EndpointSlice**.
8. **What is the difference between `Endpoints` and `EndpointSlice`?**
   Legacy `Endpoints` packed *every* Pod IP for a Service into a single etcd object—at 5,000 Pods, every Pod churn broadcast megabytes to every node's `kube-proxy`. `EndpointSlice` shards endpoints into small chunks (~100 endpoints/slice), slashing control-plane bandwidth and etcd pressure.
9. **Compare `TopologySpreadConstraints` vs `podAntiAffinity`.**
   `podAntiAffinity` is strictly binary (prefer/forbid co-location) and struggles to distribute 10 Pods evenly across 3 AZs. `TopologySpreadConstraints` (`maxSkew: 1`) mathematically guarantees even distribution across AZs/nodes.
10. **What is the difference between `Recreate`, `RollingUpdate`, `Blue-Green`, and `Canary`?**
    - `Recreate`: Kills all old pods before starting new (downtime; used for `ReadWriteOnce` single-writer DBs).
    - `RollingUpdate`: Gradual replacement using `maxUnavailable`/`maxSurge` (needs backward-compatible DB schemas!).
    - `Blue-Green`: Two full stacks; instant LB cutover & instant rollback (2× compute cost briefly).
    - `Canary` (Argo Rollouts / Flagger): Shift 5% → 25% → 100% traffic gated by live Prometheus error/latency metrics.
11. **What happens if a Pod has `memory` limit set but NO `memory` request?**
    Kubernetes automatically sets `requests.memory = limits.memory`. If both are omitted, the Pod is `BestEffort` (first to be evicted under node memory pressure).
12. **Why does `kubelet` evict Pods with `Evicted` status even when cluster CPU/RAM looks fine?**
    Node-level **disk/ephemeral-storage pressure** (`DiskPressure`), **inode exhaustion** (`inodeFree < 5%`), or **PID exhaustion** (`pid.available`). Check `kubectl describe node <node>` conditions.
13. **Explain Kubernetes `PodDisruptionBudget` (PDB) and why `minAvailable: 100%` is dangerous.**
    PDB protects availability during **voluntary** disruptions (`kubectl drain`, node upgrades, Karpenter consolidation). Setting `minAvailable: 100%` (or `maxUnavailable: 0`) **blocks node drains indefinitely**, stalling security patching and cluster upgrades!
14. **How do you debug a Service returning `Connection refused` inside the cluster?**
    Check `kubectl get endpointslices -l kubernetes.io/service-name=<svc>` (empty = selector label mismatch or failing `readinessProbe`!) → verify `targetPort` matches container listening port → check `NetworkPolicy` ingress/egress rules → confirm app binds `0.0.0.0`, NOT `127.0.0.1`!

### CI/CD, GitOps & Supply Chain Security
15. **What is SLSA / SBOM / Cosign image signing?**
    - **SBOM** (Software Bill of Materials, SPDX/CycloneDX): Full inventory of OS + language packages inside an image for rapid CVE impact checks (e.g., Log4j).
    - **Cosign / Sigstore**: Cryptographically signs container image digests (keyless via OIDC) so Kubernetes admission webhooks (Kyverno) reject unsigned or tampered images.
16. **How do you handle database migrations safely in zero-downtime CI/CD?**
    Use the **Expand-and-Contract pattern**: (1) **Expand**: add new nullable column/table (backward compatible with old code). (2) Deploy new code writing to both old & new + backfill historical rows. (3) Switch reads to new column. (4) **Contract**: drop old column in a *later* release. Never run destructive `DROP COLUMN` in the same deploy as code!
17. **What are **Environment Parity** and **Immutable Infrastructure**?**
    Build the exact container artifact **once** in CI and promote that same immutable `@sha256` digest across `dev → staging → prod` (only injecting config/secrets at runtime). Never rebuild per environment or SSH-patch running servers.
18. **Why should you pin GitHub Actions to full commit SHAs (`uses: actions/checkout@<40-char-sha>`) instead of `@v4`?**
    Mutable tags (`@v4`) can be force-pushed if an upstream maintainer account is compromised (supply-chain attack like `tj-actions/changed-files`). Commit SHAs are immutable.

### Terraform, Cloud & SRE
19. **How do you eliminate secrets from `terraform.tfstate`?**
    Prefer short-lived data sources / external secret managers (AWS Secrets Manager / Vault) referenced by ARN rather than embedding plaintext values in `tfstate`. Always encrypt remote state buckets with KMS + strict IAM + block public access. Marking a variable `sensitive = true` hides CLI output only—**it still writes plaintext to state!**
20. **What is the difference between `count` and `for_each` in Terraform?**
    `count` indexes resources by integer (`[0]`, `[1]`). Removing item `0` shifts every index and **destroys/recreates** all subsequent resources! `for_each` indexes by stable string key (`["payments"]`, `["auth"]`), so deleting one item affects **only** that item.
21. **Compare `SLI`, `SLO`, and `SLA`.**
    - **SLI (Indicator):** Quantitative measurement (`good_requests / total_requests`).
    - **SLO (Objective):** Internal reliability target (`99.9%` over 30 days → error budget `0.1%`).
    - **SLA (Agreement):** External legal/financial contract with customers (usually looser, e.g., `99.5%`, with credit penalties).
22. **What is the difference between MTTR, MTBF, and MTTD?**
    - **MTTD:** Mean Time To Detect (alerting speed).
    - **MTTR:** Mean Time To Recover (mitigation/rollback speed).
    - **MTBF:** Mean Time Between Failures (reliability interval).
23. **Compare Histogram vs Summary metrics in Prometheus.**
    `Summary` computes quantiles client-side (cannot be aggregated across multiple Pods!). `Histogram` counts requests in cumulative buckets (`le="..."`), enabling accurate fleet-wide aggregation via `histogram_quantile(0.99, sum(rate(bucket[5m])) by (le))`.
24. **Why does `rate(counter[5m])` break if scrape interval is 2m and window is too short?**
    `rate()` needs at least **2 samples** inside the window to compute a slope. Always set rate windows to at least **4× your scrape interval** (e.g., `1m` scrape → `[4m]` or `[5m]` window).
25. **What is Chaos Engineering and how do you run a safe game day?**
    Form a steady-state hypothesis ("killing 1 AZ keeps p99 < 150ms & error rate < 0.1%"), inject minimal blast-radius fault (e.g., Pod kill, latency injection via Chaos Mesh/Litmus/FIS), have an instant abort button, verify alerts/auto-healing fired, and log action items.
26. **Design a multi-region Active-Active vs Active-Passive failover strategy.**
    - **Active-Passive (Warm Standby):** Lower cost, simpler DB replication (Aurora Global DB), RTO 1–10 min via Route 53 health-check failover.
    - **Active-Active:** Near-zero RTO, lowest global latency, requires distributed/conflict-free data architecture (Spanner, CockroachDB, DynamoDB Global Tables), careful idempotency, and 2×+ infra cost & operational complexity.


---

# Deep Dive Part E: Rapid-Fire Troubleshooting Matrix & Security Hardening

## E1. SRE On-Call Command Matrix (Linux, Network, TLS, Docker, Kubernetes, Terraform)

| Problem | Command | What to Look For |
|---|---|---|
| Top CPU / memory / I/O pressure | `vmstat 1 5` / `iostat -xz 1` | `r` > cores (CPU queue), `wa` > 20% (disk wait), `si/so` > 0 (swapping!) |
| Find deleted open files holding disk | `lsof +L1 \| sort -k7 -n \| tail -10` | Unlinked log files still open by a daemon PID |
| Inode exhaustion vs block usage | `df -h && df -i` | `IUse% == 100%` even when `Use%` looks low |
| TCP state breakdown | `ss -tan \| awk 'NR>1{print $1}' \| sort \| uniq -c \| sort -rn` | Spike in `CLOSE_WAIT` (fd leak) or `TIME_WAIT` (port exhaustion) |
| Check TLS cert expiry & chain | `openssl s_client -connect api.example.com:443 -servername api.example.com </dev/null 2>/dev/null \| openssl x509 -noout -dates -issuer` | Expired intermediate/leaf cert or wrong SAN |
| Trace DNS resolution step-by-step | `dig +trace api.example.com` | Missing glue/NS record or split-horizon mismatch |
| Check HTTP timing breakdown | `curl -s -o /dev/null -w "dns=%{time_namelookup} conn=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total}\n" https://api.example.com/healthz` | Isolates DNS vs TCP vs TLS vs server processing latency |
| Why is a Pod stuck `Pending`? | `kubectl describe pod <pod> -n <ns> \| sed -n '/Events:/,$p'` | Scheduler event: insufficient CPU, taint, PVC, affinity |
| Check Pod termination/OOM history | `kubectl get pod <pod> -n <ns> -o jsonpath='{.status.containerStatuses[*].lastState}'` | `OOMKilled` (`exitCode: 137`), `Error`, `StartError` |
| Verify Service actually has backends | `kubectl get endpointslices -n <ns> -l kubernetes.io/service-name=<svc>` | Empty addresses = label selector mismatch or failed `readinessProbe` |
| Debug distroless Pod networking | `kubectl debug -it <pod> -n <ns> --image=nicolaka/netshoot --target=<c>` | Ephemeral container shares network/PID namespace without modifying image |
| Find highest-restarting Pods | `kubectl get pods -A --sort-by='.status.containerStatuses[0].restartCount' \| tail -15` | Pinpoints flapping workloads across all namespaces |
| Inspect container CFS CPU throttling | `cat /sys/fs/cgroup/cpu.stat` | `nr_throttled` and `throttled_usec` climbing rapidly |
| Verify image size & layer bloat | `docker history --no-trunc <image>` | Accidental cache/build tools copied into runtime stage |
| Terraform plan replacement audit | `terraform show -no-color tfplan \| grep -E "forces replacement\|must be replaced\|will be destroyed"` | Catch destructive changes before `apply` |
| Inspect etcd health & DB size | `etcdctl endpoint health --cluster && etcdctl endpoint status --write-out=table` | Quorum status, leader ID, `DB SIZE` vs quota |

---

## E2. Production Container & Kubernetes Security Hardening Checklist

| Layer | Requirement | Enforcement Tool |
|---|---|---|
| **Image Build** | Multi-stage, pinned base digest (`@sha256:...`), minimal/distroless, no secrets in `ENV`/`ARG` | Hadolint + BuildKit `--secret` + Gitleaks |
| **Supply Chain** | SBOM generated + keyless image signature (Cosign) + fail CI on fixable CRITICAL/HIGH CVEs | Trivy / Grype + Syft + Cosign |
| **Admission** | Enforce K8s Pod Security Standards **`restricted`** profile (non-root, drop `ALL`, seccomp `RuntimeDefault`, `allowPrivilegeEscalation: false`) | ValidatingAdmissionPolicy (CEL) / Kyverno |
| **Runtime** | `readOnlyRootFilesystem: true`, `automountServiceAccountToken: false`, Falco syscall anomaly detection | Falco / Tetragon (eBPF) |
| **Network** | Default-deny `NetworkPolicy` (ingress + egress) per namespace; mTLS between services | Cilium / Calico / Istio / Linkerd |
| **Identity** | Workload identity (EKS IRSA / Pod Identity, GKE Workload Identity) — zero static IAM keys in Pods | AWS IAM / GCP IAM |
| **Secrets** | External Secrets Operator / Vault CSI driver with automated rotation & KMS envelope encryption at rest | KMS + ESO + etcd encryption config |

---

## E3. Standard Multi-AZ Production VPC & CIDR Design Blueprint (`/16`)

```text
VPC: 10.20.0.0/16 (65,536 IPs — never overlap with corp VPN or peered VPCs!)
├── Public Subnets (NAT Gateway, ALB/NLB ONLY — NO app pods or DBs!)
│   ├── us-east-1a: 10.20.0.0/24  (251 usable IPs)
│   ├── us-east-1b: 10.20.1.0/24
│   └── us-east-1c: 10.20.2.0/24
├── Private App / EKS Subnets (large /20 blocks for Pod IPs under VPC CNI!)
│   ├── us-east-1a: 10.20.16.0/20 (4,091 usable IPs)
│   ├── us-east-1b: 10.20.32.0/20
│   └── us-east-1c: 10.20.48.0/20
└── Isolated Data Subnets (RDS, ElastiCache, MSK — NO internet route, NO NAT!)
    ├── us-east-1a: 10.20.128.0/22 (1,019 usable IPs)
    ├── us-east-1b: 10.20.132.0/22
    └── us-east-1c: 10.20.136.0/22
```

**Cost & Resilience Note:** Deploy **1 NAT Gateway per AZ** so an AZ outage never drops egress for surviving AZs, AND attach **VPC Gateway Endpoints** for **S3 & DynamoDB** (free!) so large container pulls and backups never pay `$0.045/GB` NAT Gateway data-processing charges!

---
---

# G. Crack the Interview: 2025–2026 Deep Research Expansion

> **Verified 2025–2026 Platform / SRE Landscape:** Modern Kubernetes platforms converge on **Cilium (eBPF)** for networking/observability, **Karpenter** (and managed variants like EKS Auto Mode / AKS NAP) for sub-minute workload-aware autoscaling, **Kubecost / OpenCost** for FinOps allocation, **GitHub Actions OIDC** federation (zero long-lived cloud keys), **SHA-pinned immutable images + Trivy/SBOM/Cosign** supply-chain security, **ArgoCD + Argo Rollouts / Flagger** progressive delivery, and **multi-window multi-burn-rate** SRE error-budget alerting.

---

## G1. 2025–2026 Modern Shifts & Production Gotchas

| Domain | Legacy Approach | 2025–2026 Production Standard | Production Gotcha Interviewers Test |
|---|---|---|---|
| **K8s CNI & Data Plane** | `iptables` + `kube-proxy` + sidecar service mesh | **Cilium (eBPF)** replacing `kube-proxy`, native Hubble observability, L7/DNS policies (vs **Calico** with dual `iptables`/eBPF dataplane, strong multi-tenant policy tiers & BGP). | Both Cilium and Calico have eBPF modes now—never say "Calico is only `iptables`." Real Cilium gotcha: **kernel version requirements** (e.g., 5.10+/6.1+ for newer eBPF/netkit features) and **MTU mismatch** across VXLAN/Geneve overlays dropping large TLS packets silently. |
| **Node Autoscaling** | Cluster Autoscaler (CA) scaling static ASGs (3–5 min) | **Karpenter** calling EC2/cloud APIs directly (~45–60s), bin-packing right-sized Spot + On-Demand nodes, automated consolidation (`WhenEmptyOrUnderutilized`). | Forgetting **`PodDisruptionBudget`s (PDBs)** or `do-not-disrupt` annotations on stateful/single-replica pods—Karpenter consolidation happily drains them! Also forgetting **`consolidationAfter`** stabilization causes node churn thrashing. |
| **Kubernetes FinOps** | Monthly cloud bill spreadsheets | **OpenCost / Kubecost** allocating cost per namespace, team, label, and idle/slack waste in real time. | **Requests ≠ Actual Usage** (teams ask for 4 GiB, use 300 MiB → 92% waste). Kubecost attributes *requested* resources by default; you must pair it with **VPA (recommendation mode)** + idle-cost redistribution + S3/DynamoDB VPC Gateway Endpoints (eliminating `$0.045/GB` NAT fees). |
| **CI/CD Cloud Auth** | Long-lived `AWS_ACCESS_KEY_ID` / JSON service keys in GitHub Secrets | **GitHub Actions OIDC federation** (`id-token: write` → AWS STS `AssumeRoleWithWebIdentity` / GCP WIF / Azure Federated Creds) — zero static secrets. | Overly broad IAM trust policy `sub: repo:org/*:*`! Always lock `sub` to exact repo **and** branch/environment (`repo:org/app:environment:production`) AND pin `aud: sts.amazonaws.com`. |
| **Container Supply Chain** | Mutable `:latest` or `:v1.2` tags, unverified builds | **Immutable `@sha256:...` digests**, multi-stage/distroless non-root images, **Trivy** CVEs + **Syft/Trivy SBOM (SPDX/CycloneDX)** + **Cosign** keyless signing verified by Kyverno/Gatekeeper. | Base-image CVE drift: an image scanned green Monday fails Friday after a new OpenSSL CVE. You need **continuous registry re-scanning**, not just PR-time scans, plus VEX/severity gating (`CRITICAL`/`HIGH` with fix available) so builds don't drown in unfixable noise. |
| **DB Schema Migrations** | Locking `ALTER TABLE ... RENAME/DROP` inside app deploy | **Expand-and-contract (parallel change)** multi-release pattern with `lock_timeout` + `statement_timeout` + `CREATE INDEX CONCURRENTLY`. | Running a **destructive migration in the same release** as the app code change makes instant rollback impossible! Expand → backfill → dual-write → switch reads → stop old writes → contract *in a later release*. |
| **GitOps & Progressive Delivery** | `kubectl apply` from CI; big-bang rolling updates | **ArgoCD / Flux** (pull-based reconciliation + drift detection) + **Argo Rollouts / Flagger** (canary/blue-green with Prometheus/Datadog metric analysis & auto-rollback). | Enabling `selfHeal: true` + `prune: true` without **`ignoreDifferences`** on HPA-managed `spec.replicas` causes ArgoCD and HPA to fight forever! Also `prune: true` on a bad refactor deletes StatefulSets/PVCs unless guarded with `Prune=false` sync-option annotations. |
| **SRE Alerting & SLOs** | Threshold alerts on CPU > 80% (alert fatigue) | **Error-budget burn-rate alerts** (Google SRE multi-window multi-burn-rate: e.g., 14.4× fast burn over 5m/1h = page; 1× slow burn over 6h/3d = ticket). | Alerting on **a single short window** causes flapping pages at 3 AM for 2-minute blips; requiring *both* long window (sustained) **and** short window (still burning right now) eliminates 90% of false-positive wakeups. |

### Full `kubectl apply` Control-Plane Trace (Draw This on the Whiteboard)
```
kubectl apply -f deploy.yaml
  │
  ├─ 1. Client-side: reads kubeconfig, merges OpenAPI schema validation, sends PATCH/PUT (or SSA apply)
  │     over mTLS to kube-apiserver (JWT/client-cert AuthN).
  │
  ├─ 2. kube-apiserver Pipeline:
  │     a) AuthN (X.509 / OIDC / ServiceAccount token)
  │     b) AuthZ (RBAC — Role/ClusterRole + Binding)
  │     c) Mutating Admission Webhooks (inject sidecars, defaults, Istio/OPA mutations)
  │     d) Schema Validation (OpenAPI / CEL ValidatingAdmissionPolicy)
  │     e) Validating Admission Webhooks (Kyverno / Gatekeeper — policy gates, image digests)
  │
  ├─ 3. etcd Persistence (Raft Consensus):
  │     • Apiserver writes Deployment object to etcd leader.
  │     • Leader replicates WAL entry to quorum (⌊N/2⌋ + 1 members, e.g., 2 of 3 or 3 of 5).
  │     • Only AFTER quorum fsync + commit does apiserver return HTTP 200/201 to kubectl!
  │     • (Watch event pushed to all subscribed informers/controllers via LIST+WATCH cache.)
  │
  ├─ 4. Controller Loop (kube-controller-manager):
  │     • Deployment Controller sees desired spec → creates/updates ReplicaSet.
  │     • ReplicaSet Controller sees 0/3 Pods → creates 3 Pod objects (nodeName: "") in etcd.
  │
  ├─ 5. kube-scheduler (Filter → Score → Reserve → Bind):
  │     • Watches unscheduled Pods (nodeName == "").
  │     • FILTER (predicates): Fit resources, nodeSelector, taints/tolerations, affinity, PV zone.
  │     • SCORE (priorities): LeastAllocated/MostAllocated bin-packing, topology spread, image locality.
  │     • BIND: Writes Binding (sets spec.nodeName) back through apiserver → etcd.
  │
  └─ 6. kubelet Reconciliation (on chosen Worker Node):
        • Node's kubelet informer sees Pod assigned to its nodeName.
        • Calls container runtime via CRI (containerd) → pulls image by SHA digest, creates sandbox.
        • Calls CNI plugin (Cilium/Calico) → allocates IP, attaches veth/netkit + eBPF programs.
        • Calls CSI driver → mounts Volumes/Secrets/ConfigMaps.
        • Starts containers, executes startup/readiness/liveness probes, reports PodStatus → apiserver.
        • Cilium/kube-proxy updates Service EndpointSlice routing so traffic hits Pod ONLY after Ready!
```

---

## G2. 10 Verbatim "60-Second Answer vs 3-Minute Deep-Dive" Scripts

### Script 1: What Happens When You Run `kubectl apply -f deploy.yaml`?
- **60-Second Answer:**
  > "`kubectl` sends the manifest over TLS to **`kube-apiserver`**, which runs AuthN, RBAC AuthZ, mutating admission webhooks, schema validation, and validating admission webhooks (like Kyverno/Gatekeeper). Only after validation passes does the apiserver persist the Deployment to **`etcd`**, which commits via **Raft quorum** before returning `200 OK`. From there, Kubernetes is purely event-driven: the **Deployment controller** creates a ReplicaSet, the **ReplicaSet controller** creates Pod objects with no `nodeName`, **`kube-scheduler`** runs Filter and Score phases to bind each Pod to a node, and that node's **`kubelet`** reconciles via CRI (`containerd`), CNI (Cilium/Calico), and CSI to pull the image, attach networking/storage, start containers, and run probes before reporting Ready."
- **3-Minute Deep-Dive Add-On:**
  > "Two details distinguish Senior/Staff engineers here: **(1) Controllers never talk directly to each other or to `etcd`**—*every* component watches and mutates state exclusively through `kube-apiserver`'s LIST+WATCH informer caches (resourceVersion bookmarks), which decouples components and scales reads. **(2) Traffic routing is decoupled from container start**—the EndpointSlice controller only marks a Pod as serving once its `readinessProbe` passes, while Cilium programs eBPF sockmap/BPF maps directly (skipping linear O(n) `iptables` chain traversal). For Server-Side Apply (`--server-side`), field ownership is tracked in `managedFields` so conflicts between CI, HPA, and ArgoCD surface explicitly rather than silently clobbering each other."

### Script 2: Cilium (eBPF) vs Calico CNI
- **60-Second Answer:**
  > "Both Cilium and Calico now support **eBPF data planes**, so the old 'Cilium = eBPF, Calico = iptables' framing is outdated. The real difference is architecture and open-source scope: **Cilium** is eBPF-native from day one, cleanly replaces `kube-proxy`, includes **Hubble** for real-time eBPF flow/service observability, and gives **L7 (HTTP/gRPC/Kafka) and DNS-aware policies** in open source—making it the default for GKE Dataplane V2, AKS Cilium, and modern greenfield clusters. **Calico** excels when you need mature **BGP hybrid/bare-metal routing**, Windows nodes, or tiered multi-tenant governance policies."
- **3-Minute Deep-Dive Add-On:**
  > "At 10,000+ Services, legacy `iptables` evaluates rules linearly on every packet, burning CPU and spiking tail latency during churn. Cilium replaces `kube-proxy` with eBPF hash maps (O(1) lookup) and socket-level load balancing (`BPF sockops`), bypassing redundant netfilter/TCP stack traversals for pod-to-pod traffic. It can even replace sidecar-based service meshes (like Istio's Envoy-per-pod model) using per-node L7 proxies and WireGuard/IPsec transparent encryption + SPIFFE identity—cutting RAM overhead dramatically. Operational caveats I always verify: Linux kernel version parity across node pools, MTU sizing under Geneve/VXLAN encapsulation, and avoiding `conntrack` table exhaustion under bursty short-lived connections."

### Script 3: Karpenter vs Cluster Autoscaler (CA)
- **60-Second Answer:**
  > "**Cluster Autoscaler** scales pre-defined cloud node groups (like AWS ASGs), which limits it to fixed instance shapes and takes **3–5 minutes** to provision capacity. **Karpenter** is workload-aware: it inspects unschedulable pending pods directly, picks the optimal right-sized instance from the entire cloud catalog (mixing Spot + On-Demand), calls the EC2/cloud API directly in **45–60 seconds**, and continuously consolidates underutilized nodes to cut cloud spend."
- **3-Minute Deep-Dive Add-On:**
  > "To run Karpenter safely in production, I configure four guardrails: **(1) Separate `NodePool`s**—system/critical add-ons (`coredns`, `argocd`, `observability`) on On-Demand with `do-not-disrupt`, stateless APIs on Spot-preferred multi-family pools (diversified across ≥10 instance types so a single Spot pool reclamation doesn't wipe a zone). **(2) Consolidation budgets (`disruption.budgets`)**—limit voluntary disruption to e.g. `10%` at a time and respect PodDisruptionBudgets (`minAvailable`). **(3) `expireAfter` (e.g., `720h`)** for automatic AMI/security patching rotation without manual node-group upgrades. **(4) AWS SQS interruption queue** so Karpenter drains Spot instances gracefully on the 2-minute warning rather than waiting for hard termination."

### Script 4: Kubecost / OpenCost & Kubernetes FinOps
- **60-Second Answer:**
  > "I implement FinOps in three loops: **visibility, right-sizing, and rate optimization**. **OpenCost / Kubecost** maps cloud node/disk/LB bills back to Kubernetes namespaces, services, and `team`/`env` labels—splitting active cost from idle slack. Then I fix the #1 waste source (**over-requested CPU/RAM**) using VPA in recommendation mode + Karpenter consolidation. Finally, I layer **rate optimization**: Spot for fault-tolerant workloads, Savings Plans/CUDs for steady baseline, Graviton/ARM64 nodes (~20% better price/perf), and **VPC Gateway Endpoints** for S3/DynamoDB to kill NAT Gateway data-processing charges."
- **3-Minute Deep-Dive Add-On:**
  > "Two FinOps traps interviewers love: **(1) Cost-per-request vs total bill**—if total AWS spend jumps 20% while revenue/traffic jumps 80%, unit cost actually *improved*; tie Kubecost metrics to unit economics (`$/1M requests` or `$/tenant`). **(2) Hidden non-compute costs**—cross-AZ data transfer (`$0.01/GB` each way adds up fast in Kafka/microservices; enable **Topology Aware Routing**!), orphaned EBS volumes from deleted StatefulSets, bloated CloudWatch/Datadog custom high-cardinality metrics (e.g., putting `user_id` in Prometheus labels!). Putting a FinOps budget policy into PR reviews (alerting when a deployment increases monthly projected cost >20%) catches waste before merge."

### Script 5: GitHub Actions OIDC Federation (Zero Static Credentials)
- **60-Second Answer:**
  > "Static `AWS_ACCESS_KEY_ID` / service-account JSON keys in CI secrets are a massive blast radius if leaked or forgotten during offboarding. With **GitHub Actions OIDC**, the runner requests a short-lived signed JWT from GitHub (`permissions: id-token: write`) and exchanges it via AWS STS `AssumeRoleWithWebIdentity` (or GCP Workload Identity Federation) for **temporary 15–60 minute credentials**. Zero static secrets exist anywhere to rotate or leak."
- **3-Minute Deep-Dive Add-On:**
  > "The security of OIDC lives *entirely* in the **IAM trust policy conditions**: never write `sub: repo:my-org/*:*` (any PR or feature branch could assume prod admin!). Instead, scope strictly to `repo:my-org/payments:environment:production`, combine with **GitHub Environment required reviewers** for prod deploys, and require **least-privilege scoped roles** (one read-only plan role for PRs, one restricted apply/deploy role for `main`/prod). I also pin every third-party GitHub Action to its **full 40-char commit SHA** (not mutable `@v4` tags) to block supply-chain attacks like compromised action releases."

### Script 6: Immutable SHA-Tagged Images, Trivy & SBOM Supply Chain
- **60-Second Answer:**
  > "Mutable tags like `:latest` or `:prod` break reproducibility and rollbacks—you never know what bits actually ran at 2 AM. My pipeline builds minimal **multi-stage/distroless non-root images**, pushes them **tagged and deployed by immutable `@sha256:...` digest**, runs **Trivy** to scan OS + language packages (failing on fixable `HIGH`/`CRITICAL` CVEs), generates a **CycloneDX/SPDX SBOM**, and signs the image with **Cosign** (keyless OIDC via Sigstore). Admission control (Kyverno/Gatekeeper) blocks unsigned or `:latest` pods from entering production."
- **3-Minute Deep-Dive Add-On:**
  > "Notice the **three separate layers** of defense: **(1) Build-time** (multi-stage strips `gcc`/`curl`/shells so attackers have no LOLBins, runs as UID `65532` non-root with `readOnlyRootFilesystem: true`). **(2) Artifact-time** (SBOM lets you answer 'are we affected by Log4Shell/XZ?' in 30 seconds across 200 microservices without rebuilding; Cosign proves the image came from *your* exact GitHub workflow, not a compromised registry). **(3) Runtime + continuous** (scheduled nightly Trivy scans catch *newly disclosed* CVEs in already-deployed images; Falco/Tetragon eBPF monitors unexpected shell spawns or outbound C2 traffic)."

### Script 7: Zero-Downtime Database Migrations (Expand-and-Contract)
- **60-Second Answer:**
  > "Because rolling Kubernetes deploys run **old and new app versions simultaneously**, any breaking schema change (rename/drop column, change type, add `NOT NULL` without default) causes instant 500s during rollout or blocks rollback. I use **expand-and-contract**: **(1) Expand**—add new nullable column / create index `CONCURRENTLY` with `lock_timeout`. **(2) Dual-write**—app writes both old & new. **(3) Backfill**—chunked, throttled batch job fills historical rows. **(4) Switch reads** to new column, verify metrics. **(5) Contract**—in a *separate future PR*, stop old writes and drop the old column."
- **3-Minute Deep-Dive Add-On:**
  > "The #1 Postgres outage cause during migrations isn't the migration itself—it's **lock queue pile-up**! Even a fast `ALTER TABLE` needing `ACCESS EXCLUSIVE` waits behind one 30-second analytics query, and *every subsequent SELECT/INSERT* queues behind the `ALTER TABLE`, saturating the connection pool in seconds. Always wrap DDL with **`SET lock_timeout = '2s'; SET statement_timeout = '30s';`** and retry with backoff in CI/CD! Also note Postgres 11+ makes `ADD COLUMN ... DEFAULT <const>` instant metadata-only (no table rewrite), whereas adding a `CHECK` constraint or `FOREIGN KEY` should use **`NOT VALID`** first followed by a separate `VALIDATE CONSTRAINT` (which only takes `SHARE UPDATE EXCLUSIVE`, non-blocking)."

### Script 8: ArgoCD + Flagger / Argo Rollouts Progressive Delivery & Drift
- **60-Second Answer:**
  > "In **pull-based GitOps**, **ArgoCD** runs *inside* the cluster, continuously diffing Git (source of truth) against live cluster state—flagging or auto-healing drift so nobody leaves hot-patched `kubectl edit` changes in prod. For **safe releases**, I pair it with **Argo Rollouts or Flagger** to shift traffic gradually (`5% → 20% → 50% → 100%`) while evaluating real Prometheus/Datadog **SLI gates** (p99 latency, 5xx rate). If any metric breaches threshold, it **automatically aborts and shifts 100% back** to the stable version in seconds."
- **3-Minute Deep-Dive Add-On:**
  > "Watch for three real-world GitOps bugs: **(1) HPA vs ArgoCD tug-of-war**: exclude `replicas` from Git or add `ignoreDifferences` on `/spec/replicas` so `selfHeal` doesn't reset autoscaled pods back to 3. **(2) Over-aggressive `prune: true`**: put `argocd.argoproj.io/sync-options: Prune=false` on stateful data resources (PVCs, RDS CRDs). **(3) Secret handling**: never commit plaintext Secrets to Git—use **External Secrets Operator (ESO)** pulling from AWS Secrets Manager/Vault, or SOPS/Sealed Secrets. And distinguish **canary** (progressive traffic shift to catch regressions on 5% of users) from **blue/green** (instant cutover for hard compatibility shifts at 2× temporary compute cost)."

### Script 9: SRE Error-Budget Burn Policies (Multi-Window Multi-Burn-Rate)
- **60-Second Answer:**
  > "An **SLO** (e.g., 99.9% availability over 30 days) creates an **error budget** of `0.1%` (~43.2 minutes of bad minutes/month). Instead of paging engineers on noisy CPU spikes, we alert on **burn rate**—how fast we're consuming that budget. Following Google SRE's **multi-window multi-burn-rate** pattern, we **page** only when *both* a short and long window burn fast (e.g., **14.4×** burn over 5m *and* 1h = 2% of monthly budget gone in 1 hour), and **create a ticket** for slow burns (e.g., **1×** over 6h *and* 3d)."
- **3-Minute Deep-Dive Add-On:**
  > "The **policy** matters as much as the math: if a service exhausts its 30-day error budget, **new feature launches freeze** and engineering pivots to reliability debt, retries, circuit breakers, or canary guardrails until the rolling window recovers—*never* as punishment, strictly as a data-driven trade-off agreed upon by Engineering and Product. Also enforce **symptom-based alerting** (5xx rate, checkout latency, queue lag) over cause-based paging (disk 75%, CPU 85%). A 100% CPU box serving p99 = 12 ms with 0 errors shouldn't wake anyone up!"

### Script 10: Production Incident Response & Blameless Postmortems
- **60-Second Answer:**
  > "During a SEV-1, **mitigate first, root-cause second**: (1) declare incident & assign clear **Incident Commander (IC)**, Comms Lead, and Ops/Scribe. (2) Roll back the latest deploy, flip a feature flag, or scale/failover to stop user bleeding. (3) Communicate factual status updates every 15 minutes. (4) Preserve logs/metrics/traces before restarting broken pods. Afterward, run a **blameless postmortem** focused on *systemic* fixes (guardrails, alerts, runbooks, automated rollback)—not human error—with owned, dated action items."
- **3-Minute Deep-Dive Add-On:**
  > "My golden troubleshooting framework under pressure is **RED** (Rate, Errors, Duration) for services and **USE** (Utilization, Saturation, Errors) for infrastructure nodes/queues/DBs, correlated strictly against the **change timeline** (deploys, config/flag flips, DB migrations, cert rotations, cloud provider status—80%+ of outages follow a change). In the postmortem, I explicitly track **TTD** (time to detect), **TTM** (time to mitigate), and **contributing factors** (e.g., 'why didn't canary catch this?', 'why did retries amplify 10×?'). 'Be more careful next time' is banned as an action item."

---

## G3. 6 Interviewer Follow-Up Trap Chains

### Trap Chain 1: `kubectl apply` & `etcd` Failure Modes
- **Initial Q:** "Does a pod still keep running if `etcd` or `kube-apiserver` goes completely down?"
- **Trap Follow-Up 1:** "If pods keep running, what *does* break right away?"
- **Trap Follow-Up 2:** "You have a 4-node `etcd` cluster and lose 2 nodes. Is it still available?"
- **Winning Answer:** "**Yes**, existing running pods keep serving traffic because `kubelet`, `containerd`, and Cilium/eBPF maps already live locally on worker nodes. What **breaks immediately** is the entire control plane: no scheduling, no HPA/Karpenter scaling, no Secret/ConfigMap updates, no new Endpoints for restarted pods, and no `kubectl` reads/writes. On a **4-node `etcd` cluster**, Raft quorum is `⌊4/2⌋ + 1 = 3`—losing 2 nodes leaves only 2, so **the cluster loses write quorum and halts!** (Always run **odd** counts: **3** tolerates 1 failure, **5** tolerates 2; **4** has *worse* fault tolerance than 3 at higher write latency!)"

### Trap Chain 2: Karpenter Consolidation Outage
- **Initial Q:** "We switched from Cluster Autoscaler to Karpenter and saved 42% on AWS in week 1. Great, right?"
- **Trap Follow-Up 1:** "On Tuesday afternoon, a single-replica legacy payment worker suddenly returned 502s for 3 minutes every hour. No deploy happened. Why?"
- **Trap Follow-Up 2:** "We added a `PodDisruptionBudget` with `minAvailable: 1`, and now Karpenter won't consolidate *anything* on that node. How do we fix both?"
- **Winning Answer:** "Karpenter's **aggressive consolidation (`WhenEmptyOrUnderutilized`)** saw low utilization and voluntarily evicted/cordoned the node holding that single-replica worker to repack it onto a cheaper box. Adding `minAvailable: 1` to a single-replica Deployment makes **0 disruptions allowed**, blocking consolidation and patching indefinitely (including security `expireAfter`!). The real fix is **run ≥2 replicas with `topologySpreadConstraints` + `minAvailable: 1`** (so 1 can always drain cleanly). For genuinely non-disruptible jobs (e.g., long-running batch), annotate `karpenter.sh/do-not-disrupt: \"true\"` on the *pod* and isolate them onto a dedicated NodePool."

### Trap Chain 3: Expand-and-Contract DB Migration Gone Wrong
- **Initial Q:** "We need to rename `users.full_name` to `users.display_name` on a 400M-row Postgres table with zero downtime. Walk me through it."
- **Trap Follow-Up 1:** "Why can't I just run `ALTER TABLE users RENAME COLUMN full_name TO display_name;` in a fast transaction? It takes 5 milliseconds!"
- **Trap Follow-Up 2:** "Okay, you did expand-and-contract and ran `UPDATE users SET display_name = full_name;`. Why did replication lag hit 45 minutes and crash the API?"
- **Winning Answer:** "Even though `RENAME COLUMN` is metadata-only, it **instantly breaks every running old pod** still querying `full_name` during rolling deploy (and breaks rollback!), plus requires an `ACCESS EXCLUSIVE` lock. And running a **single massive `UPDATE` across 400M rows** generates massive WAL, bloats the table with dead tuples (MVCC), saturates disk I/O + autovacuum, and causes catastrophic **replication lag**. Always backfill in **small throttled batches** (e.g., 5,000 rows by primary key cursor, sleeping/checking replica lag < 1s between batches) with `lock_timeout = '2s'`."

### Trap Chain 4: GitHub Actions OIDC & Supply-Chain Security
- **Initial Q:** "We migrated from static AWS keys to GitHub Actions OIDC. Are our CI deploys completely safe now?"
- **Trap Follow-Up 1:** "A developer opened a PR from a fork or feature branch and ran `terraform apply` against prod. How did OIDC allow it?"
- **Trap Follow-Up 2:** "Even with `sub` locked to `main`, a third-party action (`some-org/setup-tool@v2`) we didn't own stole the temporary STS creds and pushed a backdoor. How do you prevent that?"
- **Winning Answer:** "Two classic OIDC gaps: **(1)** The IAM trust policy had an overly broad `sub` claim like `repo:org/infra:*` instead of pinning `repo:org/infra:environment:production` (with GitHub Environment protection rules + required reviewers). **(2)** Tag `@v2` is **mutable**—the action maintainer's account got compromised and repointed `@v2`. Fix: pin **all** actions to immutable **40-character commit SHAs**, enable `step-security/harden-runner` (egress allowlist), use **minimal scoped IAM roles** (never `AdministratorAccess`), and sign/verify container outputs with **Cosign** + Kyverno admission control."

### Trap Chain 5: ArgoCD + HPA + StatefulSet Disaster
- **Initial Q:** "We enabled ArgoCD with `automated: { selfHeal: true, prune: true }` across all clusters. What can go wrong?"
- **Trap Follow-Up 1:** "During Black Friday, HPA scaled Checkout from 4 to 24 pods—and 30 seconds later it slammed back down to 4 pods, over and over!"
- **Trap Follow-Up 2:** "A developer accidentally renamed a ConfigMap/Service or removed a StatefulSet block in a Helm chart PR and merged. What happens in 3 minutes?"
- **Winning Answer:** "**(1)** ArgoCD's `selfHeal: true` saw live `replicas: 24` drifting from Git's `replicas: 4` and violently reverted it! Fix: **remove `replicas` from Git manifests** when HPA manages the Deployment, or configure `ignoreDifferences` on `/spec/replicas` + `RespectIgnoreDifferences=true`. **(2)** With `prune: true`, ArgoCD **immediately deletes** the removed resource (including StatefulSets/Services!) causing instant outage. Fix: require PR checks + `argocd app diff` previews on CI, annotate critical stateful resources with `Prune=false` / `Delete=false` finalizers, and roll out cluster changes via **ApplicationSets progressive sync waves** (canary cluster first, never all prod clusters simultaneously)."

### Trap Chain 6: High-Traffic Cilium/K8s Networking Debugging
- **Initial Q:** "Pods in Namespace A can't reach a Postgres RDS endpoint intermittently, only on payloads > 1.5 KB. Ping/health checks succeed."
- **Trap Follow-Up 1:** "`nslookup` works, TCP handshake completes, then the TLS ClientHello or query hangs and times out. Why?"
- **Trap Follow-Up 2:** "How do you prove it in 60 seconds with Cilium?"
- **Winning Answer:** "Classic **MTU / Path MTU Discovery blackhole**! Small health checks and TCP SYNs fit under ~1450 bytes, while large TLS handshakes/query payloads exceed the overlay (VXLAN/Geneve adds 50 bytes overhead) MTU—and if ICMP 'Fragmentation Needed' is blocked by a Security Group/NACL, packets are **silently dropped**. To prove it in 60 seconds: run **`hubble observe --pod <pod> --verdict DROPPED`** for instant eBPF drop reasons (no tcpdump sprawl), verify node vs Cilium MTU (`cilium-dbg status` + `ip link`), allow ICMP Type 3 Code 4, and align Cilium overlay MTU properly (e.g., `1450` over `1500` underlay, or `9001` jumbo frames consistently end-to-end)."

---

## G4. Leveling / Bar-Raiser Rubric (Mid vs Senior vs Staff)

| Dimension | Mid-Level (L4) | Senior (L5) | Staff / Bar-Raiser (L6+) |
|---|---|---|---|
| **Kubernetes Internals** | Explains Pod, Deployment, Service, HPA, probes, and `kubectl logs/describe`. | Traces `kubectl apply` end-to-end (AuthN/Z → admission → etcd Raft → scheduler Filter/Score → kubelet/CRI/CNI/CSI); debugs CrashLoop/OOM/Pending/MTU issues cleanly. | Designs **multi-cluster / multi-region** failure domains, control-plane upgrade strategies, Cilium eBPF vs Calico trade-offs, and safe Karpenter/PDB disruption contracts at scale. |
| **CI/CD & Supply Chain** | Writes basic GitHub Actions + Dockerfile + `helm upgrade`. | Implements **OIDC federation** (no static creds), SHA-pinned images & Actions, Trivy/SBOM/Cosign, Kyverno gates, and ArgoCD/Flagger progressive delivery. | Establishes org-wide **golden pipelines & Paved Roads**: policy-as-code guardrails, automated rollback SLIs, continuous CVE triage, and zero-friction developer velocity. |
| **Reliability, DBs & SRE** | Knows rolling deploys and basic Prometheus/Grafana alerts. | Designs **expand-and-contract** DB migrations with `lock_timeout`, **multi-window burn-rate** SLO alerts, RED/USE incident triage, and blameless postmortems. | Connects reliability to **business cost & error-budget governance**: negotiates SLOs with Product, eliminates entire classes of outages architecturally, and enforces freeze/reliability investment loops. |
| **FinOps & Cost** | Knows Spot instances exist and sets basic requests/limits. | Uses **OpenCost/Kubecost** + VPA recs + Karpenter consolidation + S3/DynamoDB Gateway Endpoints + ARM64 Graviton + cross-AZ awareness. | Drives **unit-economics visibility** (`$/1M req`, `$/customer`), automated PR cost gates, commitment coverage strategy, and capacity forecasting tied to growth. |

- **Strong Hire Signals:** Mitigates user impact *first* before hunting root cause, separates **control-plane vs data-plane** failures accurately, treats rollbacks/locks/PDBs/IAM trust scopes as first-class design constraints, gives concrete numbers/thresholds (45–60s Karpenter vs 3–5m CA, 14.4× burn rate, `lock_timeout = '2s'`, 3 vs 5 etcd nodes).
- **Instant Reject Signals:** Recommends running `ALTER TABLE ... RENAME/DROP` directly in prod deploy, stores static AWS keys in GitHub Secrets, thinks `:latest` tags are fine if `imagePullPolicy: Always`, claims a 4-node `etcd` cluster tolerates 2 failures, pages on-call for CPU > 80%, or proposes "tell developers to be more careful" in a postmortem.

---

## G5. Night-Before-Interview Rapid-Fire Flashcards (20 Crisp Q→A Pairs)

1. **Q:** In `kubectl apply`, when does `kube-apiserver` return HTTP `200 OK`?
   **A:** Only **after** AuthN, RBAC AuthZ, mutating/validating admission webhooks, schema validation, AND **`etcd` Raft quorum commit**.
2. **Q:** Quorum formula for an `etcd` cluster of size `N`?
   **A:** `⌊N/2⌋ + 1`. Size **3** tolerates 1 failure; size **4** needs 3 (still tolerates only 1!); size **5** tolerates 2. Always use odd sizes.
3. **Q:** Two phases of `kube-scheduler`?
   **A:** **Filter** (predicates: resources, taints/tolerations, nodeSelector, affinity, zone) → **Score** (priorities: bin-packing, topology spread, image locality) → Bind.
4. **Q:** Do running pods die if `etcd` and `kube-apiserver` go down?
   **A:** **No** — existing pods keep running via local `kubelet`/`containerd`/eBPF state; scheduling, scaling, and updates stop.
5. **Q:** Real difference between Cilium and Calico in 2025–2026?
   **A:** Both support eBPF. **Cilium** is eBPF-native, replaces `kube-proxy`, adds **Hubble** observability + OSS L7/DNS policies. **Calico** shines for BGP/hybrid/Windows & tiered governance.
6. **Q:** Provisioning speed: Karpenter vs Cluster Autoscaler?
   **A:** **Karpenter: ~45–60s** (direct cloud API, workload-aware instance selection & consolidation) vs **CA: ~3–5 min** (static ASG/node-group scaling).
7. **Q:** What happens if you put `minAvailable: 1` PDB on a 1-replica Deployment with Karpenter?
   **A:** **Zero disruptions allowed** — blocks Karpenter consolidation and node patching forever! Run ≥2 replicas or annotate `do-not-disrupt`.
8. **Q:** What is the #1 Kubernetes FinOps waste driver?
   **A:** **Over-requested CPU/RAM** (requests ≫ actual usage). Track with OpenCost/Kubecost, right-size via VPA recommendations, pack via Karpenter.
9. **Q:** Easy AWS network cost win for EKS clusters pulling images & hitting S3?
   **A:** Attach **free VPC Gateway Endpoints** for S3 & DynamoDB to bypass `$0.045/GB` NAT Gateway data-processing charges.
10. **Q:** Why use GitHub Actions OIDC instead of static cloud keys?
    **A:** Exchanges a short-lived signed JWT (`id-token: write`) for temporary STS credentials — **zero long-lived secrets** to leak or rotate.
11. **Q:** Most common misconfiguration in an AWS OIDC IAM trust policy?
    **A:** Overly broad `sub` claim (`repo:org/*:*`). Lock `sub` strictly to `repo:org/app:environment:production` + pin `aud`.
12. **Q:** Why deploy containers by `@sha256:...` digest instead of `:v1.2` or `:latest`?
    **A:** Tags are **mutable**; digests guarantee **immutable bit-for-bit reproducibility**, verified Cosign signatures, and exact rollbacks.
13. **Q:** Difference between Trivy, Syft/SBOM, and Cosign?
    **A:** **Trivy** scans CVEs/misconfigs; **SBOM** (CycloneDX/SPDX via Syft/Trivy) inventories every package; **Cosign** cryptographically signs & verifies image provenance.
14. **Q:** 5 phases of expand-and-contract zero-downtime DB migration?
    **A:** **Expand** (nullable/additive) → **Dual-write** → **Backfill** (throttled batches) → **Switch reads** → **Contract** (drop old column in a *later* release).
15. **Q:** Why set `SET lock_timeout = '2s'` before `ALTER TABLE` in Postgres?
    **A:** Prevents a DDL waiting on a slow query from blocking **all subsequent reads/writes** behind it in a lock queue pile-up.
16. **Q:** Why do ArgoCD `selfHeal: true` and HPA fight each other?
    **A:** ArgoCD sees HPA's scaled `spec.replicas` as drift and reverts it to Git! Omit `replicas` in Git or add `ignoreDifferences` on `/spec/replicas`.
17. **Q:** Multi-window multi-burn-rate alerting rule for paging on a 99.9% 30-day SLO?
    **A:** **14.4×** burn over **both 5m and 1h** = page (2% budget lost in 1h); **1×** over 6h and 3d = ticket. Eliminates flapping pages.
18. **Q:** What happens when a service exhausts its error budget?
    **A:** **Freeze risky feature releases** and prioritize reliability work until the rolling SLO window recovers (product-aligned policy, not blame).
19. **Q:** Difference between RED and USE monitoring frameworks?
    **A:** **RED** (Rate, Errors, Duration) = request-driven services. **USE** (Utilization, Saturation, Errors) = infrastructure resources (CPU, RAM, disk, queues).
20. **Q:** One Cilium command to diagnose intermittent dropped packets (>1.5 KB MTU blackhole or NetworkPolicy drop) in seconds?
    **A:** `hubble observe --pod <pod-name> --verdict DROPPED`.

---

## G6. Copy-Paste Production Snippets (Interview Reference)

### A. GitHub Actions OIDC + Immutable SHA + Trivy + SBOM + Cosign
```yaml
permissions:
  id-token: write   # Required for OIDC JWT & keyless Cosign signing
  contents: read
  packages: write

jobs:
  build-sign-push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<40-char-commit-sha>
      - uses: aws-actions/configure-aws-credentials@<40-char-commit-sha>
        with:
          role-to-assume: arn:aws:iam::123456789012:role/gha-ecr-push-prod
          aws-region: us-east-1
      - id: build
        run: |
          IMAGE="$ECR_REGISTRY/app:${GITHUB_SHA}"
          docker build --platform linux/arm64 -t "$IMAGE" .
          docker push "$IMAGE"
          DIGEST=$(docker inspect --format='{{index .RepoDigests 0}}' "$IMAGE")
          echo "digest=$DIGEST" >> "$GITHUB_OUTPUT"
      - name: Scan CVEs (fail on fixable HIGH/CRITICAL)
        run: trivy image --exit-code 1 --ignore-unfixed --severity HIGH,CRITICAL "${{ steps.build.outputs.digest }}"
      - name: Generate CycloneDX SBOM & Keyless Sign
        run: |
          trivy image --format cyclonedx --output sbom.cdx.json "${{ steps.build.outputs.digest }}"
          cosign sign --yes "${{ steps.build.outputs.digest }}"
```

### B. Safe Postgres Expand-and-Contract Migration Guardrails
```sql
-- Always fail fast instead of stalling prod connection pools!
SET lock_timeout = '2s';
SET statement_timeout = '30s';

-- Non-blocking index build (cannot run inside explicit BEGIN/COMMIT block)
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_orders_user_created
  ON orders (user_id, created_at DESC);

-- Non-blocking FK / CHECK constraint (2-step)
ALTER TABLE orders ADD CONSTRAINT fk_orders_tenant
  FOREIGN KEY (tenant_id) REFERENCES tenants(id) NOT VALID;
-- Subsequent migration step (SHARE UPDATE EXCLUSIVE — allows concurrent R/W):
ALTER TABLE orders VALIDATE CONSTRAINT fk_orders_tenant;
```

### C. Karpenter Safe Production `NodePool` Snippet (Condensed)
```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general-spot
spec:
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 60s
    budgets:
      - nodes: "10%"   # Cap voluntary disruption blast radius
  template:
    spec:
      expireAfter: 720h  # Auto-rotate AMIs every 30 days
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]
        - key: kubernetes.io/arch
          operator: In
          values: ["arm64"]  # ~20% cheaper Graviton price/perf
```

### D. Multi-Window Multi-Burn-Rate Prometheus Alert (99.9% 30d SLO)
```yaml
- alert: HighErrorBudgetBurnRatePage
  expr: |
    (service:http_errors:ratio_rate5m > (14.4 * 0.001))
    and
    (service:http_errors:ratio_rate1h > (14.4 * 0.001))
  for: 2m
  labels:
    severity: page
  annotations:
    summary: "Fast error budget burn (14.4×) — ~2% of 30d budget consumed in 1h"
    runbook_url: "https://runbooks.internal/slo-burn-rate"
```

---

## G7. Incident War-Room Triage Cheat Sheet (Copy-Paste Commands)

| Live Outage Symptom | First 60-Second Command | What You're Looking For |
|---|---|---|
| **Pod stuck `Pending`** | `kubectl describe pod <pod> -n <ns> \| tail -n 25` | `Insufficient cpu/memory`, taint/toleration mismatch, unbound PVC, or Karpenter `NodePool` limit hit. |
| **Pod `OOMKilled` (exit `137`)** | `kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[*].lastState}'` | `reason: OOMKilled` → memory limit too low or leak; check container RSS vs `cgroup` limit, not host RAM. |
| **Service returns `503` / no traffic** | `kubectl get endpointslices -l kubernetes.io/service-name=<svc>` | Empty endpoints = `selector` label mismatch or failing `readinessProbe`. |
| **Intermittent pod drops / policy deny** | `hubble observe --pod <pod> --verdict DROPPED -f` | Instant eBPF verdict: `Policy denied` (L3/L4/L7), `MTU`, or DNS egress block. |
| **Node `NotReady` / disk pressure** | `kubectl describe node <node> \| grep -A 12 Conditions` | `DiskPressure`, `MemoryPressure`, `PIDPressure`, or dead `containerd`/`kubelet`. |
| **Image pull failure (`ImagePullBackOff`)** | `kubectl describe pod <pod> \| grep -iE 'failed\|pull\|401\|403\|denied'` | Expired ECR token, missing IRSA/Pod Identity role, wrong `@sha256:` digest, or NAT/endpoint block. |
| **HPA refuses to scale up** | `kubectl describe hpa <hpa> -n <ns>` | Missing `resources.requests.cpu` on container, `metrics-server` down, or hitting `maxReplicas`. |
| **Karpenter not launching nodes** | `kubectl logs -n kube-system -l app.kubernetes.io/name=karpenter --tail=80` | `NodePool` quota exhausted, Spot capacity unavailable, or conflicting `topologySpreadConstraints`. |
| **ArgoCD stuck `OutOfSync` / `Degraded`** | `argocd app diff <app> && argocd app get <app> --show-operation` | Drift against HPA `replicas`, webhook-injected fields, or failed hook/Job blocking sync wave. |
| **Postgres locked / connection spike** | `SELECT pid, state, wait_event_type, query_start, left(query,80) FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;` | Long-running query blocking DDL (`ACCESS EXCLUSIVE` lock pile-up) — inspect `pg_blocking_pids(pid)`. |

---

## G8. Progressive Delivery, Policy-as-Code & Terraform Guardrails

### A. Argo Rollouts Canary with Auto-Rollback on SLI Breach
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: payments-api
spec:
  replicas: 10
  strategy:
    canary:
      steps:
        - setWeight: 5
        - pause: { duration: 3m }
        - analysis:
            templates:
              - templateName: slo-error-rate-check
        - setWeight: 25
        - pause: { duration: 5m }
        - setWeight: 50
        - pause: { duration: 5m }
      analysis:
        startingStep: 1
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: slo-error-rate-check
spec:
  metrics:
    - name: http-5xx-rate
      interval: 1m
      failureLimit: 2
      successCondition: result[0] <= 0.01  # Abort & rollback if >1% 5xx
      provider:
        prometheus:
          address: http://prometheus.monitoring:9090
          query: |
            sum(rate(http_requests_total{app="payments-api",status=~"5.."}[2m]))
            / sum(rate(http_requests_total{app="payments-api"}[2m]))
```

### B. Kyverno Policy: Block Mutable Tags (`:latest` / Missing `@sha256:`)
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-immutable-image-digest
spec:
  validationFailureAction: Enforce
  background: false
  rules:
    - name: check-sha256-digest
      match:
        any:
          - resources:
              kinds: ["Pod"]
              namespaces: ["prod-*"]
      validate:
        message: "Production images must use immutable @sha256: digest."
        pattern:
          spec:
            containers:
              - image: "*@sha256:*"
```

### C. Terraform Production Safety Checklist (What Staff Engineers Say)
- **Remote encrypted state + locking:** S3 bucket with versioning + KMS encryption + SSE + DynamoDB lock table (or native S3 `use_lockfile = true` in modern Terraform 1.10+) — **never** local `terraform.tfstate`.
- **OIDC-authenticated PR plans:** Read-only plan role posts `terraform plan` diff directly as a PR comment; apply role runs **only** on protected `main` with Environment approval.
- **State blast-radius isolation:** Split state by **environment × layer** (`network`, `eks-core`, `rds`, `app-services`) so a bad app change cannot accidentally plan a VPC destroy.
- **Destructive protection:** `lifecycle { prevent_destroy = true }` on RDS, KMS keys, S3 data buckets, and EKS control planes.
- **Drift detection:** Scheduled nightly `terraform plan -detailed-exitcode` alerts Slack/PagerDuty if someone clicked inside the AWS Console.
- **Policy-as-code pre-merge:** Run `tflint` + `checkov`/`trivy config` in CI to block `0.0.0.0/0` SSH ingress, unencrypted EBS/S3, and wildcard IAM `*` policies *before* `apply`.

### D. Kubernetes Security Hardening Baseline (Pod Security Standards: `restricted`)
```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 65532          # distroless nonroot UID
  seccompProfile:
    type: RuntimeDefault
containers:
  - name: app
    image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/app@sha256:...
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
    resources:
      requests:
        cpu: "250m"
        memory: "256Mi"
      limits:
        memory: "256Mi"     # Match memory request=limit for Guaranteed QoS; avoid CPU limits throttling unless needed
```
*Interview Nuance:* Mention why many SRE teams **omit CPU `limits`** on latency-sensitive web services (Linux CFS quota throttling causes p99 tail-latency spikes even when the node is 70% idle!), while **always setting memory `requests == limits`** so the kernel doesn't surprise-kill pods unpredictably.

### E. DNS, TLS & Ingress Latency Checklist (Sub-50ms P99)
- **`ndots:5` DNS amplification:** Kubernetes defaults to `ndots:5`, causing every external call (`api.stripe.com`) to fire **up to 4–5 wasted search-domain queries** (IPv4 + IPv6 = 8–10 UDP packets!) before resolving. Fix: set `dnsConfig: { options: [{ name: ndots, value: "2" }] }` or trailing dot (`api.stripe.com.`), and run **NodeLocal DNSCache** to bypass `conntrack` UDP races.
- **Graceful zero-downtime Pod termination sequence:** `SIGTERM` sent **concurrently** with EndpointSlice removal → add a `preStop: { exec: { command: ["sh", "-c", "sleep 5"] } }` (or longer grace window inside app) so in-flight kube-proxy/ALB/Envoy updates propagate *before* the app stops accepting connections, preventing intermittent `502 Bad Gateway` during every deploy!
- **TLS cert lifecycle:** Automate via **cert-manager** (ACME/Let's Encrypt or private CA) with alerting on `certmanager_certificate_expiration_timestamp_seconds` < 14 days so a forgotten cert never causes a Sunday outage.

---

## Appendix: Drills, Mistakes & Night-Before Revision

> Note: flashcards, hardening checklists, and incident cheat sheets already exist above. This appendix adds the missing timed drills plus weak-vs-strong contrasts, tick-box revision, and hidden-answer recall. Hands-on claims must stay honest: describe only tools actually used, and say "I have studied X" where that is the truth.

### Common Mistakes: Weak vs Strong

| # | Weak answer / move | Strong answer / move | Why it matters |
|---|---|---|---|
| 1 | "We deploy on Fridays, carefully." | Progressive delivery: canary/blue-green, automated rollback triggers, freeze windows for risky changes. | Shows blast-radius thinking. |
| 2 | Secrets in env files committed "temporarily." | Secret manager, short-lived credentials, rotation, scanning in CI, never in images or git. | One leak compromises everything. |
| 3 | `latest` image tags in production. | Immutable digest/tag per build, promotion across environments, rollback = redeploy known digest. | Reproducibility and safe rollback. |
| 4 | Terraform apply straight to prod from a laptop. | Plan in CI, review, state locking, remote state, policy checks, drift detection. | Prevents state corruption and surprise destroys. |
| 5 | Alerts on CPU only. | SLO-based alerts on user symptoms (latency, errors, saturation) with runbooks. | CPU alerts page without user impact, miss real outages. |
| 6 | "Kubernetes fixes scaling." | Requests/limits, HPA on the right signal, pod disruption budgets, node capacity, load testing. | Orchestration without capacity planning still falls over. |
| 7 | One giant pipeline, 45 minutes, flaky. | Parallel stages, caching, fast feedback, flaky-test quarantine with ownership. | Slow pipelines get bypassed, then quality drops. |
| 8 | Backups assumed working. | Restore drills on a schedule; RPO/RTO stated and tested. | Untested backups are a hope, not a plan. |
| 9 | Root containers, wide-open security groups. | Non-root, least-privilege IAM/network policies, image scanning, signed artifacts. | Defence in depth is a senior signal. |
| 10 | Manual runbook steps from memory. | Automate toil, blameless postmortems, action items tracked to closure. | Reliability is a system, not heroics. |

### Timed Practice Drills

**Drill 1 — Incident triage (15 minutes).** "Checkout error rate 20%, deploy 10 minutes ago." Talk through mitigate-first steps. *Pass:* rollback/feature-flag decision before root-cause hunt, comms cadence, and one metric you watch to confirm recovery.

**Drill 2 — Pipeline design (15 minutes).** Design CI/CD for a containerized API: build, test, scan, promote, deploy, rollback. *Pass:* immutable artifacts, environment promotion, approval only where risk warrants, rollback under five minutes explained.

**Drill 3 — Terraform safety review (10 minutes).** Given a plan that replaces a database, list your checks. *Pass:* state/backup, replacement vs in-place, downtime, drift, and who approves — before apply is mentioned.

**Drill 4 — Kubernetes debugging (15 minutes).** Pod CrashLoopBackOff then OOMKilled: ordered commands and hypotheses. *Pass:* logs/describe/events order, requests vs limits reasoning, probe misconfiguration considered.

**Drill 5 — SLO design (20 minutes).** Define SLIs/SLOs and alerting for a payments API. *Pass:* user-centred indicators, error budget policy, burn-rate alerts, and what you stop shipping when budget is exhausted.

### Night-Before Revision Checklist

- [ ] I can explain CI vs CD vs progressive delivery with rollback.
- [ ] I know image immutability, scanning, and supply-chain basics.
- [ ] I can describe Terraform state, locking, plan review, and drift.
- [ ] I know Kubernetes requests/limits, probes, HPA, and disruption budgets.
- [ ] I can define SLI/SLO/error budget and burn-rate alerting.
- [ ] I can walk an incident: mitigate, communicate, diagnose, postmortem.
- [ ] I know secrets management and least-privilege patterns.
- [ ] I can explain DNS/TLS/ingress latency checks at a high level.
- [ ] I have one honest story: an outage or deploy problem I actually handled.
- [ ] I clearly separate tools used hands-on from tools only studied.

### Active Recall Questions

1. Why are immutable image tags essential?
<details><summary>Answer</summary>The same artifact promotes and rolls back deterministically; mutable tags make "what is running?" unanswerable.</details>

2. Canary vs blue-green?
<details><summary>Answer</summary>Canary shifts a small traffic slice and watches metrics; blue-green swaps whole environments, costing double capacity briefly.</details>

3. What does Terraform state locking prevent?
<details><summary>Answer</summary>Concurrent applies corrupting state or double-creating resources.</details>

4. Requests vs limits in Kubernetes?
<details><summary>Answer</summary>Requests drive scheduling guarantees; limits cap usage — memory limit breach means OOMKill, CPU breach means throttling.</details>

5. Why alert on symptoms, not causes?
<details><summary>Answer</summary>Users feel latency/errors; cause metrics page without impact and miss novel failures.</details>

6. Error budget exhausted — what changes?
<details><summary>Answer</summary>Feature releases pause; reliability work takes priority until budget recovers.</details>

7. First move in a bad-deploy incident?
<details><summary>Answer</summary>Mitigate: rollback or flag-off, confirm recovery on user metrics, then diagnose.</details>

8. How do you prove backups work?
<details><summary>Answer</summary>Scheduled restore drills into an isolated environment, timed against RTO, data checked against RPO.</details>

9. Least privilege for a CI deploy role?
<details><summary>Answer</summary>Scoped to one service/environment, short-lived credentials, no standing admin, audited.</details>

10. Flaky test strategy?
<details><summary>Answer</summary>Quarantine with an owner and deadline, fix root cause, never silently retry forever.</details>

11. What is drift and how do you catch it?
<details><summary>Answer</summary>Real infrastructure diverging from code; scheduled plans/detection and reconciling through code, not console edits.</details>

12. Pod pending — first three checks?
<details><summary>Answer</summary>Node capacity/requests, taints/tolerations and affinity, image pull or quota issues via events.</details>

13. Why non-root containers?
<details><summary>Answer</summary>Limits blast radius of a container escape or app compromise.</details>

14. Feature flag vs rollback?
<details><summary>Answer</summary>Flags disable a path instantly without redeploy; rollback replaces the artifact when the change is broader.</details>

15. What belongs in a postmortem?
<details><summary>Answer</summary>Timeline, impact, root and contributing causes, what went well, owned action items — blameless.</details>

### Worked Example & Self-Scoring

**Worked example — "Error rate jumped to 20% ten minutes after deploy."** Weak path: open logs, hunt for the bug while users burn, debate in chat. Strong path: mitigate first. If the deploy correlates, roll back or flip the feature flag off, then confirm recovery on the user-facing error rate and latency — not on CPU. Communicate on a cadence: impact, mitigation status, next update time. Only once users are safe, diagnose: diff the release, check dependency and config changes, compare error signatures before and after. Then write the postmortem while memory is fresh: timeline, impact in user terms, root and contributing causes, and owned action items with dates — a canary stage, an automated rollback trigger, a missing alert on the symptom that actually hurt. Notice the ordering discipline: users, communication, diagnosis, prevention. Interviewers test exactly this ordering because production incidents punish the reverse. The same skeleton fits a database failover, a bad Terraform apply, or a certificate expiry: mitigate, communicate, diagnose, prevent. Rehearse saying the first three sentences of an incident response out loud; calm structure in minute one is a senior signal no tool list can fake. And keep claims honest: if you have only studied a platform, say so and describe what you would verify first — interviewers respect the boundary and punish bluffing far more than gaps.

**Self-scoring rubric (score each drill 0–2).** Correctness of the technical plan; ordering (mitigation before diagnosis); quantification (SLOs, blast radius, rollback time); failure modes and prevention named; honesty about hands-on versus studied tools. Totals: 8–10 interview-ready, 5–7 repeat tomorrow timed, below 5 re-read the relevant section then retry closed-book. Keep a dated score table so progress is visible and weak topics are obvious. Final evening: re-run only sub-8 drills, prepare your incident story, then stop and sleep.
