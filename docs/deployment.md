# QuickBite AWS Deployment Guide

End-to-end guide to deploy the QuickBite backend on AWS using **Amazon ECS Express Mode (Fargate, `arm64`)**, **RDS PostgreSQL/PostGIS**, **ElastiCache Valkey / Redis**, **Amazon MSK (IAM auth)**, **S3**, **ECR**, **SSM Parameter Store**, and **GitHub Actions (OIDC)**.

> **Values used in this guide** — replace if yours differ:
> | Item | Value |
> | :--- | :--- |
> | AWS account | `262007030965` |
> | Region | `ap-south-1` (Mumbai) |
> | ECR repository | `quickbite/backend` |
> | ECS cluster / service | `default` / `quickbite-backend` |
> | Task size / CPU architecture | `1 vCPU / 2 GB RAM` / `arm64` (Graviton) |
> | Container port / health path | `8080` / `/actuator/health` |
> | Custom domain | `https://quick-bite.click` (Route 53 + ACM) |
> | SSM prefix | `/quickbite/prod/` |
> | GitHub repo | `eshant52/quickbite-backend` |

---

## 1. Target Architecture

```mermaid
flowchart LR
    GH["GitHub Actions (OIDC)"] -->|push image| ECR["ECR quickbite/backend"]
    GH -->|update service| ECS
    User["Clients / Razorpay webhooks"] --> DNS["Route 53 + ACM (quick-bite.click)"]
    DNS --> ALB["ALB (created by Express Mode)"]
    ALB --> ECS["ECS Fargate arm64 (1 vCPU / 2 GB) - quickbite-backend :8080"]
    ECR -.pull.-> ECS
    SSM["SSM Parameter Store (secrets)"] -.inject.-> ECS
    ECS --> RDS[("RDS PostgreSQL 18.1 + PostGIS :5432")]
    ECS --> REDIS[("ElastiCache Valkey 9.1 :6379 TLS")]
    ECS --> MSK[("MSK Kafka :9098 IAM/TLS")]
    ECS --> S3[("S3 uploads (presigned URLs)")]
    ECS --> EXT["Razorpay / Mapbox (HTTPS egress)"]
```

Deployment order matters — follow the sections in sequence:
**Network → Data tier → Secrets → ECR → IAM → ECS service → CI/CD → Verify.**

---

## 2. Prerequisites

- AWS account with admin access (for initial setup), AWS CLI v2 configured: `aws configure` (region `ap-south-1`).
- `openssl` (JWT key generation), `docker` (optional local image test).
- Razorpay **live** keys + webhook secret, Mapbox access token.
- Application behaviour you must respect (all verified in the codebase):
  - Production **must** set `SPRING_PROFILES_ACTIVE=prod`; otherwise Spring defaults to `dev,razorpay` and tries `localhost` (`application.properties`: `spring.profiles.default=dev,razorpay`).
  - Schema is managed by Flyway (`V1`–`V35`); Hibernate is `ddl-auto=validate`. `V1` runs `CREATE EXTENSION postgis`, so the DB user must be able to create extensions (RDS master user can).
  - `RedissonConfig` uses `useSingleServer()` → ElastiCache must be **Cluster Mode Disabled**.
  - Prod Kafka uses `AWS_MSK_IAM` on port `9098`, `replication-factor=2`, `partitions=1`.

---

## 3. Step 1 — Network (VPC & Security Groups)

Use the default VPC for the simplest setup, or create `quickbite-vpc` (`vpc-01dbdd1670364850d`, `10.0.0.0/16`, DNS hostnames enabled) with **2 AZs** (`ap-south-1a`, `ap-south-1b`). RDS subnet groups and MSK need subnets in at least 2 AZs.

**Important:** RDS, ElastiCache, MSK and the ECS service **must be in the same VPC**.

Create and wire these Security Groups (SG chaining — never open data stores to `0.0.0.0/0`):

| SG | Inbound | Notes |
| :--- | :--- | :--- |
| `ecs-express-gateway-alb-sg-7cd10be0-9785-7558-f7b3-cfc2840fc2e6` | `80`, `443` from `0.0.0.0/0` | Created automatically by Express Mode for the shared ALB |
| `quickbite-sg-ecs` | `8080` from `ecs-express-gateway-alb-sg-7cd10be0-9785-7558-f7b3-cfc2840fc2e6` | Express Mode task security group; add as the *source* in the RDS, ElastiCache, and MSK rules below |
| `default-quickbite-backend-vpc-01dbdd1670364850d` | None (outbound all traffic) | Auto-created ENI security group by Express Mode |
| `quickbite-sg-rds` | `5432` from `quickbite-sg-ecs`; self-referencing `5432` from `quickbite-sg-rds` | Self-referencing rule enables temporary AWS CloudShell VPC `psql` access when attached |
| `quickbite-sg-redis` | `6379` from `quickbite-sg-ecs` | Note: if accidentally attached to MSK too, keep `9098` + self-referencing all traffic there since MSK SGs cannot be swapped post-creation |
| `quickbite-sg-msk` | `9098` from `quickbite-sg-ecs`; all traffic from `quickbite-sg-msk` (self) | `9098` = SASL/IAM over TLS |

ECS tasks need outbound `443` to reach ECR, SSM, S3, CloudWatch, Razorpay and Mapbox. If tasks run in **public subnets with a public IP**, no NAT Gateway is needed (cheaper). If you put tasks in private subnets you need a NAT Gateway or VPC endpoints.

---

## 4. Step 2 — Data & Messaging Tier

