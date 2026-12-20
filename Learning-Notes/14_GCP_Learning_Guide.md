# GCP Learning Guide: From Zero to Google Cloud Architect

> **A Step-by-Step Beginner → Intermediate → Advanced → Mastery Textbook**
>
> Learn Google Cloud Platform by building real systems from the ground up. Every module uses plain-English explanations, everyday analogies, clear ASCII architecture diagrams, and runnable `gcloud`, Terraform HCL, YAML, Python, and SQL examples—plus 3 complete hands-on mini-projects and 10 solved practice exercises.

---

## Course Overview

Welcome to your complete guide to Google Cloud Platform (GCP). Whether you are brand new to the cloud or translating skills from AWS/Azure, this book teaches GCP's clean, global-first architecture step by step.

**What makes GCP distinct (and fun to learn):**
- **Projects first:** Everything belongs to a Project (billing, IAM, APIs, and isolation all start there).
- **Global VPCs by default:** Unlike regional VPCs on other clouds, a single GCP VPC spans the entire globe with regional subnets.
- **Data & container strengths:** `Cloud Run`, `GKE Autopilot`, and `BigQuery` are industry benchmarks for developer productivity.

### Prerequisites
- Basic familiarity with a terminal/command line (macOS, Linux, or Windows WSL2/PowerShell).
- Basic understanding of HTTP, JSON, YAML, Docker concepts, and Git.
- A Google Cloud Free Trial account (we configure billing budgets and alerts in Module 1 before deploying anything!).
- Local tools: `gcloud` CLI, `terraform` >= 1.6, `bq` (included with gcloud), `jq`, and `git`.

### Recommended Study Timeline (8 Weeks, ~6–8 Hours/Week)
| Week | Focus | Outcome |
|------|-------|---------|
| Week 1 | Module 1: Absolute Beginner | GCP Project, billing budget alert, `gcloud` CLI ready, first live Cloud Storage resource |
| Week 2 | Module 2 (Part A): IAM & Global VPC | Service accounts, least-privilege roles, custom VPC, subnets, firewalls, Cloud NAT |
| Week 3 | Module 2 (Part B): Compute & GCS | Compute Engine vs Cloud Run, Cloud Storage classes, lifecycle & uniform access |
| Week 4 | Module 3 (Part A): Databases, LB & Pub/Sub | Cloud SQL, Firestore, BigQuery, HTTPS Load Balancer, Pub/Sub with DLQs |
| Week 5 | Module 3 (Part B): Secrets, Terraform & CI/CD | Secret Manager, KMS, Terraform remote backend, Cloud Build / GitHub Actions |
| Week 6 | Module 4: Advanced Mastery | Resource hierarchy, WIF, GKE Autopilot, PSC, Shared VPC, HA/DR & FinOps |
| Week 7 | Module 5: 3 Progressive Mini-Projects | Full deployed portfolio (GCS site, Pub/Sub pipeline, 3-tier VPC + Cloud SQL) |
| Week 8 | Modules 6 & 7: Exercises & Mastery Check | All 10 solved exercises completed, production-ready checklist checked off |

### Learning Objectives
By the end of this course, you will be able to:
1. Navigate GCP's Resource Hierarchy (`Organization → Folder → Project → Resource`), Regions, Zones, and Shared Responsibility Model.
2. Configure least-privilege IAM roles, Service Accounts, and keyless Workload Identity Federation (WIF).
3. Design global VPC networks with regional subnets, firewall rules, Private Google Access, Cloud Router, and Cloud NAT.
4. Select and operate `Compute Engine`, `Cloud Run`, and `GKE Autopilot` alongside `Cloud Storage`.
5. Build production backends using `Cloud SQL`, `Firestore`, `BigQuery`, `Pub/Sub`, `Secret Manager`, and `Cloud KMS`.
6. Automate everything via Terraform and CI/CD, and harden systems with observability, security, and FinOps controls.

---

## Table of Contents

