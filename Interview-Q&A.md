# Terraform Interview Questions & Answers

> Technical interview guide grounded directly in the code, labs, and scenarios in this repository (`Day-1` through `Day-8`, `My-activities`, `terraform-commands.md`, and `terraform-yamls.md`), including real defects, deprecated syntax, and production hardening points spotted during review.

## Table of Contents

- [1. Fundamentals, IaC & Lifecycle (`Day-1`, `terraform-commands.md`)](#1-fundamentals-iac--lifecycle-day-1-terraform-commandsmd)
- [2. Providers, Variables, Expressions & Functions (`Day-2`, `terraform-yamls.md`)](#2-providers-variables-expressions--functions-day-2-terraform-yamlsmd)
- [3. Modules & Reusability (`Day-3`)](#3-modules--reusability-day-3)
- [4. State Management, Backends & Locking (`Day-4`)](#4-state-management-backends--locking-day-4)
- [5. Provisioners & Configuration Management (`Day-5`)](#5-provisioners--configuration-management-day-5)
- [6. Workspaces & Multi-Environment Strategy (`Day-6`)](#6-workspaces--multi-environment-strategy-day-6)
- [7. Security & HashiCorp Vault Integration (`Day-7`, `My-activities`)](#7-security--hashicorp-vault-integration-day-7-my-activities)
- [8. Migration, Import & Drift Detection (`Day-8`)](#8-migration-import--drift-detection-day-8)
- [9. Repo Code-Review & Bug-Hunt Table](#9-repo-code-review--bug-hunt-table)
- [10. Senior Scenario-Based & CI/CD Questions](#10-senior-scenario-based--cicd-questions)

---

## 1. Fundamentals, IaC & Lifecycle (`Day-1`, `terraform-commands.md`)

### Q1. How does Terraform differ from CloudFormation and Ansible?
- **Terraform vs. CloudFormation:** Terraform is cloud-agnostic (multi-cloud/SaaS via providers) and uses HCL with an explicit external/remote state file (`terraform.tfstate`) and a `plan` -> `apply` workflow. CloudFormation is AWS-native, stores state inside AWS stacks, and provides native rollback on failure without managing a separate backend.
- **Terraform vs. Ansible:** Terraform is **declarative** and optimized for **infrastructure provisioning** (VPCs, EC2, RDS, IAM) with state tracking and drift detection. Ansible is primarily **procedural/imperative** (though many modules are idempotent) and optimized for **OS/application configuration management**, patching, and orchestration on existing hosts. In production, use Terraform to provision infra and Ansible/Packer/cloud-init to configure it.

### Q2. Walk through the Terraform execution lifecycle.
1. `terraform init` — initializes backend, downloads provider plugins & modules, creates/validates `.terraform.lock.hcl`.
2. `terraform fmt -check -recursive` & `terraform validate` — enforces formatting and static syntax/schema checks without remote API calls.
3. `terraform plan -out=tfplan` — reads current state, refreshes remote resource attributes (unless `-refresh=false`), builds the dependency graph (DAG), computes the diff against desired HCL, and saves an immutable execution plan.
4. `terraform apply tfplan` — executes the exact approved plan (no interactive prompt or drift between plan and apply) and writes updated state.
5. `terraform destroy` (or removing resource blocks and applying) — tears down managed resources in reverse dependency order.

### Q3. What is `.terraform.lock.hcl`, and should it be committed to Git?
Yes—always commit `.terraform.lock.hcl`. It pins exact provider versions and cryptographic checksums across OS/architectures (use `terraform providers lock -platform=linux_amd64 ...` if dev laptops and CI runners differ). Note that it locks **providers only**, not modules (pin modules via Registry version constraints or Git tags/commit SHAs).

### Q4. How does Terraform determine resource creation order?
Terraform builds a **Directed Acyclic Graph (DAG)** of all resources and data sources:
- **Implicit dependencies** (preferred): referencing an attribute from another resource (e.g., `aws_subnet.sub1.id` referencing `aws_vpc.myvpc.id` in [`Day-2/PROJECT-vpc-with-ec2/main.tf`](./Day-2/PROJECT-vpc-with-ec2/main.tf)).
- **Explicit dependencies**: `depends_on = [...]` for hidden runtime dependencies not visible in HCL references (e.g., IAM role policy attachment needed before an EC2/Lambda call).
Independent branches execute in parallel (controlled by `-parallelism=N`, default `10`).

### Q5. What is the difference between `terraform apply -replace` and `terraform taint`?
`terraform taint` was deprecated in Terraform 0.15.2 because it mutated state immediately outside a plan. Use `terraform apply -replace="aws_instance.example"` (or `terraform plan -replace=...`) to force destroy-and-recreate within the normal reviewable plan/apply workflow.

### Q6. Should you use static IAM user Access Keys for Terraform as shown in [`Day-1/04-aws-connection.md`](./Day-1/04-aws-connection.md)?
No. Static access keys with broad policies like `AmazonEC2FullAccess` create long-lived credential exposure. Prefer:
- **CI/CD:** OIDC federation (GitHub Actions / GitLab CI / EKS IRSA) assuming a scoped IAM Role via STS.
- **Local dev:** AWS IAM Identity Center (SSO) with short-lived credentials.
- **EC2/runners:** Instance profiles with least-privilege IAM policies (and separate roles for plan/read-only vs apply/write).

### Q7. How do you debug a failing Terraform run?
Set `TF_LOG` (`TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`) and `TF_LOG_PATH=./terraform.log` to capture provider RPC calls and API payloads. Use `TF_LOG_CORE` or `TF_LOG_PROVIDER` (Terraform 0.15+) to isolate noise. **Warning:** `TRACE`/`DEBUG` logs can leak secrets and tokens—never upload raw debug logs to public CI artifacts.

### Q8. What does `terraform show` do compared to `terraform output` and `terraform state list`?
- `terraform show` (optionally with `-json` or a saved `tfplan` path): renders the full human-readable/JSON state or plan (including sensitive values when `-json` is used).
- `terraform output`: prints root module output values (`-raw` or `-json` for scripting).
- `terraform state list`: lists resource addresses currently tracked in state.

---

## 2. Providers, Variables, Expressions & Functions (`Day-2`, `terraform-yamls.md`)

### Q1. What is the difference between `required_providers` and a `provider` block?
- `terraform { required_providers { ... } }` ([`Day-2/04-required-providers.md`](./Day-2/04-required-providers.md)) declares *which* provider plugin source and version constraint to download during `init`.
- `provider "aws" { ... }` configures the *runtime authentication, region, default_tags, and aliases* for that plugin.

### Q2. Explain Terraform version constraints (`=`, `!=`, `>=`, `<`, `~>`).
- `version = "6.38.0"` ([`My-activities/1.EC2-instance-creation.md`](./My-activities/1.EC2-instance-creation.md)): exact pin.
- `version = "~> 5.11"`: pessimistic constraint—allows rightmost digit to increment (`>= 5.11.0, < 6.0.0`).
- `version = "~> 5.11.0"`: allows patch updates only (`>= 5.11.0, < 5.12.0`).
- Best practice: use `~>` on major.minor in reusable modules (avoid overly rigid exact pins in child modules), and commit `.terraform.lock.hcl` in root modules.

### Q3. How do you deploy resources to multiple AWS regions in one root module?
Define aliased `provider` blocks and reference them unquoted on resources or pass them via `providers = { ... }` to child modules.

> **Repo catch ([`Day-2/03-multiple-regions.md`](./Day-2/03-multiple-regions.md)):** It writes `provider = "aws.us-east-1"` (quoted Terraform 0.11 syntax). In modern HCL, it must be unquoted: `provider = aws.us-east-1`.

```hcl
provider "aws" {
  alias  = "us_east_1"
  region = "us-east-1"
}

resource "aws_instance" "example" {
  provider      = aws.us_east_1
  ami           = var.ami_east
  instance_type = "t3.micro"
}
```

### Q4. What is Terraform's variable precedence order (highest to lowest)?
1. `-var` and `-var-file` CLI flags (later flags override earlier ones)
2. `*.auto.tfvars` and `*.auto.tfvars.json` (in lexical order)
3. `terraform.tfvars.json`
4. `terraform.tfvars`
5. Environment variables (`TF_VAR_<name>`)
6. `default` attribute in the `variable` block

### Q5. Should you store secrets in `.tfvars` files as suggested in [`Day-2/07-tfvars.md`](./Day-2/07-tfvars.md)?
Not in Git, and ideally not on disk at all. Even if `.tfvars` is gitignored, CI/CD pipelines and developer laptops risk leakage, and any secret passed into a resource attribute is still persisted in `terraform.tfstate` unless using ephemeral/write-only mechanisms (see Section 7). Prefer Vault / AWS Secrets Manager / SSM Parameter Store / `TF_VAR_*` injected at runtime.

### Q6. `count` vs `for_each`: when do you use each, and what is the classic `count` pitfall?
As noted in [`terraform-yamls.md`](./terraform-yamls.md), use `count` for identical resources or binary toggle (`count = var.enabled ? 1 : 0`), and `for_each` for named/distinct resources.

**Classic `count` pitfall:** `count` indexes resources by integer (`[0]`, `[1]`, `[2]`). If `var.servers = ["app", "db", "web"]` uses `count = length(var.servers)` and you remove `"app"`, `"db"` shifts to index `0` and `"web"` shifts to index `1`—causing Terraform to **destroy/recreate unrelated resources**. With `for_each = toset(var.servers)`, keys are stable (`["app"]`, `["db"]`, `["web"]`), so removing `"app"` destroys only `"app"`.

### Q7. How do `locals` differ from `variable` and `output`?
- `variable`: external inputs supplied by callers; supports `type`, `validation`, `sensitive`, `nullable`, `ephemeral` (1.10+).
- `locals`: internal computed values/expressions to DRY up HCL (cannot be overridden externally, no type constraint).
- `output`: values exported from a module to a parent module, CLI, or remote state (`terraform_remote_state`).

### Q8. What is the difference between `file("userdata.sh")` and `file("${path.module}/userdata.sh")`?
`file("userdata.sh")` resolves relative to the **current working directory** (breaks when invoked via `terraform -chdir=...` or from inside a reusable module). Always use `path.module` (e.g., `file("${path.module}/userdata.sh")`) for module-local assets. Also note in [`Day-2/PROJECT-vpc-with-ec2/main.tf`](./Day-2/PROJECT-vpc-with-ec2/main.tf): `user_data` expects raw text (Terraform handles encoding internally) whereas `user_data_base64` expects base64—passing `base64encode(...)` to `user_data` works with caveats (size/diff noise), so prefer `user_data = file(...)` or `user_data_base64 = filebase64(...)`.

### Q9. What is wrong with `map()` in [`Day-2/09-builtin-functions.md`](./Day-2/09-builtin-functions.md) and `security_groups` in [`terraform-yamls.md`](./terraform-yamls.md)?
- **`map()` was removed in Terraform 0.12+** (replaced by `{ key = val }` map literals and `zipmap(keys, values)` for combining two lists into a map).
- **`security_groups = ["default"]` on `aws_instance` inside a VPC** uses SG *names* (intended for EC2-Classic / default VPC) and can cause unexpected plan diffs or replacements on non-default VPCs. Always use `vpc_security_group_ids = [aws_security_group.web.id]`.
- Also note: Terraform configuration files use **HCL** (`.tf`) or JSON (`.tf.json`), **not YAML** (despite the filename `terraform-yamls.md`).

### Q10. Review the architecture in [`Day-2/PROJECT-vpc-with-ec2/`](./Day-2/PROJECT-vpc-with-ec2/main.tf) — what would you harden for production?
1. **Network isolation:** Put EC2 instances in **private subnets** with NAT Gateway/VPC endpoints (not `map_public_ip_on_launch = true`).
2. **Security group chaining:** Create separate SGs—ALB SG allows `443`/`80` from `0.0.0.0/0`; EC2 SG allows app port only from the **ALB SG ID**. Remove SSH `0.0.0.0/0` and use AWS SSM Session Manager.
3. **IMDSv2:** [`userdata.sh`](./Day-2/PROJECT-vpc-with-ec2/userdata.sh) hits IMDSv1 (`http://169.254.169.254/latest/meta-data/instance-id`). Enforce `metadata_options { http_tokens = "required" }` on `aws_instance` and fetch an IMDSv2 session token.
4. **Harden `userdata.sh`:** Add `set -euo pipefail`, `export DEBIAN_FRONTEND=noninteractive`, and avoid duplicate `userdata.sh`/`userdata1.sh` (use `templatefile()`).
5. **DRYness & TLS:** Replace `webserver1`/`webserver2` and `attach1`/`attach2` with `for_each` or an ASG + Launch Template; add HTTPS listener with ACM cert; harden S3 (public access block, SSE-KMS, versioning).

---

## 3. Modules & Reusability (`Day-3`)

### Q1. What are root modules vs. child modules, and why must you run `terraform init` after adding a new module?
Every directory containing `.tf` files is a module. The directory where you run `terraform` is the **root module**; any directory called via `module "x" { source = ... }` is a **child module**. `terraform init` downloads remote modules (or registers local relative paths in `.terraform/modules/modules.json`), so Terraform cannot resolve a newly added module block until `init` re-runs.

### Q2. Why is putting a `provider` block inside a child module (as in [`Day-3/modules/ec2_instance/main.tf`](./Day-3/modules/ec2_instance/main.tf)) an anti-pattern?
Modules with embedded `provider` blocks become **legacy modules** that:
- Cannot be used with `count`, `for_each`, or `depends_on` on the `module` block.
- Cannot be removed cleanly if instances remain in state (`removed` / destroy issues).
- Force duplication of provider auth/region logic.

**Correct pattern:** Declare `required_providers` (with `configuration_aliases` if multiple providers/regions are needed) inside the child module, and pass provider configurations from the root module via `providers = { aws = aws.ap_south_1 }`.

### Q3. How do you refactor resources into a module without destroying and recreating them?
Use Terraform 1.1+ declarative `moved` blocks (preferred over imperative `terraform state mv` because they are version-controlled and reviewable in PR plans):

```hcl
moved {
  from = aws_instance.example
  to   = module.ec2_instance.aws_instance.example
}
```
Once applied across all environments, the `moved` block can be safely removed.

### Q4. How do you version and promote modules safely across dev, stage, and prod?
- Publish immutable version tags (`v1.2.0`) using Semantic Versioning (major = breaking change, minor = backward-compatible feature, patch = fix).
- Pin exact versions or narrow ranges per environment (`dev` tracks `v1.3.0` first; `prod` stays on `v1.2.0` until validated).
- For third-party Git sources, prefer full commit SHAs or signed Registry releases over floating branches like `?ref=main` (supply-chain safety).

### Q5. What makes a good production Terraform module vs. an over-abstracted wrapper?
A good module encapsulates an opinionated **logical unit** (e.g., hardened VPC, EKS cluster + node groups, RDS with KMS/backup/alarms) with sensible defaults, `validation {}` blocks, clear outputs, and minimal required inputs. Avoid 1:1 thin wrappers around a single resource (`aws_s3_bucket` with no encryption/versioning/public-access-block policy) because they add boilerplate without enforcing standards.

### Q6. Spot the bugs in [`Day-3/modules/`](./Day-3/modules).
- [`Day-3/modules/S3/outputs.tf`](./Day-3/modules/S3/outputs.tf) references `aws_instance.example.public_ip` (doesn't exist in the S3 module).
- [`Day-3/modules/S3/variables.tf`](./Day-3/modules/S3/variables.tf) defines EC2 variables (`ami_value`, `instance_type_value`, `subnet_id_value`, `aws_region`) instead of `bucket_name` and `environment`.
- [`Day-3/modules/ec2_instance/variables.tf`](./Day-3/modules/ec2_instance/variables.tf) is missing `aws_region`, yet `main.tf` references `var.aws_region`.

---

## 4. State Management, Backends & Locking (`Day-4`)

### Q1. What format is `terraform.tfstate`, and why must it never be stored in Git?
> **Repo catch ([`Day-4/statefile_scenarios.md`](./Day-4/statefile_scenarios.md)):** It describes state as "JSON or HCL formatted." In reality, `terraform.tfstate` is **always JSON**.

Never commit state to Git because:
1. It contains **plaintext secrets** (DB passwords, TLS private keys, tokens, Vault outputs).
2. Concurrent pushes cause merge conflicts and state corruption.
3. No atomic state locking mechanism.
4. No audit trail or strict IAM separation per environment.

### Q2. Explain the S3 backend bootstrap (chicken-and-egg) problem seen in [`Day-4/main.tf`](./Day-4/main.tf) and [`Day-4/backend.tf`](./Day-4/backend.tf).
Terraform cannot use an S3 bucket and lock table that don't exist yet. Defining `backend "s3"` alongside the resources that create the bucket/DynamoDB table fails on first `init`.
**Standard solutions:**
1. Separate **bootstrap** root module (creates S3 state bucket, KMS key, lock table with `prevent_destroy = true`, initially using local state, then migrated into the bucket it created with `terraform init -migrate-state`).
2. Or provision backend resources outside Terraform (CloudFormation/CLI script) in CI/CD account vending.

### Q3. What is state locking, and how has S3 locking changed in Terraform 1.10+?
State locking prevents two concurrent `plan`/`apply` runs from corrupting `terraform.tfstate`.
- **Legacy approach (shown in [`Day-4/backend.tf`](./Day-4/backend.tf)):** `dynamodb_table = "terraform-lock"` with partition key `LockID` (`S`).
- **Modern approach (Terraform 1.10+):** **S3 native state locking** via `use_lockfile = true` (writes a `.tflock` object using S3 conditional writes `If-None-Match`). `dynamodb_table` is now deprecated in favor of `use_lockfile = true`, simplifying infrastructure and removing DynamoDB dependency.

### Q4. How do you harden an S3 remote backend for production?
- **Encryption:** `encrypt = true` + dedicated customer-managed **KMS key** (`kms_key_id`) — note [`Day-4/backend.tf`](./Day-4/backend.tf) omits `encrypt = true`!
- **Versioning:** Enable S3 bucket versioning (rollback path for corrupted/deleted state).
- **Access control:** Block all public access, enforce TLS-only bucket policy (`aws:SecureTransport = false` deny), least-privilege IAM scoped to `key` prefixes.
- **Deletion protection:** `lifecycle { prevent_destroy = true }` + MFA delete / S3 Object Lock (where supported).
- **Access logging:** S3 server access logs or CloudTrail S3 data events for auditing state reads.

### Q5. A CI job died mid-apply and left a stale lock. What do you do?
1. Confirm **no** other Terraform process is actually running (check CI/CD pipelines first—never blindly unlock).
2. Inspect the lock ID from the error output (or DynamoDB / `.tflock` object metadata).
3. Run `terraform force-unlock <LOCK_ID>`.
4. Run `terraform plan` immediately to check for partial creates or drift before re-applying.

### Q6. Compare `terraform init -migrate-state` vs. `terraform init -reconfigure`.
- `-migrate-state`: copies existing state from the old backend to the new backend.
- `-reconfigure`: disregards existing backend configuration and initializes the new backend *without* migrating state (use when pointing at an already-populated remote backend or resetting local cache).

### Q7. How do you safely remove a resource from Terraform management *without* destroying it in AWS?
- **Terraform 1.7+ (preferred, declarative/reviewable):**
  ```hcl
  removed {
    from = aws_s3_bucket.legacy
    lifecycle {
      destroy = false
    }
  }
  ```
- **Legacy CLI:** `terraform state rm aws_s3_bucket.legacy`, then remove the HCL block.

### Q8. How do you recover if a state file is corrupted or accidentally deleted?
1. **If S3 versioning is enabled (primary recovery):** Restore the previous clean object version in S3, verify with `terraform plan`.
2. **If you have a local backup / `terraform state pull` snapshot:** Push back via `terraform state push` (only after verifying serial/lineage match and holding the lock).
3. **Worst case (no backup):** Recreate minimal HCL and re-import live resources using declarative `import {}` blocks (Terraform 1.5+).

### Q9. What is remote state sharing (`terraform_remote_state`), and what is the safer alternative?
`data "terraform_remote_state"` lets one stack read another stack's root outputs, **but** it requires read access to the entire state file (which may contain unrelated secrets!). Safer alternative: publish non-sensitive identifiers (VPC IDs, subnet IDs, ARNs) to **AWS SSM Parameter Store**, read them via native `data` sources (e.g., `data "aws_vpc"` with tags), or pass them via CI/CD orchestration / Terragrunt.

---

## 5. Provisioners & Configuration Management (`Day-5`)

### Q1. Differentiate `file`, `remote-exec`, and `local-exec` provisioners.
- `file`: copies local files/directories to a remote host over SSH/WinRM.
- `remote-exec`: executes commands/scripts on the remote host over SSH/WinRM.
- `local-exec`: executes commands on the machine **running Terraform** (e.g., CI runner—useful for calling a webhook, registering DNS/Ansible inventory, or triggering a local script).

> **Repo catch ([`Day-5/provisioners.md`](./Day-5/provisioners.md)):** The first two snippets place `provisioner` blocks *outside* the `resource` block, which is invalid HCL. Provisioners must live inside a `resource` block (or `terraform_data`).

### Q2. Why does HashiCorp treat provisioners as a "last resort"?
1. They break Terraform's **declarative model**—Terraform cannot diff or plan arbitrary shell commands.
2. They are **non-idempotent** by default (run only at creation or destroy time).
3. They introduce **network/auth fragility** (opening SSH `22` to `0.0.0.0/0` and managing `~/.ssh/id_rsa` on CI runners, as seen in [`Day-5/main.tf`](./Day-5/main.tf)).
4. **Partial failure taints the resource:** If `remote-exec` fails, Terraform marks the EC2 instance **tainted** and destroys/recreates it on the next `apply`.

### Q3. What are the production-grade alternatives to `Day-5/main.tf`'s Flask provisioning?
- **Immutable golden AMIs:** Bake Python, venv, dependencies, app code, and systemd unit with **Packer**.
- **Bootstrap:** `user_data` / cloud-init (or Launch Template) pulling artifacts from S3/ECR over private network.
- **Fleet configuration:** **Ansible** or **AWS Systems Manager (SSM) Run Command / State Manager** (no inbound port `22`, no static SSH keys).
- **Containerized:** Deploy the Flask app on **ECS/EKS** with **gunicorn**, not `nohup python app.py &`.

### Q4. How do `when = destroy`, `on_failure`, and `self` work in provisioners?
- `when = destroy`: runs only when the resource is destroyed (note: cannot reference other resources that might already be destroyed—use `self.*` attributes only).
- `on_failure = continue | fail`: default is `fail` (marks resource tainted on create failure); `continue` ignores the error.
- `self`: references attributes of the parent resource inside `connection` or `provisioner` blocks (e.g., `self.public_ip`).

### Q5. What replaced `null_resource` (shown in [`Day-5/provisioners.md`](./Day-5/provisioners.md))?
**`terraform_data`** (built into Terraform 1.4+, no `hashicorp/null` provider required). It supports `triggers_replace` (replaces `triggers`), `input`/`output` storage, and works with `replace_triggered_by` in `lifecycle` blocks.

---

## 6. Workspaces & Multi-Environment Strategy (`Day-6`)

### Q1. How do Terraform workspaces work under the hood?
A workspace isolates state files while reusing the same HCL directory:
- `default` workspace -> `s3://<bucket>/<key>`
- Named workspace `dev` -> `s3://<bucket>/env:/dev/<key>`
- Local backend -> `terraform.tfstate.d/<workspace>/terraform.tfstate`

Note: you cannot delete the currently active workspace or the `default` workspace.

### Q2. Compare Terraform Workspaces vs. Separate Directories vs. Terragrunt.

| Approach | Best For | Risks / Trade-offs |
|---|---|---|
| **Workspaces** | Ephemeral feature/PR environments sharing identical topology and backend/account | Same backend bucket, same provider/IAM blast radius by default, easy to run `apply` in wrong workspace, awkward when `prod` diverges from `dev` |
| **Directory-per-env** (`envs/dev`, `envs/prod`) | Long-lived environments needing separate AWS accounts, IAM roles, backend buckets, and version promotion | Slight boilerplate duplication (mitigated by shared versioned modules) |
| **Terragrunt** | Large multi-account/multi-region orgs requiring DRY backend/provider generation and DAG orchestration across stacks | Extra tool/learning curve |

### Q3. Why is the instance sizing map in [`Day-6/main.tf`](./Day-6/main.tf) a subtle bug?
```hcl
default = {
  "dev"   = "t2.nano"
  "stage" = "t2.small"
  "prod"  = "t2.micro" # smaller than stage!
}
```
Also, falling back to `"t2.micro"` on `lookup(..., terraform.workspace, "t2.micro")` silently masks typos in workspace names (e.g., `production` instead of `prod`). **Production fix:** add a `validation {}` block or omit the silent default so an unrecognized workspace fails fast at `plan` time.

### Q4. How do you avoid accidentally applying `dev` tfvars to the `prod` workspace?
- Enforce via CI/CD (never run production applies from laptops).
- Pass explicit partial backend config (`terraform init -backend-config=envs/prod.hcl`) and/or check `terraform.workspace` in a `precondition` or `terraform.tfvars` mapping.
- Prefer separate AWS accounts per environment with isolated IAM execution roles.

### Q5. Can two different workspaces use different AWS accounts?
Technically yes via a map of `workspace -> assume_role_arn` passed to `provider "aws" { assume_role { role_arn = ... } }`, though this still shares the **same state backend bucket and access boundary**—so separate directories + separate state buckets per account is usually cleaner for compliance.

---

## 7. Security & HashiCorp Vault Integration (`Day-7`, `My-activities`)

### Q1. Does `sensitive = true` encrypt or remove secrets from `terraform.tfstate`?
> **CRITICAL repo correction ([`Day-7/01-secure-terraform.md`](./Day-7/01-secure-terraform.md)):** The doc claims *"Terraform will not print its value in the console output **or in the state file**."* **That is FALSE.**

`sensitive = true` **only redacts display in CLI/plan/apply output**. The secret value is **still stored in plaintext in `terraform.tfstate`** (and readable via `terraform show -json` or anyone with S3 read access).

**Modern solutions:**
- **Terraform 1.10+ Ephemeral values** (`ephemeral = true` on variables/outputs, `ephemeral` resource blocks like `ephemeral "vault_kv_secret_v2"`) — excluded from state and plan files.
- **Terraform 1.11+ Write-only arguments** (e.g., `password_wo` + `password_wo_version` on supported resources) — passed to the API without ever persisting in state.

### Q2. Is there a `terraform encrypt` command as claimed in [`Day-7/01-secure-terraform.md`](./Day-7/01-secure-terraform.md)?
No—`terraform encrypt` does not exist, nor does `source = "env://..."` or `value = ...` inside a `variable` block.
- **Env vars:** Prefix with `TF_VAR_<name>`.
- **State encryption:** Rely on backend encryption at rest (S3 SSE-KMS, GCS CMEK, HCP Terraform). Note: **OpenTofu** supports native client-side state encryption (`encryption {}` block), which upstream HashiCorp Terraform does not.

### Q3. What is the security risk of `resource "tls_private_key"` in [`My-activities/1.EC2-instance-creation.md`](./My-activities/1.EC2-instance-creation.md)?
`tls_private_key` writes the generated **RSA private key in plaintext directly into `terraform.tfstate`**. Anyone who can read state can SSH into the instance. In production, generate keys out-of-band (or use AWS SSM Session Manager / EC2 Instance Connect with no static SSH keys at all).

### Q4. Identify every security issue in [`Day-7/main.tf`](./Day-7/main.tf) and [`Day-7/02-vault-integration.md`](./Day-7/02-vault-integration.md).
1. **Hardcoded Vault `role_id` and `secret_id`** committed directly in plaintext HCL.
2. **Unencrypted HTTP (`http://<public-ip>:8200`)** exposing Vault API & AppRole login over the public internet.
3. **Secret leaked to EC2 tag:** `Secret = data.vault_kv_secret_v2.example.data["username"]` writes the secret into AWS EC2 tags (visible in Console, CloudTrail, `DescribeInstances`, and plaintext state).
4. **Vault `-dev` mode:** In-memory, unsealed, HTTP-only, prints root token—never for production.
5. **Overly broad Vault policy:** `path "*" { capabilities = ["list", "read"] }` grants read across all paths instead of scoping strictly to the required mount (`my-key-value/data/test-secret1`).
6. **Policy/mount mismatch:** The policy allows `secrets/data/*`, `kv/data/*`, `secret/data/*`, whereas `main.tf` reads from `mount = "my-key-value"`.

### Q5. How should Terraform authenticate to Vault in production CI/CD instead of static AppRole `secret_id`?
Avoid long-lived `role_id`/`secret_id` in code or env vars. Use **identity-based auth**:
- **AWS runners / EC2 / EKS:** Vault AWS IAM Auth method (STS signed request) or Kubernetes Auth.
- **GitHub Actions / GitLab CI:** Vault **JWT / OIDC Auth** bound to specific repo, branch, and environment claims.
- Use **dynamic secrets** (e.g., Vault AWS/DB secret engines generating short-lived credentials per run) instead of static KV entries where possible.

### Q6. What is `skip_child_token = true` in the Vault provider block?
By default, Terraform creates a short-lived child token from the authenticated Vault token for the run. Setting `skip_child_token = true` reuses the original auth token directly—useful when the role lacks `auth/token/create` permission (note `token_num_uses` must be sufficient for all API calls during the run).

### Q7. How do `vault_kv_secret_v2` and `vault_generic_secret` differ?
- `vault_kv_secret_v2` is the dedicated data source for **KV Secrets Engine v2** (explicitly separates `mount` and `name`, handles `/data/` pathing and versioning metadata cleanly).
- `vault_generic_secret` is legacy and works awkwardly with KV v2 paths (requires manually inserting `/data/`).

### Q8. What automated security checks do you run on Terraform in CI/CD?
- **Static IaC scanning:** `trivy config` (successor to `tfsec`) or `checkov` (detects open `0.0.0.0/0` SG ingress, unencrypted S3/EBS, IMDSv1, etc.).
- **Policy as Code:** **OPA / Conftest** (or Sentinel in HCP Terraform) evaluated against `terraform show -json tfplan` to enforce org guardrails (allowed regions, mandatory tags, approved instance types).
- **Secret scanning:** `gitleaks` / `trufflehog` in pre-commit and PR checks (would immediately catch hardcoded Vault `secret_id` in [`Day-7/main.tf`](./Day-7/main.tf)).

---

## 8. Migration, Import & Drift Detection (`Day-8`)

### Q1. Compare `terraform import` CLI vs. declarative `import {}` blocks (Terraform 1.5+).
- **CLI (`terraform import addr id`):** Imperatively modifies state immediately—not reviewable in a PR plan, requires manually writing matching HCL first.
- **Declarative `import {}` block:** Defined in `.tf` files, previewed during `terraform plan`, executed during `terraform apply`, supports bulk `for_each` (Terraform 1.7+), and pairs with `terraform plan -generate-config-out=generated_resources.tf` to scaffold HCL.

> **Repo catch ([`Day-8/Scenarios.md`](./Day-8/Scenarios.md)):** It defines an `import {}` block, runs `-generate-config-out`, *and* then runs `terraform import` manually. That second CLI command is redundant—once the `import {}` block and generated HCL exist, running `terraform apply` performs the import cleanly. Remove the `import {}` block after apply (optional, or keep briefly for audit).

### Q2. What is configuration drift, and why should you NOT run `terraform refresh` in a cron job?
> **Repo catch ([`Day-8/Scenarios.md`](./Day-8/Scenarios.md)):** Suggests running `terraform refresh` via cron. `terraform refresh` is **deprecated** because it silently overwrites state with live changes (and if an API hiccup or accidental deletion occurs, it can wipe resources from state without confirmation).

**Production approach:** Run **`terraform plan -refresh-only -detailed-exitcode`** (or `terraform plan -detailed-exitcode`) in a scheduled read-only pipeline:
- Exit code `0`: no changes / no drift.
- Exit code `1`: error.
- Exit code `2`: **drift detected** -> trigger Slack/PagerDuty alert and open a reconciliation ticket.

```bash
#!/usr/bin/env bash
set -euo pipefail

rc=0
terraform plan -refresh-only -input=false -lock-timeout=5m -detailed-exitcode || rc=$?
case "$rc" in
  0) echo "No drift detected." ;;
  2) echo "Drift detected; alert on-call / post PR comment." >&2; exit 2 ;;
  *) echo "Terraform plan failed (exit ${rc})." >&2; exit "$rc" ;;
esac
```

### Q3. How do you detect drift in real time rather than polling?
Stream **AWS CloudTrail** management events -> **EventBridge** rule matching mutations (`Modify*`, `Delete*`, `CreateTags`, etc.) filtering out the Terraform CI/CD IAM Role ARN -> **Lambda** checking if the resource carries a `ManagedBy=Terraform` tag -> alert via **SNS/Slack/PagerDuty**. Pair with preventive IAM/SCP guardrails making console access read-only for engineers in production.

### Q4. Explain the four key `lifecycle` meta-arguments.
- `create_before_destroy = true`: avoids downtime by spinning up the replacement before tearing down the old resource (watch for unique name constraints—use `name_prefix`).
- `prevent_destroy = true`: aborts plans that would destroy critical stateful resources (RDS, KMS keys, S3 state buckets).
- `ignore_changes = [tags, desired_capacity]`: prevents Terraform from reverting attributes legitimately managed outside TF (e.g., ASG scaling, corporate taggers).
- `replace_triggered_by = [terraform_data.cert_hash]`: forces replacement when an upstream attribute/resource changes.

### Q5. Someone manually deleted a Terraform-managed EC2 instance in the AWS Console. What happens on the next `plan` / `apply`?
During refresh, Terraform calls `DescribeInstances`, sees the resource no longer exists, removes it from the proposed state in memory, and plans `1 to add` to recreate it to match the desired HCL configuration.

### Q6. Should you auto-remediate drift with `terraform apply -auto-approve` on a schedule?
Generally **no** for production. Auto-remediation can fight legitimate emergency break-glass mitigations during an incident (e.g., reverting a manual SG block or scaling change). Prefer **detect + alert** (with fast PR approval for reconciliation).

---

## 9. Repo Code-Review & Bug-Hunt Table

Real issues directly present in this repository—great talking points if asked *"walk me through a Terraform PR review"*:

| File | Issue / Anti-Pattern | Risk / Impact | Fix |
|---|---|---|---|
| [`Day-2/03-multiple-regions.md`](./Day-2/03-multiple-regions.md) | Quoted `provider = "aws.us-east-1"` | Legacy TF 0.11 syntax error in modern HCL | Unquoted `provider = aws.us_east_1` |
| [`Day-2/09-builtin-functions.md`](./Day-2/09-builtin-functions.md) | Uses `map(var.keys, var.values)` | Removed in TF 0.12+ | Use `zipmap(keys, values)` or map literals |
| [`Day-2/PROJECT-vpc-with-ec2/main.tf`](./Day-2/PROJECT-vpc-with-ec2/main.tf) | Shared SG for ALB & EC2; SSH `0.0.0.0/0`; `base64encode(file(...))` without `path.module`; duplicate instances | Blast radius, brute-force exposure, brittle path resolution | Separate chained SGs, SSM, private subnets, `user_data = file("${path.module}/...")`, `for_each`/ASG |
| [`Day-2/PROJECT-vpc-with-ec2/userdata.sh`](./Day-2/PROJECT-vpc-with-ec2/userdata.sh) | IMDSv1 curl; no `set -euo pipefail` | SSRF credential theft risk; silent partial boot failures | Enforce IMDSv2 token + strict bash error handling |
| [`Day-3/modules/S3/outputs.tf`](./Day-3/modules/S3/outputs.tf) & `variables.tf` | Copy-pasted EC2 output/variables | Module fails `validate` / `plan` | Define `bucket_name`, `environment`; output bucket `id`/`arn` |
| [`Day-3/modules/ec2_instance/main.tf`](./Day-3/modules/ec2_instance/main.tf) | Embedded `provider` block + missing `var.aws_region` | Fails validation; blocks `for_each`/`count`/`depends_on` on module | Remove `provider` block; pass from root module |
| [`Day-4/backend.tf`](./Day-4/backend.tf) & [`Day-4/main.tf`](./Day-4/main.tf) | Missing `encrypt = true`; backend created in same root module; DynamoDB locking | Unencrypted state risk; chicken-and-egg bootstrap | Separate bootstrap stack, SSE-KMS, versioning, `use_lockfile = true` (TF 1.10+) |
| [`Day-4/statefile_scenarios.md`](./Day-4/statefile_scenarios.md) | Claims state is "JSON or HCL" | Factually inaccurate | State is always JSON |
| [`Day-5/main.tf`](./Day-5/main.tf) & `provisioners.md` | SSH `0.0.0.0/0`, `remote-exec`, `null_resource`, provisioners outside resource block | Non-idempotent, taint on failure, invalid HCL example | Packer / cloud-init / SSM + `terraform_data` |
| [`Day-6/main.tf`](./Day-6/main.tf) | `prod = "t2.micro"` < `stage = "t2.small"`; silent fallback | Undersized prod; hides workspace typos | Validate workspace & right-size prod |
| [`Day-7/01-secure-terraform.md`](./Day-7/01-secure-terraform.md) | Claims `sensitive = true` omits secrets from state; cites `terraform encrypt` | False sense of security; non-existent CLI command | Clarify plaintext state; use ephemeral/write-only + KMS backend |
| [`Day-7/main.tf`](./Day-7/main.tf) | Hardcoded `role_id`/`secret_id`, HTTP `:8200`, secret in EC2 tag | Credential compromise & secret leakage in AWS/state | OIDC/IAM Vault auth, TLS, ephemeral/runtime injection, rotate leaked creds |
| [`Day-8/Scenarios.md`](./Day-8/Scenarios.md) | Redundant CLI `import` after `import {}`; cron `terraform refresh` | Unnecessary step; silent state mutation | Use `import {}` + `apply`; drift cron with `plan -refresh-only -detailed-exitcode` |
| [`My-activities/1.EC2-instance-creation.md`](./My-activities/1.EC2-instance-creation.md) | `tls_private_key` in state; unquoted `key_name = first-ec2`; missing `tls` in `required_providers` | Private key leaked in state; HCL syntax error | Use SSM or external keys; quote `"first-ec2"`; declare `hashicorp/tls` |
| [`terraform-yamls.md`](./terraform-yamls.md) | Calls HCL "YAML"; uses `security_groups = ["default"]` | Terminology error; VPC SG drift bug | HCL != YAML; use `vpc_security_group_ids` |

---

## 10. Senior Scenario-Based & CI/CD Questions

### Q1. You are upgrading the AWS provider from `5.11.0` ([`Day-2/PROJECT-vpc-with-ec2/provider.tf`](./Day-2/PROJECT-vpc-with-ec2/provider.tf)) to `6.38.0` ([`My-activities/1.EC2-instance-creation.md`](./My-activities/1.EC2-instance-creation.md)). How do you do it safely?
1. Read the AWS provider v6 upgrade guide for breaking changes (removed arguments, renamed resources, default region/behavior shifts).
2. Pin in a non-prod branch/account first; run `terraform init -upgrade` and commit the updated `.terraform.lock.hcl`.
3. Inspect `terraform plan` carefully—**never** accept unexpected resource replacements/destroys (use `moved`/`import`/`ignore_changes` or adjust arguments).
4. Promote through dev -> stage -> prod via PR-reviewed plans, ensuring state backup/versioning is active beforehand.

### Q2. A single monolith `terraform.tfstate` manages VPC, RDS, EKS, and 80 microservices. Why is this bad, and how do you decompose it?
**Risks:** slow `plan`/`apply` (API rate limits), huge blast radius (one bad change locks or breaks everything), high team lock contention, bloated state secrets exposure.
**Decomposition:** split by **lifecycle & blast radius** into layered root modules with separate state keys:
1. `01-networking` (VPC, subnets, NAT, TGW — rarely changes)
2. `02-data` (RDS, S3, KMS — stateful, `prevent_destroy = true`)
3. `03-platform` (EKS, ALB, ingress, observability)
4. `04-apps/<service>` (per-team, frequent deploys)

### Q3. How do you delete a non-empty S3 bucket managed by Terraform cleanly?
Normally AWS rejects deleting a non-empty bucket. Either empty/version-purge it via CLI before destroy, or (only for ephemeral non-prod buckets) set `force_destroy = true` on `aws_s3_bucket` (never leave `force_destroy = true` enabled in production!).

### Q4. How do you design a production Terraform GitOps CI/CD pipeline?
- **On Pull Request:** `fmt -check`, `validate`, `trivy`/`checkov`, `tflint`, `gitleaks`, `terraform plan -out=tfplan` (read-only IAM role where feasible, or scoped lock/plan role), post plan diff + OPA policy result as PR comment (e.g., Atlantis, GitHub Actions, Spacelift/HCP Terraform).
- **On Merge to `main`:** Require branch protection + reviewer approval + passing checks; apply the exact saved/verified plan using OIDC-assumed apply role with concurrency groups (`cancel-in-progress: false` so applies never get killed mid-flight!).
- **Scheduled:** Daily/hourly `plan -refresh-only -detailed-exitcode` drift detection alerting Slack/PagerDuty.

### Q5. `terraform plan` shows `forces replacement` on a live production RDS instance or EC2 behind an ALB. What do you do?
Stop—do **not** apply blindly.
1. Inspect *which exact attribute* triggered replacement (`# forces replacement`).
2. Check if it's an unintended drift/provider upgrade diff (`ignore_changes` if harmless) or a legitimate immutable change (e.g., AMI, subnet, KMS key, identifier).
3. For zero-downtime replacement of stateless compute: enable `create_before_destroy = true`, use ASG Instance Refresh / Launch Templates, and confirm health checks drain cleanly.
4. For stateful RDS: snapshot first, spin up a new instance or Blue/Green Deployment, verify replication/cutover, update DNS/connection strings, then decommission the old instance.

### Q6. You need to rename a Terraform resource block from `aws_instance.web` to `aws_instance.app` without downtime. What are your options?
1. **Preferred (Terraform 1.1+):** Add a `moved { from = aws_instance.web  to = aws_instance.app }` block, run `plan` (confirm `0 to add, 0 to change, 0 to destroy` — only `moved` action), apply, then remove the `moved` block in a follow-up PR.
2. **Legacy CLI:** `terraform state mv aws_instance.web aws_instance.app` (imperative, not PR-tracked—avoid when `moved` works).
