# AWS Learning Guide: From Zero to Cloud Architect

> **A Step-by-Step Beginner → Intermediate → Advanced → Mastery Textbook**
>
> Learn Amazon Web Services by building real systems—not memorizing trivia. Every chapter explains *what* a service is in plain English, *why* it exists through everyday analogies, *how* it connects to the rest of the cloud, and *how to run it* with real CLI commands, Terraform HCL, YAML, and SQL.

---

## Course Overview

Welcome! This book is designed to take you from opening your very first AWS account to designing secure, multi-region, cost-optimized production architectures.

**How this guide is different from interview notes:**
- Concepts are taught **in build order**: you set up safety rails before you spin up servers, and you learn networking before you debug load balancers.
- Every major topic includes a **plain-English mental model**, a **diagram**, **runnable commands**, and a **quick "Check Yourself" note**.
- You will finish with **3 complete mini-projects** and **10 solved practice exercises** you can run in a sandbox account.

### Prerequisites
- Basic comfort with a terminal/command line (macOS Terminal, Linux shell, or Windows WSL2/PowerShell).
- Basic understanding of HTTP, JSON, YAML, and Git.
- A free-tier eligible AWS account (we configure billing alerts in Module 1 before launching anything!).
- Optional tools installed locally (we install/verify them in Module 1): `aws` CLI v2, `terraform` >= 1.6, `jq`, and `git`.

### Recommended Study Timeline (8 Weeks, ~6–8 Hours/Week)
| Week | Focus | Outcome |
|------|-------|---------|
| Week 1 | Module 1: Absolute Beginner | Secure AWS account, CLI configured, budget alert active, first live resource deployed |
| Week 2 | Module 2 (Part A): IAM & VPC | Least-privilege roles, custom VPC with public/private subnets & NAT |
| Week 3 | Module 2 (Part B): Compute & S3 | EC2, Lambda, S3 lifecycle & encryption mastered |
| Week 4 | Module 3 (Part A): Databases, LB & Messaging | RDS, DynamoDB, ALB, SQS/SNS/EventBridge running together |
| Week 5 | Module 3 (Part B): Secrets, Terraform & CI/CD | Automated infrastructure-as-code with GitHub Actions |
| Week 6 | Module 4: Advanced Mastery | Multi-account governance, OIDC, EKS, PrivateLink, DR & FinOps |
| Week 7 | Module 5: 3 Hands-On Mini-Projects | End-to-end portfolio of deployed architectures |
| Week 8 | Modules 6 & 7: Exercises & Mastery Check | 10 solved labs completed, gaps closed, production-ready |

### Learning Objectives
By the end of this course, you will be able to:
1. Navigate AWS Regions, Availability Zones, IAM, and billing guardrails safely.
2. Design isolated VPC networks with public/private subnets, routing, NAT gateways, and security groups.
3. Choose the right compute (`EC2`, `ECS`, `EKS`, `Lambda`) and storage (`S3`, `EBS`, `EFS`) for a workload.
4. Build decoupled, resilient backends using `RDS`/`Aurora`, `DynamoDB`, `ALB`, `ASG`, `SQS`, `SNS`, and `EventBridge`.
5. Automate infrastructure with Terraform and deploy continuously with GitHub Actions + OIDC (no static keys!).
6. Apply multi-account governance, Kubernetes operations, private networking, disaster recovery, observability, and FinOps.

---

## Table of Contents