### 4.1 RDS PostgreSQL (with PostGIS)
1. RDS → **Create database** → **PostgreSQL 18.1** (or current major supported by RDS), Template **Free tier / Dev-Test**.
2. Instance: `db.t4g.micro` (Graviton), Single-AZ, **20 GB gp3**.
3. Credentials: master username/password → these become `DB_USERNAME` / `DB_PASSWORD`.
4. Connectivity: your VPC, **Public access = No**, SG = `quickbite-sg-rds`.
5. Additional configuration → **Initial database name = `quickbite`**.
6. After creation, copy the endpoint and set:
   ```
   DATABASE_URL=jdbc:postgresql://<rds-endpoint>:5432/quickbite?sslmode=require
   ```
   Pool is `hikari.maximum-pool-size=20` in `application-prod.properties`; make sure your instance's `max_connections` comfortably exceeds `20 × number_of_tasks`.

> **If you forgot to set the Initial database name (`FATAL: database "quickbite" does not exist`):**
> You can either point `DATABASE_URL` to `/postgres?sslmode=require` (no migrations hardcode `quickbite`), **or** create the `quickbite` database using an **AWS CloudShell VPC environment** (no bastion EC2 needed):
> 1. In **AWS CloudShell** (`ap-south-1`), choose **Actions → Create VPC environment** (`quickbite-vpc`, a VPC subnet, and a security group).
> 2. **Allow CloudShell through `quickbite-sg-rds`:** Because `quickbite-sg-rds` initially only allows `quickbite-sg-ecs`, `psql` from CloudShell will time out unless `quickbite-sg-rds` allows inbound port `5432` from CloudShell's SG — either attach `quickbite-sg-rds` to the CloudShell VPC environment with its **self-referencing inbound rule** (`PostgreSQL 5432`, source = `quickbite-sg-rds`), or temporarily allow CloudShell's SG / VPC CIDR (`10.0.0.0/16`). Remove any temporary CIDR rule afterward.
> 3. Create the database:
>    ```bash
>    PGSSLMODE=require psql -h <rds-endpoint> -U <db-username> -d postgres -c "CREATE DATABASE quickbite;"
>    ```
> 4. **PostGIS:** No manual activation is required — Flyway's `V1__enable_postgis_extension.sql` runs `CREATE EXTENSION IF NOT EXISTS "postgis";` automatically on startup. (To verify manually: run with `-d quickbite -c 'CREATE EXTENSION IF NOT EXISTS "postgis"; SELECT PostGIS_Version();'`.)

### 4.2 ElastiCache (Valkey / Redis OSS)
1. Create a **node-based** cluster using **Valkey 9.1** (or compatible Redis OSS engine), **Cluster Mode = Disabled**, 1 node, `cache.t4g.micro` (or `cache.t3.micro`), SG = `quickbite-sg-redis`, **IPv4** network type, and **private subnets only** (matching your IPv4-only VPC).
2. Enable **Encryption in transit** (TLS) and authentication (user/password or RBAC).
3. Set: `REDIS_HOST=<primary-endpoint>` (**hostname only — do NOT append `:6379`** because `RedissonConfig` constructs `rediss://${REDIS_HOST}:${REDIS_PORT}`, so including `:6379` in `REDIS_HOST` causes `MalformedURLException`), `REDIS_PORT=6379`, `REDIS_USERNAME=default` (or your RBAC user), `REDIS_PASSWORD=<secret>`, `REDIS_SSL=true`.
4. The user must be allowed the commands QuickBite uses (Redisson Lua scripts, `BLPOP`, `GEOADD`/`GEOSEARCH`, pub/sub). Avoid a restrictive ACL that blocks these.

### 4.3 Amazon MSK (Provisioned)
1. Create a **Provisioned** cluster using **Kafka 3.x (ZooKeeper mode)** (AWS disables `kafka.t3.small` under KRaft/4.x): **2 brokers**, `kafka.t3.small`, 2 GB storage per broker, subnets in 2 AZs, SG = `quickbite-sg-msk`.
   > **Important:** AWS MSK does **not** allow swapping or removing Security Groups after cluster creation. Double-check that `quickbite-sg-msk` (not `quickbite-sg-redis` or the default SG) is selected before clicking **Create cluster**.
2. Create and attach a custom MSK configuration (`quickbite-msk-config`) with:
   - `auto.create.topics.enable=true`
   - `default.replication.factor=2`
   - `min.insync.replicas=1`
   - `num.partitions=1`
3. Access control: enable **IAM role-based authentication**; encryption in transit **TLS**.
4. After creation: Cluster → **View client information** → copy the **Private endpoint (SASL/IAM)** bootstrap string (port `9098`) → `KAFKA_SERVERS`.
5. Keep `KAFKA_REPLICATION_FACTOR=2` and `KAFKA_DEFAULT_PARTITIONS=1` (defaults in `application-prod.properties`; 2 brokers ⇒ RF ≤ 2).
5. Topics (`quickbite.order.events`, `quickbite.payment.events`, `quickbite.delivery.events`, `quickbite.cuisine.events`, three onboarding topics, plus `.DLT` variants) are created by the app at startup — the task role therefore needs `CreateTopic` (see §7.2).

### 4.4 S3 Uploads Bucket
1. Create `quickbite-uploads-<unique-suffix>` in `ap-south-1`; **Block all public access = ON**; default encryption SSE-S3.
2. CORS (browsers upload directly with presigned `PUT`, 10-minute expiry):
   ```json
   [{
     "AllowedOrigins": ["https://<your-frontend-domain>"],
     "AllowedMethods": ["PUT", "GET"],
     "AllowedHeaders": ["*"],
     "MaxAgeSeconds": 3000
   }]
   ```
3. Set `AWS_S3_BUCKET=<bucket-name>`.

---

## 5. Step 3 — Configuration & Secrets in SSM Parameter Store