- [Module 1: Absolute Beginner](#module-1-absolute-beginner)
  - 1.1 Cloud Fundamentals & Shared Responsibility
  - 1.2 Regions, Zones & Google's Global Backbone
  - 1.3 Project Setup & Billing Budget Alerts
  - 1.4 Installing and Configuring the `gcloud` CLI
  - 1.5 Your First Deployed Resource (Cloud Storage Bucket & Web Page)
- [Module 2: Core Foundations](#module-2-core-foundations)
  - 2.1 Identity & Access Management (IAM & Service Accounts)
  - 2.2 Networking Basics: Global VPC, Regional Subnets, Routes, Firewalls & Cloud NAT
  - 2.3 Compute: Compute Engine (GCE) vs Cloud Run
  - 2.4 Object Storage: Google Cloud Storage (GCS)
- [Module 3: Intermediate Builder Level](#module-3-intermediate-builder-level)
  - 3.1 Managed Databases & Analytics: Cloud SQL, Firestore & BigQuery
  - 3.2 Global Load Balancing & Autoscaling (HTTPS LB + MIGs / Cloud Run)
  - 3.3 Messaging & Event-Driven Architecture (Pub/Sub + DLQs)
  - 3.4 Secrets & Encryption (Secret Manager & Cloud KMS)
  - 3.5 Infrastructure as Code with Terraform
  - 3.6 CI/CD Pipelines (Cloud Build & GitHub Actions)
- [Module 4: Advanced Mastery](#module-4-advanced-mastery)
  - 4.1 Multi-Project Org Governance (Folders & Organization Policies)
  - 4.2 Zero-Key Federation (Workload Identity Federation)
  - 4.3 Kubernetes on GCP (GKE Autopilot)
  - 4.4 Private Connectivity (Private Service Connect & Shared VPC)
  - 4.5 Multi-Region High Availability & Disaster Recovery
  - 4.6 Observability (Cloud Monitoring, Logging, Trace & Audit Logs)
  - 4.7 Security Hardening & FinOps Cost Optimization
- [Module 5: 3 Progressive Hands-On Labs / Mini-Projects](#module-5-3-progressive-hands-on-labs--mini-projects)
- [Module 6: 10 Practice Exercises WITH Complete Solutions](#module-6-10-practice-exercises-with-complete-solutions)
- [Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist](#module-7-common-beginner-mistakes--self-assessment-mastery-checklist)

---

## Module 1: Absolute Beginner

### 1.1 Cloud Fundamentals & Shared Responsibility

Imagine Google Cloud like **renting a fully wired, climate-controlled studio** inside Google's global data centers. Google handles the land, physical guards, servers, power, fiber, and cooling; you focus on your app, permissions, and data.

The **Shared Fate / Shared Responsibility Model** divides security duties:
- **Google manages:** physical facilities, hardware lifecycle, hypervisors, global fiber network, and managed service runtimes (`Cloud Run`, `BigQuery`, `Firestore`).
- **You manage:** customer data, IAM bindings, firewall rules, VPC topology, encryption key choices, and OS patching when using `Compute Engine` VMs.

```text
+-------------------------------------------------------------------+
|  YOUR RESPONSIBILITY                                              |
|  - Data Classification, Encryption Choices & Backups              |
|  - IAM Roles, Service Accounts, MFA & Org Policies                |
|  - App Code, Containers, Secrets & VM OS Patching (on GCE)        |
|  - VPC Subnets, Firewall Rules & Load Balancer Policies           |
+-------------------------------------------------------------------+
|  GOOGLE CLOUD RESPONSIBILITY                                      |
|  - Managed Services Control Planes (GKE, Cloud Run, BigQuery)     |
|  - Global Backbone Fiber, Regions, Zones & Edge PoPs              |
|  - Physical Security, Power, Cooling & Custom Titan Hardware      |
+-------------------------------------------------------------------+
```

### 1.2 Regions, Zones & Google's Global Backbone

- **Region** (e.g., `us-central1`, `europe-west1`, `asia-south1`): An independent geographic area containing multiple zones.
- **Zone** (e.g., `us-central1-a`, `us-central1-b`, `us-central1-c`): An isolated failure domain (independent power, cooling, network) inside a Region. **Run production across 2–3 zones minimum.**
- **Global / Multi-Region Services:** Unlike many clouds, GCP's VPC, HTTPS Load Balancer, `Cloud Storage` multi-regions (`US`, `EU`, `ASIA`), and `Cloud Spanner` span Google's private global fiber backbone.

```text
GCP Resource Hierarchy (Permissions flow downward!)
  [Organization: acme.com]
       |
  +----+------------------------+
  |                             |
[Folder: Production]      [Folder: Non-Prod]
  |                             |
[Project: acme-api-prod]  [Project: acme-api-dev]
  |                             |
(VPC, Cloud Run, SQL)     (VPC, Cloud Run, SQL)
```

### 1.3 Project Setup & Billing Budget Alerts

Every GCP resource lives inside a **Project** identified by a globally unique `PROJECT_ID`. Unlike AWS accounts, creating a new project takes seconds and cleanly isolates APIs, quotas, and IAM.

**Day-1 Safety Steps:**
1. Create a dedicated learning project (e.g., `learn-gcp-<your-initials>-01`).
2. Attach a Billing Account and set a **Budget Alert** at $20/month (notifications at 50%, 80%, 100%).
3. Note: Budgets *alert* you by email/Pub/Sub; they do **not** automatically shut down resources unless you wire a Cloud Function to disable billing.

```bash
# Create a dedicated learning project
export PROJECT_ID="learn-gcp-sandbox-$RANDOM"
gcloud projects create "$PROJECT_ID" --name="GCP Learning Sandbox"

# List your billing accounts to find BILLING_ACCOUNT_ID
gcloud billing accounts list

# Link billing (replace 000000-000000-000000 with your ID)
# gcloud billing projects link "$PROJECT_ID" --billing-account=000000-000000-000000
```

### 1.4 Installing and Configuring the `gcloud` CLI

```bash
# macOS (Homebrew)
brew install --cask google-cloud-sdk
brew install jq

# Verify installation
gcloud --version

# Authenticate interactively (opens browser)
gcloud auth login

# Set active project, region, and zone defaults
gcloud config set project "$PROJECT_ID"
gcloud config set compute/region us-central1
gcloud config set compute/zone us-central1-a

# Inspect active config
gcloud config list
```

> **Tip:** Need to switch between work and personal projects? Use **named configurations**:
> `gcloud config configurations create learning && gcloud config set project "$PROJECT_ID"`.

### 1.5 Your First Deployed Resource (Cloud Storage Bucket & Web Page)

Before using Cloud Storage, enable its API (or confirm it's enabled—GCP requires explicit API enablement per project, which prevents unused attack surface).

```bash
# 1. Enable Cloud Storage API
gcloud services enable storage.googleapis.com

# 2. Create a globally unique bucket with Uniform Bucket-Level Access (recommended)
export BUCKET_NAME="gcp-first-site-${PROJECT_ID}"
gcloud storage buckets create "gs://${BUCKET_NAME}" \
  --location=us-central1 \
  --uniform-bucket-level-access \
  --public-access-prevention

# 3. Create and upload a simple HTML page
cat > index.html <<'EOF'
<!doctype html>
<html lang="en">
  <head><meta charset="utf-8"><title>Hello GCP</title></head>
  <body style="font-family: sans-serif; padding: 3rem;">
    <h1>Hello from Google Cloud Storage!</h1>
    <p>My first GCP resource is deployed safely and privately.</p>
  </body>
</html>
EOF

gcloud storage cp index.html "gs://${BUCKET_NAME}/index.html" \
  --content-type="text/html"

# 4. Verify the object exists
gcloud storage ls -l "gs://${BUCKET_NAME}/"

# 5. Cleanup later:
# gcloud storage rm -r "gs://${BUCKET_NAME}"
```

---

## Module 2: Core Foundations

### 2.1 Identity & Access Management (IAM & Service Accounts)

In GCP, every IAM binding answers three questions: **Who (Principal)** can do **What (Role)** on **Which Resource**.

- **Principals:**
  - Google Workspace user (`alice@acme.com`)
  - Google Group (`engineers@acme.com` — **always prefer groups over individuals!**)
  - **Service Account** (`api-runner@my-proj.iam.gserviceaccount.com` — non-human identity for VMs, Cloud Run, GKE, CI/CD)
- **Roles:**
  - *Basic roles* (`Owner`, `Editor`, `Viewer`): Too broad—avoid in production!
  - *Predefined roles* (`roles/storage.objectViewer`, `roles/run.developer`): Scoped to a specific service—**best default choice**.
  - *Custom roles*: Hand-picked exact permissions when predefined roles are still too broad.

```bash
# Create a dedicated Service Account for an app
gcloud iam service-accounts create orders-api-sa \
  --display-name="Orders API Runtime Service Account"

# Grant least-privilege read access ONLY to one bucket
gcloud storage buckets add-iam-policy-binding "gs://${BUCKET_NAME}" \
  --member="serviceAccount:orders-api-sa@${PROJECT_ID}.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"
```

> **Inheritance rule:** An IAM role granted at the **Folder** or **Organization** level automatically applies to every Project inside it. Grant permissions at the *lowest* level needed!

### 2.2 Networking Basics: Global VPC, Regional Subnets, Routes, Firewalls & Cloud NAT

Here is GCP's superpower: a **VPC is global**, while **Subnets are regional**. One VPC (`prod-vpc`) can hold a subnet in `us-central1` (`10.10.0.0/20`) and another in `europe-west1` (`10.20.0.0/20`), and VMs in those subnets talk over Google's private global backbone automatically!

```text
=== GLOBAL VPC: prod-vpc (Custom Mode — no auto subnets!) ============
|  +------------------------------+  +------------------------------+  |
|  | Region: us-central1          |  | Region: europe-west1         |  |
|  | Subnet: 10.10.0.0/20         |  | Subnet: 10.20.0.0/20         |  |
|  | [Cloud Run / GCE / GKE]      |<-|--> [GCE / GKE]               |  |
|  | (No External IPs!)           |  |                              |  |
|  +--------------+---------------+  +------------------------------+  |
|                 |  Private Google Access (reach GCS/BQ privately)    |
|          [Cloud Router + Cloud NAT] ---> Outbound Internet Updates   |
========================================================================
```

**Key Security Best Practice:** Always create VPCs in **Custom Mode** (not Auto Mode, which creates default subnets in every region with overlapping CIDRs).

```bash
# 1. Create a custom-mode global VPC
gcloud compute networks create prod-vpc --subnet-mode=custom

# 2. Create a regional subnet with Private Google Access enabled
gcloud compute networks subnets create app-subnet-us \
  --network=prod-vpc \
  --region=us-central1 \
  --range=10.10.0.0/20 \
  --enable-private-ip-google-access

# 3. Allow SSH ONLY through Identity-Aware Proxy (IAP) — never 0.0.0.0/0!
gcloud compute firewall-rules create allow-ssh-from-iap \
  --network=prod-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:22 \
  --source-ranges=35.235.240.0/20 \
  --target-tags=ssh-iap

# 4. Add Cloud Router + Cloud NAT so private VMs can pull packages outbound
gcloud compute routers create nat-router-us \
  --network=prod-vpc --region=us-central1

gcloud compute routers nats create cloud-nat-us \
  --router=nat-router-us --region=us-central1 \
  --auto-allocate-nat-external-ips \
  --nat-all-subnet-ip-ranges
```

### 2.3 Compute: Compute Engine (GCE) vs Cloud Run

| Dimension | Compute Engine (GCE) | Cloud Run |
|-----------|----------------------|-----------|
| **Analogy** | Leasing a blank Linux server | Dropping a Docker container on a conveyor belt |
| **Scaling** | Minutes (Managed Instance Groups) | Seconds (0 → 1,000+ instances automatically) |
| **Scale to Zero?** | No (pay while VM runs) | Yes (pay $0 when idle!) |
| **OS Patching** | You patch it | Google patches it |
| **Best For** | Legacy apps, custom kernels, GPUs | APIs, web apps, microservices, webhooks |

#### Deploy a Container to Cloud Run in One Command
```bash
gcloud services enable run.googleapis.com

gcloud run deploy hello-cloud-run \
  --image=us-docker.pkg.dev/cloudrun/container/hello \
  --region=us-central1 \
  --allow-unauthenticated \
  --max-instances=3
```

Within ~15 seconds you receive a live, auto-TLS `https://hello-cloud-run-*.run.app` URL!

### 2.4 Object Storage: Google Cloud Storage (GCS)

GCS provides **strong read-after-write consistency** and **11 nines durability** across 4 storage classes:
- `STANDARD`: Hot data, websites, active API assets.
- `NEARLINE`: Accessed ~once per month (30-day min storage duration).
- `COLDLINE`: Accessed ~once per quarter (90-day min).
- `ARCHIVE`: Long-term regulatory archives (365-day min — lowest storage price).

```bash
# Enable object versioning to recover from accidental overwrites/deletes
gcloud storage buckets update "gs://${BUCKET_NAME}" --versioning

# Set a lifecycle rule (tier to NEARLINE at 30 days, delete at 365 days)
cat > lifecycle.json <<'EOF'
{
  "lifecycle": {
    "rule": [
      {
        "action": { "type": "SetStorageClass", "storageClass": "NEARLINE" },
        "condition": { "age": 30 }
      },
      {
        "action": { "type": "Delete" },
        "condition": { "age": 365 }
      }
    ]
  }
}
EOF
gcloud storage buckets update "gs://${BUCKET_NAME}" --lifecycle-file=lifecycle.json
```

---

## Module 3: Intermediate Builder Level

### 3.1 Managed Databases & Analytics: Cloud SQL, Firestore & BigQuery

| Service | Type | Best For | Standout Feature |
|---------|------|----------|------------------|
| **Cloud SQL** | Managed Postgres / MySQL / SQL Server | Transactional app DBs, ACID joins | Automated backups, HA failover, Private IP |
| **Firestore** | Serverless NoSQL Document DB | Mobile/web apps, real-time sync | Offline support, automatic scaling |
| **BigQuery** | Serverless Data Warehouse | Analytics over TBs–PBs of data | Pay per byte scanned, zero servers, BI-ready SQL |

#### BigQuery SQL Example: Revenue by Country
```sql
SELECT
  country_code,
  COUNT(*) AS total_orders,
  ROUND(SUM(total_cents) / 100.0, 2) AS gross_revenue_usd
FROM `my-project.analytics.orders`
WHERE order_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)
  AND status = 'PAID'
GROUP BY country_code
ORDER BY gross_revenue_usd DESC
LIMIT 10;
```

> **Cost-saving tip in BigQuery:** Always partition big tables by date (`PARTITION BY order_date`), cluster by frequently filtered columns (`CLUSTER BY country_code`), and **never run `SELECT *`** on huge tables—you pay for the bytes read!

### 3.2 Global Load Balancing & Autoscaling

GCP's **Global External Application Load Balancer** gives you a **single global Anycast IP address** that terminates HTTPS at Google's edge PoP closest to your user, blocks DDoS with **Cloud Armor**, and routes traffic to:
- **Serverless NEGs** (Cloud Run services across multiple regions)
- **Managed Instance Groups (MIGs)** of Compute Engine VMs with autoscaling
- **GKE Ingress / Gateway API** backends
- **Cloud Storage backend buckets** (with Cloud CDN enabled)

### 3.3 Messaging & Event-Driven Architecture (Pub/Sub + DLQs)

**Cloud Pub/Sub** is Google's global, serverless messaging backbone for decoupling microservices and ingesting streaming analytics.
- **Topic:** Named channel where producers publish messages.
- **Subscription:** How consumers read messages (`Pull` or `Push` to Cloud Run HTTP endpoints).
- **Dead-Letter Topic (DLT):** Catches messages that fail repeatedly (e.g., after 5 attempts) so bad payloads don't stall your pipeline.

```text
[Order Service] ---> [Pub/Sub Topic: orders-events]
                        |---> [Sub: billing-sub]   ---> [Billing Cloud Run]
                        |---> [Sub: email-sub]     ---> [Email Cloud Run]
                        |---> [Sub: orders-dlt]    ---> (Failed messages for inspection)
```

```bash
gcloud services enable pubsub.googleapis.com

gcloud pubsub topics create orders-events
gcloud pubsub topics create orders-dlt

gcloud pubsub subscriptions create billing-sub \
  --topic=orders-events \
  --ack-deadline=30 \
  --dead-letter-topic=orders-dlt \
  --max-delivery-attempts=5

# Publish and pull a test message
gcloud pubsub topics publish orders-events --message='{"orderId":"ord-101","total":49.99}'
gcloud pubsub subscriptions pull billing-sub --auto-ack --limit=1
```

### 3.4 Secrets & Encryption (Secret Manager & Cloud KMS)

Never put database passwords or API keys in Docker images, Git repos, or plaintext Cloud Run env vars.
- **Secret Manager:** Versioned, audited secret storage that mounts directly into Cloud Run or GKE as env vars or files.
- **Cloud KMS:** Manages cryptographic keys for Customer-Managed Encryption Keys (CMEK) on GCS, Cloud SQL, BigQuery, and Pub/Sub.

```bash
gcloud services enable secretmanager.googleapis.com

printf "SUPER_SECRET_DB_PASS" | gcloud secrets create db-password \
  --replication-policy="automatic" \
  --data-file=-

# Allow only the app's Service Account to read it
gcloud secrets add-iam-policy-binding db-password \
  --member="serviceAccount:orders-api-sa@${PROJECT_ID}.iam.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"
```

### 3.5 Infrastructure as Code with Terraform

```hcl
# main.tf
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    google = { source = "hashicorp/google", version = "~> 5.30" }
  }
  backend "gcs" {
    bucket = "acme-tfstate-prod"
    prefix = "gcp/app"
  }
}

provider "google" {
  project = var.project_id
  region  = var.region
}

variable "project_id" { type = string }
variable "region"     { default = "us-central1" }

resource "google_storage_bucket" "app_data" {
  name                        = "${var.project_id}-app-data"
  location                    = var.region
  uniform_bucket_level_access = true
  public_access_prevention    = "enforced"
  versioning { enabled = true }
}

output "bucket_url" { value = google_storage_bucket.app_data.url }
```

### 3.6 CI/CD Pipelines (Cloud Build & GitHub Actions)

Here is a clean **Cloud Build** pipeline that builds a Docker image, pushes it to **Artifact Registry**, and deploys a new revision to **Cloud Run**:

```yaml
# cloudbuild.yaml
steps:
  - name: "gcr.io/cloud-builders/docker"
    args: ["build", "-t", "${_REGION}-docker.pkg.dev/$PROJECT_ID/apps/orders-api:$SHORT_SHA", "."]
  - name: "gcr.io/cloud-builders/docker"
    args: ["push", "${_REGION}-docker.pkg.dev/$PROJECT_ID/apps/orders-api:$SHORT_SHA"]
  - name: "gcr.io/google.com/cloudsdktool/cloud-sdk"
    entrypoint: gcloud
    args:
      - run
      - deploy
      - orders-api
      - --image=${_REGION}-docker.pkg.dev/$PROJECT_ID/apps/orders-api:$SHORT_SHA
      - --region=${_REGION}
      - --platform=managed
substitutions:
  _REGION: us-central1
images:
  - "${_REGION}-docker.pkg.dev/$PROJECT_ID/apps/orders-api:$SHORT_SHA"
```

---

## Module 4: Advanced Mastery

### 4.1 Multi-Project Org Governance (Folders & Organization Policies)

Production teams never pile everything into one project. Use GCP's hierarchy to separate environments and blast radii:
- **Organization (`acme.com`)**
  - **Folder: `Shared-Services`** (`host-vpc-prod`, `security-logs`, `cicd-artifacts`)
  - **Folder: `Production`** (`payments-prod`, `orders-prod`)
  - **Folder: `Non-Prod`** (`payments-dev`, `orders-staging`, `sandbox`)

Apply **Organization Policy Constraints** as preventive guardrails across entire folders:
- `iam.disableServiceAccountKeyCreation` — **Stops developers from downloading JSON service account keys!**
- `compute.vmExternalIpAccess` — Blocks accidental public IPs on VMs.
- `storage.uniformBucketLevelAccess` — Enforces uniform IAM on every GCS bucket.
- `gcp.resourceLocations` — Restricts data residency to approved regions (e.g., `in:eu-locations`).

### 4.2 Zero-Key Federation (Workload Identity Federation)

Downloading a JSON service account key file and pasting it into GitHub Secrets is a major security liability—it never expires until someone rotates it. **Workload Identity Federation (WIF)** lets GitHub Actions exchange a short-lived OIDC JWT for temporary GCP credentials.

```text
[GitHub Actions Job]
   |-- 1. Gets OIDC JWT signed by GitHub
   |-- 2. Exchanges via GCP Security Token Service (STS)
   v
[Workload Identity Pool + Provider] -- checks repo claim --> [Impersonates Deploy SA (1 hr token)]
```

```yaml
# .github/workflows/deploy-gcp.yml
name: Deploy to Cloud Run (Keyless WIF)
on:
  push:
    branches: [main]
permissions:
  id-token: write
  contents: read
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: ${{ secrets.GCP_WIF_PROVIDER }}
          service_account: ${{ secrets.GCP_DEPLOY_SA }}
      - uses: google-github-actions/deploy-cloudrun@v2
        with:
          service: orders-api
          region: us-central1
          image: us-central1-docker.pkg.dev/${{ vars.PROJECT_ID }}/apps/orders-api:${{ github.sha }}
```

### 4.3 Kubernetes on GCP (GKE Autopilot)

Google invented Kubernetes, and **GKE Autopilot** manages the control plane, worker nodes, autoscaling, OS patching, and security defaults automatically—you pay only for the CPU/memory requested by your pods.

```bash
# Create a production-ready GKE Autopilot cluster
gcloud services enable container.googleapis.com
gcloud container clusters create-auto prod-autopilot \
  --region=us-central1 \
  --network=prod-vpc \
  --subnetwork=app-subnet-us
```

```yaml
# orders-api-gke.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
spec:
  replicas: 2
  selector:
    matchLabels: { app: orders-api }
  template:
    metadata:
      labels: { app: orders-api }
    spec:
      serviceAccountName: orders-api-ksa   # Bound via GKE Workload Identity!
      containers:
        - name: api
          image: us-central1-docker.pkg.dev/my-project/apps/orders-api:v1.0.0
          ports: [{ containerPort: 8080 }]
          resources:
            requests: { cpu: "250m", memory: "256Mi" }
            limits:   { cpu: "500m", memory: "512Mi" }
          readinessProbe:
            httpGet: { path: /health, port: 8080 }
            initialDelaySeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: orders-api-svc
spec:
  selector: { app: orders-api }
  ports: [{ port: 80, targetPort: 8080 }]
  type: ClusterIP
```

### 4.4 Private Connectivity (Private Service Connect & Shared VPC)

- **Private Google Access:** Subnet flag letting VMs without external IPs reach Google APIs (`GCS`, `BigQuery`, `Pub/Sub`) over Google's internal network.
- **Private Service Connect (PSC):** Publishes or consumes Google-managed services (`Cloud SQL`, `AlloyDB`, third-party SaaS) via a single private IP endpoint inside your VPC—no messy overlapping CIDR peering!
- **Shared VPC:** A central **Host Project** owns the VPC, subnets, firewalls, and Cloud VPN/Interconnect; **Service Projects** (payments, orders, analytics) deploy VMs/GKE/Cloud Run into assigned subnets without managing networking themselves.

### 4.5 Multi-Region High Availability & Disaster Recovery

Match architecture to your business **RTO** (max downtime) and **RPO** (max data loss):

| Pattern | Cost | RTO / RPO | GCP Building Blocks |
|---------|------|-----------|---------------------|
| **Backup & Restore** | $ | Hours / Hours | Cloud SQL automated backups + cross-region GCS copies |
| **Pilot Light** | $$ | 10–30 min / Minutes | Cloud SQL cross-region read replica; Cloud Run deployed idle in DR region |
| **Warm Standby** | $$$ | Minutes / Seconds | Reduced-capacity services running live in DR + Global HTTPS LB failover |
| **Active-Active** | $$$$ | Near-zero / Near-zero | Global HTTPS LB + multi-region Cloud Run + **Cloud Spanner** multi-region |

### 4.6 Observability (Cloud Monitoring, Logging, Trace & Audit Logs)

1. **Cloud Monitoring:** Dashboards, SLO burn-rate alerts, uptime checks, and Pub/Sub backlog alerts.
2. **Cloud Logging:** Structured JSON logs searchable via Logs Explorer; route logs to BigQuery or GCS via Log Sinks for long-term retention.
3. **Cloud Trace:** Distributed latency flamegraphs across Cloud Run, Pub/Sub, and Cloud SQL (OpenTelemetry compatible).
4. **Cloud Audit Logs:** Immutable trail of *Admin Activity* (free, always on), *Data Access*, and *System Events*—answers "who deleted that bucket?" instantly.

### 4.7 Security Hardening & FinOps Cost Optimization

**Security Hardening:**
- Enable **Security Command Center (SCC)** to catch misconfigured buckets, exposed ports, and leaked keys.
- Put **Cloud Armor** WAF rules in front of public Global HTTPS Load Balancers (DDoS + OWASP top 10).
- Use **VPC Service Controls** to build a zero-exfiltration data perimeter around sensitive BigQuery/GCS projects.
- Enforce **Binary Authorization** on GKE/Cloud Run so only signed CI/CD images can deploy.

**FinOps Quick Wins:**
- Buy **Committed Use Discounts (CUDs)** for predictable Compute Engine/GKE/Cloud SQL workloads (up to 57% off).
- Use **Spot VMs** for batch jobs, ML training, and CI runners (60–91% savings).
- Rightsize idle VMs and GKE requests using **Active Assist / Recommender** insights.
- Partition & cluster **BigQuery** tables and set `maximum-bytes-billed` guardrails on ad-hoc analytics queries.

---

## Module 5: 3 Progressive Hands-On Labs / Mini-Projects

### Lab 1 (Beginner): Private GCS Static Site + Global HTTPS LB & Cloud CDN

**Goal:** Serve a global HTTPS website cached at Google's edge while keeping `public_access_prevention = enforced` on the bucket.

```text
User (HTTPS) --> [Global External HTTPS LB + Cloud CDN] --> [Private GCS Backend Bucket]
```

**Steps:**
1. Upload `index.html` and `404.html` to a private bucket created with `--uniform-bucket-level-access --public-access-prevention`.
2. Reserve a global static IP and create a backend bucket with CDN enabled:
```bash
gcloud compute addresses create site-global-ip --global
gcloud compute backend-buckets create site-backend \
  --gcs-bucket-name="$BUCKET_NAME" \
  --enable-cdn
gcloud compute url-maps create site-url-map --default-backend-bucket=site-backend
gcloud compute target-http-proxies create site-http-proxy --url-map=site-url-map
gcloud compute forwarding-rules create site-http-rule \
  --global --target-http-proxy=site-http-proxy \
  --address=site-global-ip --ports=80
```
3. (For HTTPS with your domain) Attach a **Google-managed SSL certificate** and `target-https-proxy` on port `443`.
4. Verify your bucket cannot be listed anonymously, while your Load Balancer IP serves `index.html` globally.

### Lab 2 (Intermediate): Serverless Event Pipeline (GCS → Pub/Sub → Cloud Run → Firestore)

**Goal:** Automatically parse JSON invoices uploaded to Cloud Storage and save metadata in Firestore.

```python
# main.py — FastAPI / Flask Cloud Run receiver for Pub/Sub push
import base64, json, os
from flask import Flask, request
from google.cloud import firestore

app = Flask(__name__)
db = firestore.Client()

@app.post("/")
def handle_pubsub():
    envelope = request.get_json(silent=True) or {}
    msg = envelope.get("message", {})
    raw_data = base64.b64decode(msg.get("data", "")).decode("utf-8")
    payload = json.loads(raw_data)

    doc_id = payload.get("name", "unknown").replace("/", "_")
    db.collection("processed_files").document(doc_id).set({
        "bucket": payload.get("bucket"),
        "name": payload.get("name"),
        "size_bytes": int(payload.get("size", 0)),
        "content_type": payload.get("contentType"),
    })
    return ("ok", 204)
```

**Wire GCS notifications to Pub/Sub:**
```bash
gcloud storage buckets notifications create "gs://${BUCKET_NAME}" \
  --topic=orders-events \
  --event-types=OBJECT_FINALIZE \
  --payload-format=json
```

### Lab 3 (Advanced): Production Custom VPC + Cloud SQL Private IP + Cloud NAT (Terraform HCL)

**Goal:** Build an isolated production network where **Cloud SQL has zero public IP** and is reachable only from inside your custom VPC.

```hcl
# network-and-sql.tf
resource "google_compute_network" "prod" {
  name                    = "prod-vpc"
  auto_create_subnetworks = false
}

resource "google_compute_subnetwork" "app" {
  name                     = "app-subnet-us"
  ip_cidr_range            = "10.10.0.0/20"
  region                   = var.region
  network                  = google_compute_network.prod.id
  private_ip_google_access = true
}

resource "google_compute_router" "nat_router" {
  name    = "nat-router-us"
  region  = var.region
  network = google_compute_network.prod.id
}

resource "google_compute_router_nat" "nat" {
  name                               = "cloud-nat-us"
  router                             = google_compute_router.nat_router.name
  region                             = var.region
  nat_ip_allocate_option             = "AUTO_ONLY"
  source_subnetwork_ip_ranges_to_nat = "ALL_SUBNETWORKS_ALL_IP_RANGES"
}

resource "google_compute_global_address" "private_ip_range" {
  name          = "google-managed-services-range"
  purpose       = "VPC_PEERING"
  address_type  = "INTERNAL"
  prefix_length = 16
  network       = google_compute_network.prod.id
}

resource "google_service_networking_connection" "private_vpc_connection" {
  network                 = google_compute_network.prod.id
  service                 = "servicenetworking.googleapis.com"
  reserved_peering_ranges = [google_compute_global_address.private_ip_range.name]
}

resource "google_sql_database_instance" "postgres" {
  name             = "orders-postgres-prod"
  database_version = "POSTGRES_16"
  region           = var.region
  depends_on       = [google_service_networking_connection.private_vpc_connection]

  settings {
    tier              = "db-custom-2-7680"
    availability_type = "REGIONAL"   # Automatic HA failover across zones
    ip_configuration {
      ipv4_enabled    = false        # NO public IP!
      private_network = google_compute_network.prod.id
    }
    backup_configuration {
      enabled                        = true
      point_in_time_recovery_enabled = true
    }
  }
}
```

**Verify with:** `terraform init && terraform validate && terraform plan`

---

## Module 6: 10 Practice Exercises WITH Complete Solutions

### Exercise 1 (Beginner): Inspect Active Project & Account
**Task:** Print your currently active `gcloud` project and authenticated account in one line.
**Solution:**
```bash
echo "Project: $(gcloud config get-value project) | Account: $(gcloud config get-value account)"
```

### Exercise 2 (Beginner): Grant Least-Privilege Read Access to a Bucket
**Task:** Allow `analytics-sa@my-proj.iam.gserviceaccount.com` to read objects from `gs://my-raw-data` without write/delete access.
**Solution:**
```bash
gcloud storage buckets add-iam-policy-binding gs://my-raw-data \
  --member="serviceAccount:analytics-sa@my-proj.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"
```

### Exercise 3 (Beginner): Enable Versioning & Prevent Accidental Public Exposure
**Task:** Harden an existing GCS bucket `gs://my-app-backups` against public leaks and overwrites.
**Solution:**
```bash
gcloud storage buckets update gs://my-app-backups \
  --uniform-bucket-level-access \
  --public-access-prevention \
  --versioning
```

### Exercise 4 (Intermediate): Private VM Cannot Reach Cloud Storage
**Task:** A GCE VM without an external IP can't run `gcloud storage ls`. What is the cleanest, zero-NAT-cost fix?
**Solution:** Enable **Private Google Access** on the VM's subnet:
```bash
gcloud compute networks subnets update app-subnet-us \
  --region=us-central1 \
  --enable-private-ip-google-access
```

### Exercise 5 (Intermediate): Partition a BigQuery Table to Slash Costs
**Task:** Create a `events` table partitioned by `event_date` and clustered by `event_type`.
**Solution:**
```sql
CREATE TABLE `my_project.analytics.events` (
  event_id    STRING,
  event_type  STRING,
  user_id     STRING,
  event_date  DATE,
  payload     JSON
)
PARTITION BY event_date
CLUSTER BY event_type;
```

### Exercise 6 (Intermediate): Mount a Secret into Cloud Run Safely
**Task:** Deploy `orders-api` with Secret Manager secret `db-password` injected as env var `DB_PASS`.
**Solution:**
```bash
gcloud run deploy orders-api \
  --image=us-central1-docker.pkg.dev/${PROJECT_ID}/apps/orders-api:latest \
  --region=us-central1 \
  --service-account="orders-api-sa@${PROJECT_ID}.iam.gserviceaccount.com" \
  --set-secrets="DB_PASS=db-password:latest"
```

### Exercise 7 (Intermediate): Inspect Stuck Messages in a Pub/Sub Dead-Letter Sub
**Task:** Create a pull subscription for `orders-dlt` and inspect up to 5 failed messages without deleting them.
**Solution:**
```bash
gcloud pubsub subscriptions create orders-dlt-inspect --topic=orders-dlt
gcloud pubsub subscriptions pull orders-dlt-inspect --limit=5
```

### Exercise 8 (Advanced): Block Service Account JSON Key Downloads Org-Wide
**Task:** Name the Organization Policy constraint that prevents creating long-lived SA keys and show the CLI command.
**Solution:** Constraint `iam.disableServiceAccountKeyCreation`:
```bash
gcloud org-policies set-policy - <<'EOF'
name: organizations/123456789012/policies/iam.disableServiceAccountKeyCreation
spec:
  rules:
  - enforce: true
EOF
```

### Exercise 9 (Advanced): Restrict Cloud Run Ingress to Internal + LB Only
**Task:** Ensure a backend Cloud Run API cannot be hit directly on its public `*.run.app` URL—only through your Global HTTPS Load Balancer or internal VPC.
**Solution:**
```bash
gcloud run services update orders-api \
  --region=us-central1 \
  --ingress=internal-and-cloud-load-balancing
```

### Exercise 10 (Advanced): Choose the Right GCP Database
**Task:** Match each workload to the best GCP database:
1. Global banking ledger requiring strict ACID across 3 continents.
2. Mobile chat app needing real-time updates & offline sync.
3. E-commerce relational orders table (Postgres).
4. Analyzing 50 TB of clickstream logs with SQL.

**Solution:**
1. **Cloud Spanner** (global strong consistency + horizontal scale)
2. **Firestore** (serverless document DB + real-time/offline SDKs)
3. **Cloud SQL for PostgreSQL** (or AlloyDB for high throughput)
4. **BigQuery** (serverless petabyte-scale SQL warehouse)

---

## Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist

### Top 10 Common Beginner Mistakes
| Mistake | Why It Hurts | Do This Instead |
|---------|-------------|-----------------|
| Granting `roles/owner` or `roles/editor` to apps | Violates least privilege; huge blast radius | Create a dedicated Service Account with predefined roles |
| Downloading JSON Service Account keys | Leaked keys stay valid forever | Use **Workload Identity Federation (WIF)** & attached SAs |
| Using **Auto Mode** VPCs in production | Overlapping CIDRs across regions block peering/VPN | Always create **Custom Mode** VPCs with planned CIDRs |
| Opening firewall rule `0.0.0.0/0` on port `22` / `5432` | Constant internet scanning & compromise | Use **IAP tunneling** (`35.235.240.0/20`) & Private IP |
| Running `SELECT *` on huge BigQuery tables | Unnecessary TBs scanned = huge bill | Select explicit columns, partition by date, set byte limits |
| Forgetting that Budget Alerts don't stop spend | Forgotten GKE/SQL clusters keep billing | Combine budgets with alerts + clean up sandbox projects |
| Putting secrets in plain Cloud Run env vars | Visible in Console/CLI revisions | Use **Secret Manager** `--set-secrets` |
| Mixing prod and dev inside one Project | Accidental deletion or IAM bleed across envs | Use separate Projects under `Prod` / `Non-Prod` Folders |
| Leaving Cloud SQL with a public IP | Direct brute-force exposure | Disable public IP; use Private IP / Cloud SQL Auth Proxy |
| Ignoring Uniform Bucket-Level Access | Legacy per-object ACLs cause accidental public leaks | Always enable `--uniform-bucket-level-access` + `--public-access-prevention` |

### Self-Assessment Mastery Checklist
**Beginner**
- [ ] I can explain Projects, Folders, Organizations, Regions, Zones, and Shared Responsibility.
- [ ] I created a sandbox Project with a Billing Budget alert and configured `gcloud` CLI.
- [ ] I enabled an API, created a private GCS bucket, uploaded a file, and cleaned it up.

**Intermediate**
- [ ] I can build a custom-mode VPC with regional subnets, Private Google Access, IAP SSH, and Cloud NAT.
- [ ] I know when to use Compute Engine vs Cloud Run, and Cloud SQL vs Firestore vs BigQuery.
- [ ] I can wire Pub/Sub topics, subscriptions, and Dead-Letter Topics.
- [ ] I can write Terraform with a GCS remote backend and deploy containers with Cloud Build.

**Advanced / Mastery**
- [ ] I can enforce Organization Policies (e.g., disable SA key creation) across Folders.
- [ ] My GitHub Actions deploys using keyless Workload Identity Federation (WIF).
- [ ] I can launch and operate GKE Autopilot workloads with probes and Workload Identity.
- [ ] I can architect Private Service Connect, Shared VPC, and RTO/RPO-aligned multi-region DR.
- [ ] I apply Cloud Monitoring, Logging, Trace, Audit Logs, Cloud Armor, and BigQuery/CUD FinOps controls.

> **Next Step:** Continue practicing by pairing this course book with the **Google Cloud Architecture Framework** and your `12_GCP_Interview_Notes.md` Q&A bank to lock in mastery!