- [Module 1: Absolute Beginner](#module-1-absolute-beginner)
  - 1.1 Cloud Fundamentals & The Shared Responsibility Model
  - 1.2 Regions, Availability Zones & Edge Locations
  - 1.3 Safe Account Setup & Billing Alerts
  - 1.4 Installing and Configuring the AWS CLI
  - 1.5 Your First Deployed Resource (Static Website on S3)
- [Module 2: Core Foundations](#module-2-core-foundations)
  - 2.1 Identity & Access Management (IAM)
  - 2.2 Networking Basics: VPC, Subnets, Routes, Firewalls & NAT
  - 2.3 Compute: EC2 vs Lambda (and When to Use Each)
  - 2.4 Object Storage: Amazon S3
- [Module 3: Intermediate Builder Level](#module-3-intermediate-builder-level)
  - 3.1 Managed Databases: RDS, Aurora & DynamoDB
  - 3.2 Load Balancing & Auto Scaling (ALB + ASG)
  - 3.3 Messaging & Event-Driven Systems (SQS, SNS, EventBridge)
  - 3.4 Secrets & Encryption (Secrets Manager, SSM Parameter Store, KMS)
  - 3.5 Infrastructure as Code with Terraform
  - 3.6 CI/CD Pipelines with GitHub Actions
- [Module 4: Advanced Mastery](#module-4-advanced-mastery)
  - 4.1 Multi-Account Governance (Organizations, SCPs, Control Tower)
  - 4.2 Zero-Key Federation (GitHub Actions OIDC → AWS STS)
  - 4.3 Kubernetes on AWS (Amazon EKS)
  - 4.4 Private Connectivity (VPC Endpoints, PrivateLink, Transit Gateway)
  - 4.5 Multi-Region High Availability & Disaster Recovery
  - 4.6 Observability (CloudWatch, X-Ray, CloudTrail)
  - 4.7 Security Hardening & FinOps Cost Optimization
- [Module 5: 3 Progressive Hands-On Labs / Mini-Projects](#module-5-3-progressive-hands-on-labs--mini-projects)
- [Module 6: 10 Practice Exercises WITH Complete Solutions](#module-6-10-practice-exercises-with-complete-solutions)
- [Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist](#module-7-common-beginner-mistakes--self-assessment-mastery-checklist)

---

## Module 1: Absolute Beginner

### 1.1 Cloud Fundamentals & The Shared Responsibility Model

Think of **cloud computing** like **electricity from the power grid** instead of buying a diesel generator. You do not pour concrete, buy land, or hire electricians to maintain transformers—you plug in, flip a switch, and pay only for the kilowatt-hours you use.

In AWS, security works as a partnership called the **Shared Responsibility Model**:
- **AWS is responsible for security *OF* the cloud:** physical data centers, locked doors, fiber cables, hypervisors, power, cooling, and managed hardware.
- **You are responsible for security *IN* the cloud:** your IAM permissions, network firewall rules, encryption choices, operating system patches (on EC2), application code, and customer data.

```text
+-------------------------------------------------------------------+
|  YOUR RESPONSIBILITY ("Security IN the Cloud")                    |
|  - Customer Data, Classification & Backups                        |
|  - IAM Users, Roles, MFA & Least-Privilege Policies               |
|  - Application Code, Secrets & OS/Runtime Patching (on EC2)       |
|  - Security Groups, NACLs, VPC Subnets & Encryption Settings      |
+-------------------------------------------------------------------+
|  AWS RESPONSIBILITY ("Security OF the Cloud")                     |
|  - Compute, Storage, Database & Networking Software Layers        |
|  - Regions, Availability Zones, Edge Locations & Global Network   |
|  - Physical Security, Power, Cooling & Hardware Disposal          |
+-------------------------------------------------------------------+
```

> **Rule of thumb:** The more "managed" the service, the more AWS takes off your plate. On `EC2` you patch Linux yourself; on `Lambda` or `Fargate` AWS patches the underlying OS for you.

### 1.2 Regions, Availability Zones & Edge Locations

- **Region** (e.g., `us-east-1`, `eu-west-1`, `ap-south-1`): A physical geographic area containing multiple independent clusters of data centers. Pick a Region close to your users for low latency and compliant with data-residency laws.
- **Availability Zone (AZ)** (e.g., `us-east-1a`, `us-east-1b`, `us-east-1c`): One or more physically separated data centers inside a Region with independent power, cooling, and networking, connected by ultra-low-latency fiber (< 2 ms). **Always deploy critical workloads across at least 2 AZs.**
- **Edge Location / Point of Presence (PoP):** Over 450+ small caching locations worldwide used by `CloudFront` (CDN) and `Route 53` (DNS) to serve users from down the street instead of across an ocean.

```text
Region: us-east-1 (Northern Virginia)
+-------------------------------------------------------------------+
|  +------------------+   +------------------+   +---------------+  |
|  |   AZ: us-east-1a |   |   AZ: us-east-1b |   | AZ: us-east-1c|  |
|  |   (Power/Cooling)|<->|   (Power/Cooling)|<->| (Independent) |  |
|  +------------------+   +------------------+   +---------------+  |
+-------------------------------------------------------------------+
          ^                          ^
          |  Low-latency AWS Fiber   |
    [Edge Location - London]   [Edge Location - Mumbai]
```

### 1.3 Safe Account Setup & Billing Alerts

Before creating *any* cloud resource, lock the front door and set a smoke alarm for your wallet:

1. **Protect the Root User immediately:** The root email/password you signed up with has unlimited power (it can even close the account). Turn on **MFA** (authenticator app or hardware key) in *IAM → Security credentials*, and **never create access keys for the root user**.
2. **Create an IAM Admin user (or IAM Identity Center SSO user):** Do all daily work from this non-root identity.
3. **Turn on Billing Alerts** via AWS Budgets so you get an email before a mistake becomes an expensive bill.

```bash
# Example: Create a $20/month budget alert (run after configuring CLI in 1.4)
cat > budget.json <<'EOF'
{
  "BudgetName": "Learning-Monthly-20USD",
  "BudgetLimit": { "Amount": "20", "Unit": "USD" },
  "TimeUnit": "MONTHLY",
  "BudgetType": "COST"
}
EOF

cat > notifications.json <<'EOF'
[
  {
    "Notification": {
      "NotificationType": "ACTUAL",
      "ComparisonOperator": "GREATER_THAN",
      "Threshold": 80,
      "ThresholdType": "PERCENTAGE"
    },
    "Subscribers": [
      { "SubscriptionType": "EMAIL", "Address": "you@example.com" }
    ]
  }
]
EOF

ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
aws budgets create-budget \
  --account-id "$ACCOUNT_ID" \
  --budget file://budget.json \
  --notifications-with-subscribers file://notifications.json
```

### 1.4 Installing and Configuring the AWS CLI

The AWS Console is great for learning visually, while the **AWS CLI v2** lets you automate and reproduce every action cleanly.

```bash
# macOS (Homebrew)
brew install awscli jq

# Verify installation
aws --version

# Configure using IAM Identity Center (recommended SSO) OR a named dev profile
aws configure --profile learn-aws
# Prompts: Access Key ID, Secret Access Key, Default region (e.g. us-east-1), Output format (json)

# Set active profile for this terminal session
export AWS_PROFILE=learn-aws

# Confirm who you are authenticated as
aws sts get-caller-identity
```

Sample output:
```json
{
    "UserId": "AIDACKCEVSQ6C2EXAMPLE",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/dev-learner"
}
```

### 1.5 Your First Deployed Resource (Static Website on S3)

Let's deploy a real HTML page to Amazon S3 and inspect it. S3 bucket names are **globally unique** across all AWS accounts, so append a random suffix or your account ID.

```bash
export AWS_REGION=us-east-1
export BUCKET_NAME="my-first-site-$(aws sts get-caller-identity --query Account --output text)"

# 1. Create the bucket
aws s3 mb "s3://${BUCKET_NAME}" --region "$AWS_REGION"

# 2. Create a tiny webpage locally
cat > index.html <<'EOF'
<!doctype html>
<html lang="en">
  <head><meta charset="utf-8"><title>Hello AWS</title></head>
  <body style="font-family: sans-serif; padding: 3rem;">
    <h1>Hello from Amazon S3!</h1>
    <p>My first cloud resource is live.</p>
  </body>
</html>
EOF

# 3. Upload it to S3
aws s3 cp index.html "s3://${BUCKET_NAME}/index.html" --content-type "text/html"

# 4. List what's inside
aws s3 ls "s3://${BUCKET_NAME}/"

# 5. Clean up later when done (so you don't accumulate orphaned resources)
# aws s3 rb "s3://${BUCKET_NAME}" --force
```

> **Notice:** By default, S3 blocks ALL public access! Your file is safely private in the bucket. In Module 5 Lab 1, we will serve it over HTTPS to the world using **CloudFront + Origin Access Control (OAC)**—keeping the S3 bucket itself completely private.

---

## Module 2: Core Foundations

### 2.1 Identity & Access Management (IAM)

Think of **IAM** as the security desk and badge system of an office building:
- **User:** A permanent person/badge (use sparingly; prefer IAM Identity Center/SSO for humans).
- **Group:** A collection of users sharing permissions (e.g., `developers`, `readonly-auditors`).
- **Role:** A temporary badge *anyone or any service* can borrow for a short time (e.g., an EC2 server or Lambda function borrowing a role to read S3). **Roles have no long-lived passwords or access keys.**
- **Policy:** A JSON document stating *who* can perform *which actions* on *which resources* under *which conditions*.

#### How AWS Evaluates Every Request
1. **Default is implicit DENY.** Nothing is allowed unless explicitly permitted.
2. **Any explicit `Deny` ALWAYS wins**, even if ten other policies say `Allow`.
3. Otherwise, if at least one policy says `Allow`, the request succeeds.

#### Anatomy of an IAM Policy (Least Privilege)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOnlyReportsBucket",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::acme-reports-prod",
        "arn:aws:s3:::acme-reports-prod/*"
      ]
    },
    {
      "Sid": "DenyUnencryptedUploads",
      "Effect": "Deny",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::acme-reports-prod/*",
      "Condition": {
        "Bool": { "aws:SecureTransport": "false" }
      }
    }
  ]
}
```

> **Analogy:** Notice we listed BOTH the bucket ARN (`acme-reports-prod`) for `ListBucket` and the object ARN (`acme-reports-prod/*`) for `GetObject`. Forgetting the `/*` is one of the top beginner IAM mistakes!

### 2.2 Networking Basics: VPC, Subnets, Routes, Firewalls & NAT

A **VPC (Virtual Private Cloud)** is your own private, walled-off data center inside AWS. You control the IP range (CIDR block, like `10.0.0.0/16` giving 65,536 IPs), how you slice it into **subnets**, and how traffic enters or leaves.

```text
Internet
   |
[Internet Gateway (IGW)]
   |
=== VPC: 10.0.0.0/16 ===============================================
|  +---------------------------+    +---------------------------+  |
|  | Public Subnet (AZ-a)      |    | Public Subnet (AZ-b)      |  |
|  | 10.0.1.0/24               |    | 10.0.2.0/24               |  |
|  | [ALB]  [NAT Gateway]      |    | [ALB]                     |  |
|  | Route: 0.0.0.0/0 -> IGW   |    | Route: 0.0.0.0/0 -> IGW   |  |
|  +---------------------------+    +---------------------------+  |
|                 |                                                |
|  +---------------------------+    +---------------------------+  |
|  | Private Subnet (AZ-a)     |    | Private Subnet (AZ-b)     |  |
|  | 10.0.11.0/24              |    | 10.0.12.0/24              |  |
|  | [App Servers / ECS]       |    | [App Servers / RDS]       |  |
|  | Route: 0.0.0.0/0 -> NAT   |    | Route: 0.0.0.0/0 -> NAT   |  |
|  +---------------------------+    +---------------------------+  |
====================================================================
```

| Component | Plain-English Analogy | Key Fact |
|-----------|----------------------|----------|
| **Public Subnet** | Front lobby with street access | Has a route `0.0.0.0/0 → IGW`. Hosts ALBs, NAT Gateways. |
| **Private Subnet** | Back office / vault | No direct internet ingress. Hosts apps, databases. |
| **NAT Gateway** | One-way mailroom window | Lets private instances fetch OS updates outbound without letting hackers initiate inbound connections. |
| **Security Group (SG)** | Bodyguard at the server door | **Stateful** (if inbound allowed, return traffic automatically allowed). Allow-rules only. Attached to ENIs/instances. |
| **Network ACL (NACL)** | Gate at the subnet neighborhood | **Stateless** (must allow both inbound and outbound). Supports explicit `Deny`. |

```bash
# Quick inspection of your default VPC and subnets
aws ec2 describe-vpcs --filters Name=is-default,Values=true \
  --query "Vpcs[].{VpcId:VpcId,Cidr:CidrBlock}" --output table

aws ec2 describe-subnets \
  --query "Subnets[].{SubnetId:SubnetId,AZ:AvailabilityZone,Cidr:CidrBlock,Public:MapPublicIpOnLaunch}" \
  --output table
```

### 2.3 Compute: EC2 vs Lambda (and When to Use Each)

| Dimension | Amazon EC2 | AWS Lambda |
|-----------|------------|------------|
| **Analogy** | Renting your own apartment (you furnish & lock it) | Taking an Uber (pay per ride, no maintenance) |
| **Billing** | Per second while running (even when idle) | Per invocation + execution time (scales to $0) |
| **Scaling** | Minutes (via Auto Scaling Group) | Milliseconds (automatic concurrency) |
| **Max Runtime** | Unlimited | 15 minutes per invocation |
| **Best For** | Long-running servers, legacy apps, custom OS/GPUs | APIs, webhooks, cron jobs, event-driven glue |

#### Running a Simple Python Lambda via CLI
```python
# handler.py
import json

def lambda_handler(event, context):
    name = event.get("name", "Cloud Learner")
    return {
        "statusCode": 200,
        "body": json.dumps({"message": f"Hello, {name}! Welcome to AWS Lambda."})
    }
```

```bash
zip function.zip handler.py

# Create an execution role trust policy so Lambda can assume the role
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "lambda.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
EOF

aws iam create-role --role-name learn-lambda-role \
  --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name learn-lambda-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

ROLE_ARN=$(aws iam get-role --role-name learn-lambda-role --query 'Role.Arn' --output text)

# Wait ~10 seconds for IAM propagation, then create and invoke the function
aws lambda create-function \
  --function-name hello-learner \
  --runtime python3.12 \
  --role "$ROLE_ARN" \
  --handler handler.lambda_handler \
  --zip-file fileb://function.zip

aws lambda invoke \
  --function-name hello-learner \
  --payload '{"name":"Builder"}' \
  --cli-binary-format raw-in-base64-out \
  response.json && cat response.json
```

### 2.4 Object Storage: Amazon S3

**S3 (Simple Storage Service)** stores files ("objects") inside "buckets" with **11 nines (99.999999999%) durability**. It is an *object store*, not a POSIX file system—you overwrite objects via HTTP `PUT`/`GET` instead of editing bytes in place.

**Choosing the Right Storage Class:**
- `S3 Standard`: Frequently accessed data (websites, active app uploads).
- `S3 Intelligent-Tiering`: Unknown or changing access patterns (moves automatically).
- `S3 Standard-IA`: Accessed rarely, needs instant retrieval (monthly backups).
- `S3 Glacier Instant / Deep Archive`: Compliance archives held for years (cheapest per GB).

```bash
# Enable versioning (protects against accidental deletes/overwrites)
aws s3api put-bucket-versioning \
  --bucket "$BUCKET_NAME" \
  --versioning-configuration Status=Enabled

# Apply default SSE-S3 encryption and block all public access
aws s3api put-public-access-block \
  --bucket "$BUCKET_NAME" \
  --public-access-block-configuration \
    BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

---

## Module 3: Intermediate Builder Level

### 3.1 Managed Databases: RDS, Aurora & DynamoDB

| Service | Type | Best For | Key Feature |
|---------|------|----------|-------------|
| **Amazon RDS** | Managed Relational (Postgres, MySQL, etc.) | Classic SQL workloads, ACID joins | Automated backups, Multi-AZ failover |
| **Amazon Aurora** | Cloud-native Relational (Postgres/MySQL compatible) | High-throughput SaaS databases | Shared 6-copy storage across 3 AZs, fast read replicas |
| **Amazon DynamoDB** | Serverless NoSQL (Key-Value & Document) | Single-digit ms latency at huge scale | On-demand billing, DAX caching, Global Tables |

#### Example: PostgreSQL Schema on RDS/Aurora
```sql
CREATE TABLE orders (
    order_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id   UUID NOT NULL,
    status        TEXT NOT NULL CHECK (status IN ('PENDING','PAID','SHIPPED','CANCELLED')),
    total_cents   INTEGER NOT NULL CHECK (total_cents >= 0),
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_orders_customer_created ON orders (customer_id, created_at DESC);
```

#### Example: Create & Query a DynamoDB Table (CLI)
```bash
aws dynamodb create-table \
  --table-name LearningOrders \
  --attribute-definitions \
    AttributeName=CustomerId,AttributeType=S \
    AttributeName=OrderId,AttributeType=S \
  --key-schema \
    AttributeName=CustomerId,KeyType=HASH \
    AttributeName=OrderId,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST

aws dynamodb put-item \
  --table-name LearningOrders \
  --item '{"CustomerId":{"S":"cust-101"},"OrderId":{"S":"ord-001"},"Total":{"N":"4999"}}'

aws dynamodb query \
  --table-name LearningOrders \
  --key-condition-expression "CustomerId = :c" \
  --expression-attribute-values '{":c":{"S":"cust-101"}}'
```

### 3.2 Load Balancing & Auto Scaling (ALB + ASG)

Never give users the raw IP of one server—if it crashes, your site dies. Place an **Application Load Balancer (ALB)** in public subnets to route HTTP/HTTPS traffic by path (`/api/*`) or host (`admin.example.com`) to healthy instances inside an **Auto Scaling Group (ASG)** spanning private subnets in 2+ AZs.

- **Health checks:** If an instance fails `/health` three times, the ALB stops sending traffic and the ASG replaces it automatically.
- **Target Tracking Scaling:** Keep average CPU at 60% or ALB requests/target at 1,000—AWS adds/removes instances automatically.

### 3.3 Messaging & Event-Driven Systems (SQS, SNS, EventBridge)

Coupling services directly with synchronous HTTP calls makes failures cascade. Decouple them with messaging:
- **SQS (Queue — 1-to-1):** A buffer/to-do list. Producers drop jobs in; consumers pull at their own pace. Always configure a **Dead-Letter Queue (DLQ)** to catch poison messages after 3–5 failed retries.
- **SNS (Pub/Sub — 1-to-Many):** A megaphone. One event fans out simultaneously to email, SMS, SQS queues, and Lambda.
- **EventBridge (Event Bus):** Smart air-traffic control. Routes JSON events by content rules across your own apps, AWS services, and SaaS partners.

```text
[Order API] ---> [SNS Topic: order-created]
                    |---> [SQS: Billing Queue]  ---> [Billing Worker]
                    |---> [SQS: Email Queue]    ---> [Email Worker]
                    |---> [SQS: Analytics Queue]---> [Data Pipeline]
```

```bash
# Create a DLQ and a main SQS queue wired together
aws sqs create-queue --queue-name orders-dlq
DLQ_ARN=$(aws sqs get-queue-attributes \
  --queue-url "$(aws sqs get-queue-url --queue-name orders-dlq --query QueueUrl --output text)" \
  --attribute-names QueueArn --query Attributes.QueueArn --output text)

aws sqs create-queue \
  --queue-name orders-main \
  --attributes "{\"RedrivePolicy\":\"{\\\"deadLetterTargetArn\\\":\\\"${DLQ_ARN}\\\",\\\"maxReceiveCount\\\":\\\"3\\\"}\"}"
```

### 3.4 Secrets & Encryption (Secrets Manager, SSM Parameter Store, KMS)

**Rule:** Never commit database passwords, API keys, or JWT secrets to Git or hardcode them in Lambda code.
- **SSM Parameter Store:** Great for non-sensitive config (`/app/prod/page_size`) and cheap encrypted strings (`SecureString`).
- **AWS Secrets Manager:** Built for rotating credentials (RDS passwords, OAuth keys) with automatic rotation Lambdas.
- **AWS KMS (Key Management Service):** Manages the cryptographic keys (CMKs) that encrypt S3, EBS, RDS, SQS, and Secrets Manager.

```bash
aws secretsmanager create-secret \
  --name "prod/app/db-password" \
  --description "Production RDS app user password" \
  --secret-string '{"username":"appuser","password":"CHANGE_ME_STRONG_PASSWORD"}'
```

### 3.5 Infrastructure as Code with Terraform

Clicking in the Console does not scale or leave a reviewable history. **Terraform** lets you declare your cloud in HCL files, preview changes with `terraform plan`, and apply them cleanly.

```hcl
# main.tf
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.50" }
  }
  backend "s3" {
    bucket         = "acme-tfstate-prod"
    key            = "app/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "acme-tfstate-locks"
    encrypt        = true
  }
}

provider "aws" {
  region = var.aws_region
  default_tags {
    tags = { ManagedBy = "Terraform", Environment = var.env }
  }
}

variable "aws_region" { default = "us-east-1" }
variable "env"        { default = "dev" }

resource "aws_s3_bucket" "artifacts" {
  bucket = "acme-artifacts-${var.env}-${data.aws_caller_identity.current.account_id}"
}

resource "aws_s3_bucket_public_access_block" "artifacts" {
  bucket                  = aws_s3_bucket.artifacts.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

data "aws_caller_identity" "current" {}

output "bucket_name" { value = aws_s3_bucket.artifacts.bucket }
```

### 3.6 CI/CD Pipelines with GitHub Actions

```yaml
# .github/workflows/deploy-terraform.yml
name: Deploy AWS Infrastructure
on:
  push:
    branches: [main]
  pull_request:

permissions:
  id-token: write   # Needed for OIDC federation (Module 4.2)
  contents: read

jobs:
  terraform:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_DEPLOY_ROLE_ARN }}
          aws-region: us-east-1
      - run: terraform init
      - run: terraform plan -no-color
      - if: github.ref == 'refs/heads/main' && github.event_name == 'push'
        run: terraform apply -auto-approve -no-color
```

---

## Module 4: Advanced Mastery

### 4.1 Multi-Account Governance (Organizations, SCPs, Control Tower)

Never put `dev`, `staging`, `prod`, and security audit logs in one AWS account. If a developer accidentally runs a destructive script or an access key leaks in `dev`, a single-account blast radius can wipe out production.

Use **AWS Organizations** with separate accounts grouped into **Organizational Units (OUs)**:
- `Management` account (billing & org setup only — zero apps)
- `Security` OU (`Log Archive`, `Security Tooling`)
- `Workloads` OU (`dev`, `staging`, `prod`)
- `Sandbox` OU (isolated experiments with strict budgets)

Attach **Service Control Policies (SCPs)** to OUs as *guardrails*—they set the *maximum* allowed permissions (even an account's `AdministratorAccess` cannot override an SCP `Deny`).

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyNonApprovedRegions",
      "Effect": "Deny",
      "NotAction": ["iam:*", "organizations:*", "route53:*", "cloudfront:*", "sts:*", "support:*"],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": ["us-east-1", "eu-west-1"]
        }
      }
    },
    {
      "Sid": "DenyDisablingCloudTrail",
      "Effect": "Deny",
      "Action": ["cloudtrail:StopLogging", "cloudtrail:DeleteTrail"],
      "Resource": "*"
    }
  ]
}
```

> **Tip:** **AWS Control Tower** automates creating this Landing Zone, OUs, SSO via IAM Identity Center, centralized CloudTrail logging, and pre-built guardrails in under an hour.

### 4.2 Zero-Key Federation (GitHub Actions OIDC → AWS STS)

Stop storing long-lived `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in GitHub Secrets! Instead, let GitHub prove its identity using a short-lived **OIDC token** exchanged with **AWS STS** for temporary credentials that expire in 1 hour.

```text
[GitHub Actions Job]
   |-- 1. Requests signed OIDC JWT from GitHub
   |-- 2. Calls sts:AssumeRoleWithWebIdentity
   v
[AWS IAM OIDC Provider] -- validates repo/branch claim --> [Temporary STS Token (1 hr)]
```

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:my-org/my-repo:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

### 4.3 Kubernetes on AWS (Amazon EKS)

**Amazon EKS** runs the Kubernetes control plane for you across 3 AZs. Pair it with **Managed Node Groups** or **AWS Fargate** (serverless pods) and **IRSA / EKS Pod Identity** so each pod gets its own least-privilege IAM role.

```yaml
# k8s-app.yaml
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
      serviceAccountName: orders-api-sa
      containers:
        - name: api
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/orders-api:v1.0.0
          ports: [{ containerPort: 8080 }]
          resources:
            requests: { cpu: "100m", memory: "128Mi" }
            limits:   { cpu: "500m", memory: "512Mi" }
          readinessProbe:
            httpGet: { path: /health, port: 8080 }
            initialDelaySeconds: 5
            periodSeconds: 10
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

### 4.4 Private Connectivity (VPC Endpoints, PrivateLink, Transit Gateway)

By default, a private EC2 instance calling S3 or DynamoDB routes through your NAT Gateway (costing per-GB data processing fees).
- **Gateway VPC Endpoint (Free!):** Adds a route straight to `S3` or `DynamoDB` over the AWS backbone—no NAT fees, no internet exposure.
- **Interface VPC Endpoint / AWS PrivateLink:** Creates a private ENI inside your subnet for services like `Secrets Manager`, `SQS`, `ECR`, or partner SaaS APIs.
- **AWS Transit Gateway (TGW):** A central cloud router (hub-and-spoke) connecting dozens/hundreds of VPCs and on-prem VPN/Direct Connect links without messy full-mesh peering.

### 4.5 Multi-Region High Availability & Disaster Recovery

Two metrics drive every DR design:
- **RTO (Recovery Time Objective):** Maximum acceptable *downtime* after an outage.
- **RPO (Recovery Point Objective):** Maximum acceptable *data loss* (time window).

| Strategy | Cost | RTO / RPO | How It Works |
|----------|------|-----------|--------------|
| **Backup & Restore** | $ | Hours / Hours | Scheduled snapshots copied cross-region; rebuild on disaster |
| **Pilot Light** | $$ | 10–30 min / Minutes | Core DB replicated live cross-region; app tier scaled from 0 on failover |
| **Warm Standby** | $$$ | Minutes / Seconds | Scaled-down copy of full stack always running in DR region |
| **Active-Active** | $$$$ | Near-zero / Near-zero | Both regions serve live traffic via Route 53 latency/health routing |

### 4.6 Observability (CloudWatch, X-Ray, CloudTrail)

The three pillars of observability + audit on AWS:
1. **Metrics & Alarms (`CloudWatch`):** CPU, p95 latency, 5xx error rates, SQS queue depth (`ApproximateAgeOfOldestMessage`).
2. **Logs (`CloudWatch Logs`):** Structured JSON logs with retention policies (never leave logs at "Never expire"!).
3. **Distributed Traces (`AWS X-Ray` / OpenTelemetry):** Follow a single user request across ALB → Lambda → SQS → DynamoDB to find slow hops.
4. **API Audit (`AWS CloudTrail`):** Records *who* called *which AWS API*, *from which IP*, and *when*—essential for security forensics.

### 4.7 Security Hardening & FinOps Cost Optimization

**Security Checklist:**
- Turn on **GuardDuty** (threat detection), **Security Hub** (posture aggregation), and **IAM Access Analyzer** (flags unintended public/cross-account shares).
- Enforce **IMDSv2** on EC2 (`HttpTokens=required`) to block SSRF credential theft.
- Encrypt S3, EBS, RDS, and SQS at rest with KMS; enforce TLS 1.2+ in transit.

**FinOps Quick Wins:**
- Buy **Savings Plans / Reserved Instances** for steady baseline compute (up to 40–72% savings).
- Use **EC2 Spot Instances** for fault-tolerant batch jobs and CI runners (up to 90% off).
- Migrate compatible workloads to **AWS Graviton (ARM64)** for better price-performance.
- Delete unattached EBS volumes, idle Elastic IPs, and oversized NAT Gateways (add S3/DynamoDB Gateway Endpoints first!).

---

## Module 5: 3 Progressive Hands-On Labs / Mini-Projects

### Lab 1 (Beginner): Private S3 Static Site + CloudFront HTTPS + Budget Alert

**Goal:** Host a fast, HTTPS-encrypted website worldwide while keeping the S3 bucket **100% private**.

```text
User (HTTPS) --> [CloudFront Edge + OAC] -- signed request --> [Private S3 Bucket]
```

**Steps:**
1. Create a private bucket with Block Public Access enabled (from Module 1.5).
2. Create an Origin Access Control (OAC) in CloudFront and attach it to your distribution pointing at the S3 REST endpoint (NOT the S3 website endpoint).
3. Apply this bucket policy allowing **only your CloudFront distribution** to read objects:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontOACOnly",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-first-site-123456789012/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::123456789012:distribution/EDFDVBD6EXAMPLE"
        }
      }
    }
  ]
}
```
4. Set `DefaultRootObject` to `index.html`, open the `*.cloudfront.net` URL, and verify the S3 direct URL returns `403 AccessDenied`.

### Lab 2 (Intermediate): Event-Driven File Upload Pipeline (S3 → SQS → Lambda → DynamoDB)

**Goal:** When a JSON receipt is uploaded to S3, queue it in SQS, process it in Lambda, and record metadata in DynamoDB with zero servers.

```python
# processor.py — Lambda triggered by SQS
import json, os, urllib.parse, boto3
from datetime import datetime, timezone

ddb = boto3.resource("dynamodb")
table = ddb.Table(os.environ["TABLE_NAME"])

def lambda_handler(event, context):
    for record in event["Records"]:
        s3_event = json.loads(record["body"])
        for s3_rec in s3_event.get("Records", []):
            bucket = s3_rec["s3"]["bucket"]["name"]
            key = urllib.parse.unquote_plus(s3_rec["s3"]["object"]["key"])
            size = s3_rec["s3"]["object"].get("size", 0)
            table.put_item(Item={
                "PK": f"FILE#{key}",
                "Bucket": bucket,
                "SizeBytes": size,
                "ProcessedAt": datetime.now(timezone.utc).isoformat()
            })
    return {"status": "ok"}
```

**Verification:**
```bash
echo '{"item":"laptop","amount":1200}' > receipt.json
aws s3 cp receipt.json "s3://${UPLOAD_BUCKET}/receipts/receipt-001.json"
sleep 5
aws dynamodb scan --table-name ProcessedFiles --output table
```

### Lab 3 (Advanced): Production 3-Tier VPC Blueprint (Terraform HCL)

**Goal:** Provision a clean 2-AZ VPC with public/private subnets, IGW, NAT Gateway, and isolated RDS PostgreSQL security groups.

```hcl
# network.tf
variable "azs" { default = ["us-east-1a", "us-east-1b"] }

resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags = { Name = "prod-vpc" }
}

resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id
}

resource "aws_subnet" "public" {
  count                   = 2
  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet("10.0.0.0/16", 8, count.index + 1)
  availability_zone       = var.azs[count.index]
  map_public_ip_on_launch = true
  tags = { Name = "public-${var.azs[count.index]}" }
}

resource "aws_subnet" "private" {
  count             = 2
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet("10.0.0.0/16", 8, count.index + 11)
  availability_zone = var.azs[count.index]
  tags = { Name = "private-${var.azs[count.index]}" }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }
}

resource "aws_route_table_association" "public" {
  count          = 2
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

# Security Group Chaining: DB only accepts 5432 from App SG (no CIDR hardcoding!)
resource "aws_security_group" "alb" {
  name   = "alb-sg"
  vpc_id = aws_vpc.main.id
  ingress { from_port = 443; to_port = 443; protocol = "tcp"; cidr_blocks = ["0.0.0.0/0"] }
  egress  { from_port = 0; to_port = 0; protocol = "-1"; cidr_blocks = ["0.0.0.0/0"] }
}

resource "aws_security_group" "app" {
  name   = "app-sg"
  vpc_id = aws_vpc.main.id
  ingress { from_port = 8080; to_port = 8080; protocol = "tcp"; security_groups = [aws_security_group.alb.id] }
  egress  { from_port = 0; to_port = 0; protocol = "-1"; cidr_blocks = ["0.0.0.0/0"] }
}

resource "aws_security_group" "db" {
  name   = "db-sg"
  vpc_id = aws_vpc.main.id
  ingress { from_port = 5432; to_port = 5432; protocol = "tcp"; security_groups = [aws_security_group.app.id] }
}
```

**Verify with:** `terraform init && terraform validate && terraform plan`

---

## Module 6: 10 Practice Exercises WITH Complete Solutions

### Exercise 1 (Beginner): Check Your Caller Identity & Default Region
**Task:** Print only your 12-digit AWS account ID and current default CLI region in one command.
**Solution:**
```bash
echo "Account: $(aws sts get-caller-identity --query Account --output text) | Region: $(aws configure get region)"
```

### Exercise 2 (Beginner): Enforce S3 Lifecycle Cost Savings
**Task:** Write an S3 lifecycle rule that moves objects under `logs/` to `STANDARD_IA` after 30 days and expires them after 365 days.
**Solution:**
```bash
cat > lifecycle.json <<'EOF'
{
  "Rules": [{
    "ID": "ArchiveAndExpireLogs",
    "Status": "Enabled",
    "Filter": { "Prefix": "logs/" },
    "Transitions": [{ "Days": 30, "StorageClass": "STANDARD_IA" }],
    "Expiration": { "Days": 365 }
  }]
}
EOF
aws s3api put-bucket-lifecycle-configuration --bucket "$BUCKET_NAME" --lifecycle-configuration file://lifecycle.json
```

### Exercise 3 (Beginner): Create a Read-Only IAM Policy for One Prefix
**Task:** Allow `s3:ListBucket` and `s3:GetObject` only for `team-a/*` inside bucket `company-data`.
**Solution:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::company-data",
      "Condition": { "StringLike": { "s3:prefix": ["team-a/*"] } }
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::company-data/team-a/*"
    }
  ]
}
```

### Exercise 4 (Intermediate): Debug a Private Subnet Timeout
**Task:** An EC2 instance in a private subnet can talk to RDS in the same VPC, but `curl https://pypi.org` hangs. Name two things to check and the fix.
**Solution:**
1. Verify the private subnet's route table has `0.0.0.0/0` pointing to a **NAT Gateway** located in a **public subnet** (with its own `0.0.0.0/0 → IGW`).
2. Verify the instance's Security Group allows outbound TCP `443` and the NACL allows ephemeral return ports (`1024–65535`).

### Exercise 5 (Intermediate): Enable RDS Multi-AZ Failover via CLI
**Task:** Modify an existing RDS instance `app-db` to enable Multi-AZ high availability.
**Solution:**
```bash
aws rds modify-db-instance --db-instance-identifier app-db --multi-az --apply-immediately
```

### Exercise 6 (Intermediate): Add an SQS Alarm for Stuck Messages
**Task:** Create a CloudWatch alarm if `orders-dlq` has 1 or more visible messages.
**Solution:**
```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-dlq-non-empty \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=orders-dlq \
  --statistic Sum --period 300 --evaluation-periods 1 \
  --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold
```

### Exercise 7 (Intermediate): Terraform S3 Versioning & Encryption
**Task:** Add server-side encryption (AES256) and versioning to an `aws_s3_bucket.data` resource.
**Solution:**
```hcl
resource "aws_s3_bucket_versioning" "data" {
  bucket = aws_s3_bucket.data.id
  versioning_configuration { status = "Enabled" }
}
resource "aws_s3_bucket_server_side_encryption_configuration" "data" {
  bucket = aws_s3_bucket.data.id
  rule {
    apply_server_side_encryption_by_default { sse_algorithm = "AES256" }
  }
}
```

### Exercise 8 (Advanced): Zero-NAT-Fee S3 Access from Private Subnets
**Task:** Stop paying NAT Gateway data-processing charges when EC2 workers read 5 TB/month from S3 in the same region.
**Solution:** Create a **Gateway VPC Endpoint** for S3 and associate it with your private route tables:
```bash
aws ec2 create-vpc-endpoint \
  --vpc-id "$VPC_ID" \
  --service-name "com.amazonaws.us-east-1.s3" \
  --route-table-ids "$PRIVATE_RT_ID"
```

### Exercise 9 (Advanced): Enforce IMDSv2 on a Launch Template
**Task:** Prevent SSRF attacks from reading EC2 role credentials by requiring IMDSv2 session tokens.
**Solution:**
```hcl
metadata_options {
  http_endpoint               = "enabled"
  http_tokens                 = "required"
  http_put_response_hop_limit = 1
}
```

### Exercise 10 (Advanced): Design a Safe Multi-Region Read-Heavy App
**Task:** Global users in EU and US read product catalogs heavily and write orders rarely. Pick the architecture.
**Solution:**
- **Frontend/Assets:** `CloudFront` + private `S3` with Cross-Region Replication.
- **Routing:** `Route 53` latency-based routing with health checks.
- **Catalog Reads:** `DynamoDB Global Tables` (active-active multi-region single-digit ms reads) or `Aurora Global Database` (local read replicas).
- **Order Writes:** Route writes to the primary region's API/queue, or use DynamoDB conditional writes with idempotency keys.

---

## Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist

### Top 10 Common Beginner Mistakes
| Mistake | Why It Hurts | Do This Instead |
|---------|-------------|-----------------|
| Using the Root user daily | One leak = total account takeover | Enable Root MFA, lock it away, use IAM Identity Center/SSO |
| Hardcoding access keys in Git | Bots scan GitHub and mine crypto in minutes | Use IAM Roles and GitHub Actions OIDC |
| Opening `0.0.0.0/0` on SSH (`22`) or Postgres (`5432`) | Constant brute-force attacks & breaches | Use AWS Systems Manager Session Manager & SG chaining |
| Putting RDS in a public subnet | Direct internet exposure to database | Always place DBs in private subnets |
| Ignoring billing alerts | Forgotten NAT/EKS/RDS clusters rack up surprise bills | Set an AWS Budget alert on Day 1 + tag resources |
| Attaching `AdministratorAccess` to Lambda/EC2 | Any code bug becomes an account-wide breach | Scope IAM policies to exact actions + ARNs |
| Forgetting `/*` on S3 object IAM ARNs | `s3:GetObject` silently fails with `AccessDenied` | Put bucket ARN for `ListBucket`, `bucket/*` for objects |
| Single-AZ deployments for production | One AZ power event = complete outage | Spread ALB, ASG/ECS, and RDS across 2+ AZs |
| Leaving CloudWatch Logs at "Never expire" | Quietly balloons storage costs forever | Set 14–90 day retention policies |
| Clicking in Console without IaC | Configuration drift, impossible to recreate cleanly | Manage environments with Terraform + PR reviews |

### Self-Assessment Mastery Checklist
**Beginner**
- [ ] I can explain the Shared Responsibility Model, Regions, AZs, and Edge Locations.
- [ ] My root account has MFA enabled and zero access keys.
- [ ] I have an active AWS Budget email alert and working `aws` CLI profile.
- [ ] I deployed and cleaned up a private S3 bucket via CLI.

**Intermediate**
- [ ] I can draw and explain a VPC with public/private subnets, IGW, NAT, SGs, and NACLs.
- [ ] I know when to pick EC2 vs Lambda, and RDS/Aurora vs DynamoDB.
- [ ] I built an event-driven flow with SQS + DLQ + Lambda + DynamoDB.
- [ ] I can write a Terraform config with remote S3 state and deploy via GitHub Actions.

**Advanced / Mastery**
- [ ] I can design a multi-account AWS Organizations landing zone with SCP guardrails.
- [ ] My CI/CD uses OIDC federation with zero long-lived AWS keys.
- [ ] I can deploy workloads to EKS with probes, resource limits, and pod IAM roles.
- [ ] I can eliminate NAT charges with VPC Endpoints and choose RTO/RPO-aligned DR strategies.
- [ ] I can correlate metrics, logs, traces, and CloudTrail audits to debug production incidents.

> **Next Step:** Keep building! Pair this textbook with the **AWS Well-Architected Framework** whitepapers and your `11_AWS_Interview_Notes.md` Q&A bank when you are ready to test your knowledge under pressure.