Generate a **production-only** RSA key pair (never reuse local dev keys):

```bash
openssl genpkey -algorithm RSA -out private.pem -pkeyopt rsa_keygen_bits:2048
openssl rsa -pubout -in private.pem -out public.pem
```

Create `SecureString` parameters for sensitive credentials and `String` parameters for non-secret configuration (Standard tier is free):

```bash
P=/quickbite/prod

# Secrets (SecureString)
aws ssm put-parameter --name $P/DB_USERNAME              --type SecureString --value '<db-user>'
aws ssm put-parameter --name $P/DB_PASSWORD              --type SecureString --value '<db-pass>'
aws ssm put-parameter --name $P/REDIS_PASSWORD           --type SecureString --value '<redis-pass>'
aws ssm put-parameter --name $P/JWT_SECRET               --type SecureString --value file://private.pem
aws ssm put-parameter --name $P/JWT_PUBLIC_KEY           --type SecureString --value file://public.pem
aws ssm put-parameter --name $P/RAZORPAY_KEY_ID          --type SecureString --value '<rzp-key-id>'
aws ssm put-parameter --name $P/RAZORPAY_KEY_SECRET      --type SecureString --value '<rzp-key-secret>'
aws ssm put-parameter --name $P/RAZORPAY_WEBHOOK_SECRET  --type SecureString --value '<rzp-webhook-secret>'
aws ssm put-parameter --name $P/MAPBOX_ACCESS_TOKEN      --type SecureString --value '<mapbox-token>'
aws ssm put-parameter --name $P/ADMIN_BOOTSTRAP_PASSWORD --type SecureString --value '<strong-admin-pass>'

# Non-secret configuration (String — required, no prod defaults)
aws ssm put-parameter --name $P/SPRING_PROFILES_ACTIVE   --type String       --value 'prod'
aws ssm put-parameter --name $P/DATABASE_URL             --type String       --value 'jdbc:postgresql://<rds-endpoint>:5432/quickbite?sslmode=require'
aws ssm put-parameter --name $P/REDIS_HOST               --type String       --value '<elasticache-primary-hostname-without-port>'   # hostname only (no :6379)
aws ssm put-parameter --name $P/KAFKA_SERVERS            --type String       --value '<msk-bootstrap-9098>'
aws ssm put-parameter --name $P/AWS_S3_BUCKET            --type String       --value '<bucket-name>'

# Non-secret configuration (String — recommended, overrides dummy defaults)
aws ssm put-parameter --name $P/CORS_ALLOWED_ORIGINS     --type String       --value 'https://<your-frontend-domain>'
aws ssm put-parameter --name $P/ADMIN_BOOTSTRAP_EMAIL    --type String       --value '<admin-email>'
aws ssm put-parameter --name $P/REDIS_USERNAME           --type String       --value 'default'

# Optional overrides (already defaulted in application-prod.properties / application.properties)
# AWS_REGION=ap-south-1, REDIS_PORT=6379, REDIS_SSL=true,
# KAFKA_REPLICATION_FACTOR=2, KAFKA_DEFAULT_PARTITIONS=1,
# ADMIN_BOOTSTRAP_NAME='Super Admin', ADMIN_BOOTSTRAP_PHONE='+911234567890', ADMIN_BOOTSTRAP_ENABLED=true
```

`JwtConfig` accepts a raw multi-line PEM string in `JWT_SECRET` / `JWT_PUBLIC_KEY`, so the whole PEM (with headers) can be stored as-is.

> ⚠️ **Override the admin bootstrap defaults.** `application.properties` defaults to `super.admin@quickbite.com` / `Admin@123` with bootstrap enabled. Always set `ADMIN_BOOTSTRAP_EMAIL` and `ADMIN_BOOTSTRAP_PASSWORD` in production.

---

## 6. Step 4 — ECR Repository

1. ECR → **Create repository** (private) named `quickbite/backend`.
2. Add a **Lifecycle policy**: keep the last 3 images (stays inside the 500 MB free tier). `latest` plus the newest SHA tags are enough.
3. Image URI: `262007030965.dkr.ecr.ap-south-1.amazonaws.com/quickbite/backend:<tag>`.

The first ECS Express service creation needs an image to exist. Either let the first CI run push it (§9), or push once manually:

```bash
aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin 262007030965.dkr.ecr.ap-south-1.amazonaws.com
docker buildx build --platform linux/arm64 -t 262007030965.dkr.ecr.ap-south-1.amazonaws.com/quickbite/backend:latest --push .
```

---

## 7. Step 5 — IAM Roles

Four roles. Create them **before** the ECS service wizard (except the infrastructure role, which the wizard can create).

### 7.1 Task Execution Role — `ecsTaskExecutionRole`
Used by the ECS agent to pull from ECR, write logs, and inject secrets **before** your container starts.

- Trusted entity: `ecs-tasks.amazonaws.com`
- Managed policy: `AmazonECSTaskExecutionRolePolicy`
- Inline policy `quickbite-ssm-read`:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["ssm:GetParameters", "ssm:GetParameter", "kms:Decrypt"],
    "Resource": [
      "arn:aws:ssm:ap-south-1:262007030965:parameter/quickbite/prod/*"
    ]
  }]
}
```
`kms:Decrypt` is only needed if you encrypt with a customer-managed KMS key; the default `aws/ssm` key is covered by the SSM permission, so scope it to your key ARN if you use a CMK.

### 7.2 Task Role — `quickbiteEcsTaskRole`
Used by **your application code** at runtime (S3 presigned URLs, MSK IAM auth). Select this in the *Task role* field.

- Trusted entity: `ecs-tasks.amazonaws.com`
- Inline policy `quickbite-runtime`:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "S3Uploads",
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:GetObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::<YOUR_BUCKET>/*"
    },
    {
      "Sid": "MskCluster",
      "Effect": "Allow",
      "Action": [
        "kafka-cluster:Connect",
        "kafka-cluster:DescribeCluster",
        "kafka-cluster:WriteDataIdempotently"
      ],
      "Resource": "arn:aws:kafka:ap-south-1:262007030965:cluster/<MSK_CLUSTER_NAME>/*"
    },
    {
      "Sid": "MskTopics",
      "Effect": "Allow",
      "Action": [
        "kafka-cluster:CreateTopic",
        "kafka-cluster:DescribeTopic",
        "kafka-cluster:AlterTopic",
        "kafka-cluster:WriteData",
        "kafka-cluster:ReadData"
      ],
      "Resource": "arn:aws:kafka:ap-south-1:262007030965:topic/<MSK_CLUSTER_NAME>/*/quickbite.*"
    },
    {
      "Sid": "MskGroups",
      "Effect": "Allow",
      "Action": ["kafka-cluster:AlterGroup", "kafka-cluster:DescribeGroup"],
      "Resource": "arn:aws:kafka:ap-south-1:262007030965:group/<MSK_CLUSTER_NAME>/*/quickbite-*"
    }
  ]
}
```
The consumer groups include `quickbite-notification-group`, `quickbite-delivery-dispatch-group`, `quickbite-delivery-notification-group` (via `@KafkaListener(groupId = ...)`), and the fallback `quickbite-group` (`spring.kafka.consumer.group-id`), so the `quickbite-*` prefix is required to avoid `GroupAuthorizationException`. The `quickbite.*` topic pattern also covers the `.DLT` topics. `kafka-cluster:WriteDataIdempotently` is required because Kafka 3.x producers default to `enable.idempotence=true`.

> **MSK ARN naming gotcha:** MSK strips hyphens in broker DNS hostnames (e.g. `b-1.quickbitekafka...`), **but keeps hyphens in the Cluster/Topic/Group IAM ARN** (e.g. `quickbite-kafka/<cluster-uuid>`). Always copy the exact cluster name and UUID from the **MSK Cluster ARN**, not from the bootstrap endpoint string.

### 7.3 Infrastructure Role — `ecsInfrastructureRoleForExpressServices`
Used by ECS Express Mode to create/manage the ALB, target group, security groups and auto-scaling on your behalf.

- Easiest: choose **Create new role** in the wizard (AWS attaches the managed Express infrastructure policy).
- Trusted entity: `ecs.amazonaws.com`.

### 7.4 GitHub Actions Deploy Role — `quickbiteGithubDeployRole`
Lets the workflow authenticate with **OIDC** (no stored AWS keys).

1. IAM → Identity providers → **Add provider** → OpenID Connect: URL `https://token.actions.githubusercontent.com`, audience `sts.amazonaws.com` (skip if it already exists).
2. Trust policy:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::262007030965:oidc-provider/token.actions.githubusercontent.com" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:eshant52/quickbite-backend:environment:prod"
      }
    }
  }]
}
```
> Because `push-image` and `deploy` declare `environment: prod`, GitHub mints OIDC tokens with `sub: repo:eshant52/quickbite-backend:environment:prod` instead of `ref:refs/heads/main`. Restrict the `prod` environment's **Deployment branches** in GitHub to `main`.
3. Permissions policy:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "EcrLogin", "Effect": "Allow", "Action": "ecr:GetAuthorizationToken", "Resource": "*" },
    {
      "Sid": "EcrPush", "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability", "ecr:InitiateLayerUpload", "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload", "ecr:PutImage", "ecr:BatchGetImage", "ecr:GetDownloadUrlForLayer"
      ],
      "Resource": "arn:aws:ecr:ap-south-1:262007030965:repository/quickbite/backend"
    },
    {
      "Sid": "EcsDeploy", "Effect": "Allow",
      "Action": [
        "ecs:UpdateExpressGatewayService",
        "ecs:DescribeExpressGatewayService",
        "ecs:DescribeServices",
        "ecs:DescribeTaskDefinition",
        "ecs:RegisterTaskDefinition"
      ],
      "Resource": "*"
    },
    {
      "Sid": "PassRoles", "Effect": "Allow", "Action": "iam:PassRole",
      "Resource": [
        "arn:aws:iam::262007030965:role/ecsTaskExecutionRole",
        "arn:aws:iam::262007030965:role/quickbiteEcsTaskRole",
        "arn:aws:iam::262007030965:role/ecsInfrastructureRoleForExpressServices"
      ]
    }
  ]
}
```
> The ECS Express action names above follow the service's CLI naming (`update-express-gateway-service`). Confirm them against the current IAM docs / `aws ecs update-express-gateway-service help` for your CLI version; if a deploy fails with `AccessDenied`, the error message names the exact missing action.

4. **GitHub → Settings → Environments → Create `prod`** (set **Deployment branches and tags → Selected branches: `main`**):

   | Key | Value | Environment type |
   | :--- | :--- | :--- |
   | `AWS_ROLE_ARN` | `arn:aws:iam::262007030965:role/quickbiteGithubDeployRole` | Secret |
   | `AWS_REGION` | `ap-south-1` | Variable |
   | `ECR_REPOSITORY` | `quickbite/backend` | Variable |
   | `ECS_CLUSTER` | `default` | Variable |
   | `ECS_SERVICE` | `quickbite-backend` | Variable |

   > Express Mode updates the service directly via `update-express-gateway-service`, so `ECS_TASK_DEFINITION` and `CONTAINER_NAME` are not required. The workflow builds the service ARN from `AWS_REGION`, account ID, `ECS_CLUSTER`, and `ECS_SERVICE` (you can optionally set `ECS_EXPRESS_SERVICE_ARN` as a Variable to override it).


---

## 8. Step 6 — Create the ECS Express Mode Service

ECS → **Express mode** → **Create**.

### 8.1 "Let's set up your app"
| Field | Value |
| :--- | :--- |
| Image URI | `262007030965.dkr.ecr.ap-south-1.amazonaws.com/quickbite/backend:latest` |
| Private registry authentication | Off (same-account ECR) |
| CPU architecture | `arm64` (must match the image built in CI) |
| Task execution role | `ecsTaskExecutionRole` (from §7.1) |
| Infrastructure role | `ecsInfrastructureRoleForExpressServices` (§7.3) |

### 8.2 "Additional configurations"
| Field | Value |
| :--- | :--- |
| Cluster | `default` (Express Mode default) |
| Name | `quickbite-backend` |
| Container port | **`8080`** (not 80) |
| Health check path | **`/actuator/health`** (not `/` — `/` is protected by Spring Security) |
| Command | **Leave empty** — the Dockerfile `ENTRYPOINT` already launches the app with `-XX:MaxRAMPercentage=75.0` |
| Task role | `quickbiteEcsTaskRole` (§7.2) — **do not leave empty** |

### 8.3 Compute & networking (scroll down in the wizard)
- **CPU/Memory:** **1 vCPU / 2 GB RAM** (`Linux/ARM64` Graviton) for reliable Spring Boot 4 + Java 25 + Argon2id + Flyway startup headroom.
- **Networking:** select `quickbite-vpc` (`vpc-01dbdd1670364850d`) and its subnets matching the data tier, with Express Mode's task SG (`quickbite-sg-ecs`) and ALB SG (`ecs-express-gateway-alb-sg-7cd10be0-9785-7558-f7b3-cfc2840fc2e6`). Afterwards, verify `quickbite-sg-ecs` is an allowed source on `quickbite-sg-rds` (`5432`), `quickbite-sg-redis` (`6379`), and `quickbite-sg-msk` (`9098`).
- **Scaling:** start with min 1 / max 2 tasks. The first boot also runs all Flyway migrations, so allow a generous startup/health-check grace period; if several tasks start at once, Flyway serializes migrations with its database lock.

### 8.4 Environment variables & SSM Parameter Store mapping
Wire all 18 parameters from §5 into the ECS container as **Secrets (`ValueFrom`)**, pointing each variable to its SSM parameter ARN:
`arn:aws:ssm:ap-south-1:262007030965:parameter/quickbite/prod/<NAME>`

| Variable | SSM parameter | SSM Type | Notes |
| :--- | :--- | :--- | :--- |
| `SPRING_PROFILES_ACTIVE` | `/quickbite/prod/SPRING_PROFILES_ACTIVE` | `String` | Required (`prod`) |
| `DATABASE_URL` | `/quickbite/prod/DATABASE_URL` | `String` | Required (`jdbc:postgresql://...:5432/quickbite?sslmode=require`) |
| `REDIS_HOST` | `/quickbite/prod/REDIS_HOST` | `String` | Required (hostname only, no `:6379`) |
| `KAFKA_SERVERS` | `/quickbite/prod/KAFKA_SERVERS` | `String` | Required (port `9098`) |
| `AWS_S3_BUCKET` | `/quickbite/prod/AWS_S3_BUCKET` | `String` | Required |
| `CORS_ALLOWED_ORIGINS` | `/quickbite/prod/CORS_ALLOWED_ORIGINS` | `String` | Recommended (overrides dummy default) |
| `ADMIN_BOOTSTRAP_EMAIL` | `/quickbite/prod/ADMIN_BOOTSTRAP_EMAIL` | `String` | Recommended (overrides dummy default) |
| `REDIS_USERNAME` | `/quickbite/prod/REDIS_USERNAME` | `String` | Recommended (`default` or your Valkey RBAC user) |
| `DB_USERNAME` | `/quickbite/prod/DB_USERNAME` | `SecureString` | Required |
| `DB_PASSWORD` | `/quickbite/prod/DB_PASSWORD` | `SecureString` | Required |
| `REDIS_PASSWORD` | `/quickbite/prod/REDIS_PASSWORD` | `SecureString` | Required |
| `JWT_SECRET` | `/quickbite/prod/JWT_SECRET` | `SecureString` | Required |
| `JWT_PUBLIC_KEY` | `/quickbite/prod/JWT_PUBLIC_KEY` | `SecureString` | Required |
| `RAZORPAY_KEY_ID` | `/quickbite/prod/RAZORPAY_KEY_ID` | `SecureString` | Required |
| `RAZORPAY_KEY_SECRET` | `/quickbite/prod/RAZORPAY_KEY_SECRET` | `SecureString` | Required |
| `RAZORPAY_WEBHOOK_SECRET` | `/quickbite/prod/RAZORPAY_WEBHOOK_SECRET` | `SecureString` | Required |
| `MAPBOX_ACCESS_TOKEN` | `/quickbite/prod/MAPBOX_ACCESS_TOKEN` | `SecureString` | Required |
| `ADMIN_BOOTSTRAP_PASSWORD` | `/quickbite/prod/ADMIN_BOOTSTRAP_PASSWORD` | `SecureString` | Required (overrides `Admin@123`) |

> **Optional overrides** (already defaulted in `application-prod.properties` and `application.properties`, so omit unless changing them): `AWS_REGION` (`ap-south-1`), `REDIS_PORT` (`6379`), `REDIS_SSL` (`true`), `KAFKA_REPLICATION_FACTOR` (`2`), `KAFKA_DEFAULT_PARTITIONS` (`1`), `ADMIN_BOOTSTRAP_NAME` (`Super Admin`), `ADMIN_BOOTSTRAP_PHONE` (`+911234567890`), and `ADMIN_BOOTSTRAP_ENABLED` (`true`).

> **Important for Express Mode:** Creating parameters in SSM Parameter Store alone does not pass them to the container, and you should never edit the auto-generated ECS task definition directly (nor paste SSM ARNs as plain-text `environment` entries). Wire them into the Express Mode service's `primaryContainer.secrets` (`ValueFrom`).

To wire all 18 parameters cleanly in one shot via **AWS CloudShell** (first verify all 18 exist in SSM):
```bash
# 1. Verify all 18 parameter names exist under /quickbite/prod
aws ssm get-parameters-by-path --region ap-south-1 --path /quickbite/prod \
  --query 'Parameters[].Name' --output text | tr '\t' '\n' | sort

# 2. Attach all 18 as ValueFrom secrets on the Express Mode service (preserving ARM64)
SERVICE_ARN="arn:aws:ecs:ap-south-1:262007030965:service/default/quickbite-backend"
PREFIX="arn:aws:ssm:ap-south-1:262007030965:parameter/quickbite/prod"

SECRETS_JSON=$(jq -nc --arg p "$PREFIX" '[
  "SPRING_PROFILES_ACTIVE","DATABASE_URL","REDIS_HOST","KAFKA_SERVERS","AWS_S3_BUCKET",
  "CORS_ALLOWED_ORIGINS","ADMIN_BOOTSTRAP_EMAIL","REDIS_USERNAME",
  "DB_USERNAME","DB_PASSWORD","REDIS_PASSWORD","JWT_SECRET","JWT_PUBLIC_KEY",
  "RAZORPAY_KEY_ID","RAZORPAY_KEY_SECRET","RAZORPAY_WEBHOOK_SECRET",
  "MAPBOX_ACCESS_TOKEN","ADMIN_BOOTSTRAP_PASSWORD"
] | map({name: ., valueFrom: "\($p)/\(.)"})')

PRIMARY_CONTAINER=$(aws ecs describe-express-gateway-service \
  --region ap-south-1 --service-arn "$SERVICE_ARN" \
  --query 'service.activeConfigurations[0].primaryContainer' --output json | \
  jq -c --argjson s "$SECRETS_JSON" '.secrets = $s')

aws ecs update-express-gateway-service \
  --region ap-south-1 --service-arn "$SERVICE_ARN" \
  --cpu-architecture ARM64 --primary-container "$PRIMARY_CONTAINER"
```

Click **Create**. Express Mode provisions the ALB, target group, service, logging and an HTTPS URL for you; note the service **ARN** and **endpoint** from the service page.

---

## 9. Step 7 — CI/CD with GitHub Actions

The repository workflow is [`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml):

1. **`build`** — Runs `./mvnw clean verify -B` on pushes and pull requests to `main` without `environment: prod`, so PR checks aren't blocked by production branch/protection rules.
2. **`push-image`** — Uses `environment: prod` with GitHub OIDC (`sub: repo:eshant52/quickbite-backend:environment:prod`), builds `linux/arm64` via Docker Buildx + QEMU (GHA cache), and pushes `:<git-sha>` and `:latest` to `ECR_REPOSITORY`.
3. **`deploy`** — Uses `environment: prod`, fetches the service's current `activeConfigurations[0].primaryContainer` JSON via `aws ecs describe-express-gateway-service`, swaps only `.image` with `jq` (preserving all console-configured environment variables, SSM secrets, container port, and CloudWatch logging settings), calls `aws ecs update-express-gateway-service` with `--cpu-architecture ARM64`, and waits with `aws ecs wait services-stable`.

> Note: Always pass `--cpu-architecture ARM64` and the full `primaryContainer` object to `update-express-gateway-service` — omitting `--cpu-architecture` resets new task definition revisions back to `Linux/X86_64`, and omitting fields in `primaryContainer` drops existing env vars and SSM secrets.

GitHub `prod` environment setup checklist (matches §7.4 step 4):
- Restrict **Deployment branches and tags → Selected branches: `main`**.
- Secret `AWS_ROLE_ARN` = ARN of `quickbiteGithubDeployRole`.
- Variables: `AWS_REGION` (`ap-south-1`), `ECR_REPOSITORY` (`quickbite/backend`), `ECS_CLUSTER` (`default`), `ECS_SERVICE` (`quickbite-backend`), and optionally `ECS_EXPRESS_SERVICE_ARN`.
- The AWS IAM OIDC trust `sub` must be `repo:eshant52/quickbite-backend:environment:prod`.

---

## 10. Step 8 — First Deployment & Verification

1. Push to `main` (or run the workflow manually via **Actions → Run workflow**).
2. **CloudWatch Logs** (log group created by Express Mode): confirm in order
   - Flyway applies `V1`–`V35` with no errors (PostGIS extension created).
   - Kafka admin connects with IAM and topics are created (`quickbite-msk-config` auto-creation / Spring KafkaAdmin).
   - Redis (Lettuce + Redisson over `rediss://`) connects cleanly (note: ~41 harmless Spring Data Redis `INFO` lines may appear during startup).
   - `Started QuickBiteApplication`.
3. **Target health check:** In the ECS Console **Tasks** tab, `Health status: UNKNOWN` is normal for Express Mode because health is evaluated by the ALB target group rather than a container `HEALTHCHECK` (and `services[0].loadBalancers` is empty in `describe-services`). Check ALB target health directly:
   ```bash
   aws elbv2 describe-target-groups --region ap-south-1
   aws elbv2 describe-target-health --region ap-south-1 --target-group-arn <active-target-group-arn>
   ```
4. HTTP health check:
   ```bash
   curl https://quick-bite.click/actuator/health
   # {"groups":["liveness","readiness"],"status":"UP"}
   ```
5. Smoke test: log in with the bootstrap admin (the email/password you configured), then run the Postman collections from `postman/exports` against the deployed base URL.

---

## 11. Post-Deployment Configuration

- **Razorpay webhook:** Dashboard → Webhooks → URL `https://quick-bite.click/api/v1/webhooks/payments/razorpay` (or `https://<express-endpoint>/api/v1/webhooks/payments/razorpay`), events `payment.captured` and `payment.failed`, secret = the value stored in `RAZORPAY_WEBHOOK_SECRET`.
- **Custom domain / HTTPS (Route 53 + ACM + Express Mode ALB):**
  > **Blue/Green Dual Target Groups in Express Mode:** ECS Express Mode maintains **two target groups** on its shared ALB (`100%` weight on the active target group containing the running task, and `0%` weight on the empty standby target group). If you manually split a custom-domain ALB rule `50% / 50%` across both target groups, half of all requests route to the empty target group and fail with HTTP `503` (`awselb/2.0`). Always route **100%** to the currently active target group—or put CloudFront in front of the Express Mode endpoint so Blue/Green swaps are handled automatically.
  1. In **ACM (`ap-south-1`)**, request a public certificate for your domain (`quick-bite.click`) with **DNS validation**, click **Create records in Route 53**, and wait until status is **Issued**.
  2. **Option A — Direct ALB listener rule (manual Blue/Green awareness):**
     - In **EC2 → Load Balancers**, open the Express Mode ALB → **Listeners and rules → `HTTPS:443`**:
     - **Certificates tab → Add certificate** → attach your ACM cert (SNI; keep Express Mode's built-in cert).
     - **Add rule** → Condition **Host header = `quick-bite.click`** → Action **Forward 100%** to the **currently active** `quickbite-backend` target group (update after Express Mode Blue/Green target group swaps).
     - In **Route 53 → Hosted zones**, create an **A** record with **Alias = ON** pointing to your Express Mode ALB in `ap-south-1`.
  3. **Option B — CloudFront in front of Express Mode (zero-maintenance custom domain):**
     - Create an **Amazon CloudFront** distribution with origin = the Express Mode default domain (`*.ecs.ap-south-1.on.aws`), attach your **ACM** certificate (in `us-east-1`), and point the **Route 53** `A` Alias record for `quick-bite.click` to the CloudFront distribution so Express Mode can swap Blue/Green target groups freely underneath.
  4. Update `CORS_ALLOWED_ORIGINS` (SSM) and your Razorpay webhook URL to use `https://quick-bite.click`.
- **Rotate bootstrap admin password** after first login.
- **Observability:** `management.endpoints.web.exposure.include=health,info` in prod; add CloudWatch alarms on ALB 5xx, target response time, and ECS CPU/memory.

---

## 12. Operations

| Task | How |
| :--- | :--- |
| View logs | CloudWatch Logs group for the service |
| Roll back | Update the service to the previous image tag (a prior `:<git-sha>` in ECR), or use Express Mode's built-in rollback if the deployment health alarm trips |
| Scale | Adjust min/max tasks or CPU/memory in the Express service settings |
| Update a secret | Change the SSM parameter, then force a new deployment so the task re-reads it (secrets are injected at task start) |
| Schema change | Add a Flyway migration `V36__...sql`; it runs automatically at startup |
| Cost reference | AWS Pricing Calculator (`ap-south-1`, 1 Dec 2026): **Live Baseline** (1× `1 vCPU / 2 GB` ARM64 Fargate, ALB, `db.t4g.micro`, `cache.t4g.micro`, 2× `kafka.t3.small`, Route 53) = **$143.86/mo** ($1,726.32/yr) On-Demand / **$114.23/mo** Free Tier ([estimate](https://calculator.aws/#/estimate?id=df90fc32c736c796f5f0b484e1b37f3363c600fc)). **Optimal Production** (Multi-AZ RDS + RDS Proxy + Read Replica, Multi-AZ Valkey, 3-broker MSK, NAT Gateway, CloudFront) = **$426.53/mo** ($5,118.36/yr) On-Demand / **$414.43/mo** Always-Free CloudFront ([estimate](https://calculator.aws/#/estimate?id=a86ed97e5ff5f9cb4b5348df8290ffb848c1b0e5)) |

---

## 13. Troubleshooting

| Symptom | Likely cause | Fix |
| :--- | :--- | :--- |
| Docker build: `Error: Unsupported jarmode 'layertools'` | Spring Boot 4.x removed `-Djarmode=layertools` | Use `java -Djarmode=tools -jar ... extract --layers --launcher --destination target/extracted` in `Dockerfile` |
| `exec format error` at task start | Image arch ≠ task arch | Build `linux/arm64` and keep service CPU architecture `ARM64` |
| `CannotPullContainerError: image Manifest does not contain descriptor matching platform 'linux/amd64'` | `update-express-gateway-service` reset task definition arch to `X86_64` | Pass `--cpu-architecture ARM64` explicitly in `update-express-gateway-service` |
| Tasks fail health check / ALB `502/503` | Wrong port or path | Container port `8080`, health path `/actuator/health` |
| Intermittent HTTP `503` from `awselb/2.0` on custom domain | Manual ALB `HTTPS:443` rule split `50% / 50%` across Express Mode's two Blue/Green target groups | Route **100%** to the active target group (`0%` empty standby), or place CloudFront in front of `*.ecs.ap-south-1.on.aws` |
| ECS Tasks tab shows `Health status: UNKNOWN` | Expected for Express Mode (ALB checks target group health, not Docker `HEALTHCHECK`) | Verify via `aws elbv2 describe-target-groups` and `aws elbv2 describe-target-health` |
| Container exits: `No active profile set` / cannot connect to `localhost:5430` | `SPRING_PROFILES_ACTIVE=prod` missing from container `"secrets"`/`"environment"` | Wire `/quickbite/prod/SPRING_PROFILES_ACTIVE` into `primaryContainer.secrets` (§8.4), not just SSM |
| `ResourceInitializationError: unable to pull secrets` | Execution role missing SSM/managed policy, nonexistent SSM parameter, or no route to SSM | Confirm `AmazonECSTaskExecutionRolePolicy` + §7.1 SSM policy, verify exact SSM ARNs exist (§8.4), and allow outbound `443` |
| `CannotPullContainerError: ... not found` | Image not pushed yet, execution role missing `AmazonECSTaskExecutionRolePolicy`, or arch mismatch | Verify image tag exists in `quickbite/backend`, attach `AmazonECSTaskExecutionRolePolicy`, and check `ARM64` |
| `FATAL: database "quickbite" does not exist` | Initial DB name omitted during RDS creation | Create `quickbite` via CloudShell VPC (§4.1) or point `DATABASE_URL` to `/postgres?sslmode=require` |
| `psql: Connection timed out` from CloudShell VPC | `quickbite-sg-rds` only allows `quickbite-sg-ecs` | Attach `quickbite-sg-rds` to CloudShell VPC with its self-referencing `5432` rule (or allow CloudShell SG / `10.0.0.0/16` temporarily), then remove temporary CIDR rules |
| `FATAL: no pg_hba.conf entry` / timeout to RDS | SG or SSL | Allow `quickbite-sg-ecs` → `quickbite-sg-rds:5432`; keep `sslmode=require` |
| Flyway fails on `CREATE EXTENSION postgis` | DB user lacks privilege | Use the RDS master user (has `rds_superuser`) |
| Redisson `MalformedURLException` on startup (`:6379` twice) | `REDIS_HOST` in SSM includes `:6379` | Set `REDIS_HOST` to the hostname only (no `:6379`); `RedissonConfig` appends `:${REDIS_PORT}` automatically |
| Redis connection timeout / `SSL` errors | Wrong SG, TLS off on one side | Allow `quickbite-sg-ecs` → `quickbite-sg-redis:6379`; `REDIS_SSL=true` with in-transit encryption enabled |
| Redisson errors against ElastiCache | Cluster mode enabled | Recreate with Cluster Mode **Disabled** (IPv4, private subnets) |
| Kafka timeout on `:9098` / wrong MSK SG | Wrong SG attached to MSK at creation (AWS MSK forbids post-creation SG swaps) | Check attached SG via `aws kafka describe-cluster-v2`; recreate with `quickbite-sg-msk` or allow `9098` from `quickbite-sg-ecs` + self-traffic on the attached SG |
| `GroupAuthorizationException` on Kafka consumers | `MskGroups` IAM resource only allowed `quickbite-group` | Update §7.2 `MskGroups` resource to `arn:aws:kafka:ap-south-1:262007030965:group/<MSK_CLUSTER_NAME>/*/quickbite-*` |
| `Failed to create topics` / `AuthorizationException` on MSK | Task role missing MSK IAM actions or wrong cluster ARN (hyphen mismatch) | Re-check §7.2 (`WriteDataIdempotently` + exact hyphenated cluster name & UUID from MSK ARN) |
| `AccessDenied` on S3 upload URLs | Task role missing S3 permissions | Check bucket ARN in §7.2 |
| GitHub: `Not authorized to perform sts:AssumeRoleWithWebIdentity` | Trust `sub`/`aud` mismatch (`environment: prod` changes `sub` to `...:environment:prod`) | Match trust `sub` to `repo:eshant52/quickbite-backend:environment:prod` and `aud` to `sts.amazonaws.com` |
| IAM Access Analyzer warning on GitHub `sub` (`:ref` condition key) | AWS can't see GitHub `prod` branch rules | Advisory warning only — keep `sub: ...:environment:prod` and lock `prod` branches to `main` in GitHub (STS may reject custom `:ref` keys) |
| GitHub: `not authorized to perform: ecr:GetAuthorizationToken` | Missing permissions policy on `quickbiteGithubDeployRole` | Attach §7.4 inline policy (`ecr:GetAuthorizationToken` must use `"Resource": "*"`) |
| GitHub: `iam:PassRole` denied | Missing PassRole | Add the three role ARNs in §7.4 |
| Deploy drops env vars/secrets | `--primary-container` replaced the container block | Fetch `primaryContainer` first and patch only `.image`/`.secrets` before calling `update-express-gateway-service` |
| Dockerfile `HEALTHCHECK` shows unhealthy locally | `curl` may not exist in the JRE image | ECS/ALB use their own health check; add `curl` to the image if you want the Docker one |

---

## 14. Security Checklist

- [ ] RDS, ElastiCache, MSK have **no public access**; only reachable from `quickbite-sg-ecs`.
- [ ] S3 bucket blocks all public access.
- [ ] All secrets are SSM `SecureString`; none in the image, repo, or plain env vars.
- [ ] Production JWT keys are newly generated (not the dev `certs/` files; `src/main/resources/certs/` is excluded by `.dockerignore`).
- [ ] Bootstrap admin email/password overridden and rotated.
- [ ] GitHub OIDC trust limited to `repo:eshant52/quickbite-backend:environment:prod` with `prod` environment restricted to `main`.
- [ ] Task role and deploy role follow least privilege (scoped ARNs above).
- [ ] CORS limited to the real frontend origin.
- [ ] Razorpay **live** keys only in production; webhook secret matches the dashboard.
