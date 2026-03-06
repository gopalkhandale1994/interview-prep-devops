# Terraform: Small Modules for Interview + Secrets Management

---

## 1️⃣ TERRAFORM BASICS FOR INTERVIEW

### What is Terraform?

```
Terraform = Infrastructure as Code (IaC)
├── Write infrastructure in HCL (HashiCorp Configuration Language)
├── Version control infrastructure (Git)
├── Reproducible deployments
├── Automated provisioning
└── Can manage AWS, Azure, GCP, Kubernetes, etc.

Benefits:
✓ Declarative (describe desired state, Terraform does it)
✓ Idempotent (safe to run multiple times)
✓ Version controlled (audit trail)
✓ Reusable modules
✓ Plan before apply (preview changes)
```

---

## 2️⃣ SIMPLE TERRAFORM MODULE: VPC

### Module Structure

```
terraform/
├── modules/
│   └── vpc/                    # Module directory
│       ├── main.tf             # Main resources
│       ├── variables.tf        # Input variables
│       ├── outputs.tf          # Output values
│       └── locals.tf           # Local variables
├── environments/
│   ├── dev/
│   │   └── terraform.tfvars    # Dev environment values
│   └── prod/
│       └── terraform.tfvars    # Prod environment values
├── main.tf                      # Root module (uses modules)
├── variables.tf
├── outputs.tf
├── terraform.tfvars
└── .gitignore
```

---

### Module 1: VPC Module

**modules/vpc/main.tf**

```hcl
# VPC
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name        = var.vpc_name
    Environment = var.environment
  }
}

# Public Subnets
resource "aws_subnet" "public" {
  count                   = length(var.public_subnet_cidrs)
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.public_subnet_cidrs[count.index]
  availability_zone       = var.availability_zones[count.index]
  map_public_ip_on_launch = true

  tags = {
    Name        = "${var.vpc_name}-public-${count.index + 1}"
    Environment = var.environment
  }
}

# Private Subnets
resource "aws_subnet" "private" {
  count             = length(var.private_subnet_cidrs)
  vpc_id            = aws_vpc.main.id
  cidr_block        = var.private_subnet_cidrs[count.index]
  availability_zone = var.availability_zones[count.index]

  tags = {
    Name        = "${var.vpc_name}-private-${count.index + 1}"
    Environment = var.environment
  }
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name        = "${var.vpc_name}-igw"
    Environment = var.environment
  }
}

# Elastic IP for NAT Gateway
resource "aws_eip" "nat" {
  domain = "vpc"

  tags = {
    Name        = "${var.vpc_name}-nat-eip"
    Environment = var.environment
  }

  depends_on = [aws_internet_gateway.main]
}

# NAT Gateway (for private subnets)
resource "aws_nat_gateway" "main" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public[0].id

  tags = {
    Name        = "${var.vpc_name}-nat"
    Environment = var.environment
  }

  depends_on = [aws_internet_gateway.main]
}

# Route Table - Public
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }

  tags = {
    Name        = "${var.vpc_name}-public-rt"
    Environment = var.environment
  }
}

# Route Table Association - Public
resource "aws_route_table_association" "public" {
  count          = length(aws_subnet.public)
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

# Route Table - Private
resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main.id
  }

  tags = {
    Name        = "${var.vpc_name}-private-rt"
    Environment = var.environment
  }
}

# Route Table Association - Private
resource "aws_route_table_association" "private" {
  count          = length(aws_subnet.private)
  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private.id
}
```

**modules/vpc/variables.tf**

```hcl
variable "vpc_name" {
  description = "Name of the VPC"
  type        = string
  default     = "main-vpc"
}

variable "environment" {
  description = "Environment (dev, staging, prod)"
  type        = string
  default     = "dev"
}

variable "vpc_cidr" {
  description = "VPC CIDR block"
  type        = string
  default     = "10.0.0.0/16"
}

variable "public_subnet_cidrs" {
  description = "CIDR blocks for public subnets"
  type        = list(string)
  default     = ["10.0.1.0/24", "10.0.2.0/24"]
}

variable "private_subnet_cidrs" {
  description = "CIDR blocks for private subnets"
  type        = list(string)
  default     = ["10.0.10.0/24", "10.0.11.0/24"]
}

variable "availability_zones" {
  description = "Availability zones"
  type        = list(string)
  default     = ["us-east-1a", "us-east-1b"]
}
```

**modules/vpc/outputs.tf**

```hcl
output "vpc_id" {
  description = "VPC ID"
  value       = aws_vpc.main.id
}

output "public_subnet_ids" {
  description = "Public subnet IDs"
  value       = aws_subnet.public[*].id
}

output "private_subnet_ids" {
  description = "Private subnet IDs"
  value       = aws_subnet.private[*].id
}

output "nat_gateway_ip" {
  description = "NAT Gateway Elastic IP"
  value       = aws_eip.nat.public_ip
}
```

---

### Module 2: EC2 Security Group

**modules/security_group/main.tf**

```hcl
resource "aws_security_group" "main" {
  name_prefix = "${var.name}-"
  vpc_id      = var.vpc_id
  description = var.description

  tags = {
    Name        = var.name
    Environment = var.environment
  }
}

# Ingress rules
resource "aws_security_group_rule" "ingress" {
  for_each = var.ingress_rules

  type              = "ingress"
  from_port         = each.value.from_port
  to_port           = each.value.to_port
  protocol          = each.value.protocol
  cidr_blocks       = each.value.cidr_blocks
  security_group_id = aws_security_group.main.id
}

# Egress rules
resource "aws_security_group_rule" "egress" {
  for_each = var.egress_rules

  type              = "egress"
  from_port         = each.value.from_port
  to_port           = each.value.to_port
  protocol          = each.value.protocol
  cidr_blocks       = each.value.cidr_blocks
  security_group_id = aws_security_group.main.id
}
```

**modules/security_group/variables.tf**

```hcl
variable "name" {
  description = "Name of security group"
  type        = string
}

variable "vpc_id" {
  description = "VPC ID"
  type        = string
}

variable "environment" {
  description = "Environment"
  type        = string
}

variable "description" {
  description = "Security group description"
  type        = string
  default     = "Security group"
}

variable "ingress_rules" {
  description = "Ingress rules"
  type = map(object({
    from_port   = number
    to_port     = number
    protocol    = string
    cidr_blocks = list(string)
  }))
  default = {}
}

variable "egress_rules" {
  description = "Egress rules"
  type = map(object({
    from_port   = number
    to_port     = number
    protocol    = string
    cidr_blocks = list(string)
  }))
  default = {
    allow_all = {
      from_port   = 0
      to_port     = 0
      protocol    = "-1"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }
}
```

**modules/security_group/outputs.tf**

```hcl
output "security_group_id" {
  description = "Security group ID"
  value       = aws_security_group.main.id
}
```

---

### Root Module: Use Both

**main.tf**

```hcl
terraform {
  required_version = ">= 1.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }

  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}

provider "aws" {
  region = var.aws_region
}

# VPC Module
module "vpc" {
  source = "./modules/vpc"

  vpc_name             = var.vpc_name
  environment          = var.environment
  vpc_cidr             = var.vpc_cidr
  public_subnet_cidrs  = var.public_subnet_cidrs
  private_subnet_cidrs = var.private_subnet_cidrs
  availability_zones   = var.availability_zones
}

# Security Group Module
module "app_security_group" {
  source = "./modules/security_group"

  name        = "app-sg"
  vpc_id      = module.vpc.vpc_id
  environment = var.environment

  ingress_rules = {
    http = {
      from_port   = 80
      to_port     = 80
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
    https = {
      from_port   = 443
      to_port     = 443
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
    app = {
      from_port   = 3000
      to_port     = 3000
      protocol    = "tcp"
      cidr_blocks = ["10.0.0.0/16"]
    }
  }
}

module "db_security_group" {
  source = "./modules/security_group"

  name        = "db-sg"
  vpc_id      = module.vpc.vpc_id
  environment = var.environment

  ingress_rules = {
    postgres = {
      from_port   = 5432
      to_port     = 5432
      protocol    = "tcp"
      cidr_blocks = ["10.0.0.0/16"]
    }
  }
}
```

**variables.tf**

```hcl
variable "aws_region" {
  description = "AWS region"
  type        = string
  default     = "us-east-1"
}

variable "environment" {
  description = "Environment name"
  type        = string
  default     = "dev"
}

variable "vpc_name" {
  description = "VPC name"
  type        = string
  default     = "main-vpc"
}

variable "vpc_cidr" {
  description = "VPC CIDR"
  type        = string
  default     = "10.0.0.0/16"
}

variable "public_subnet_cidrs" {
  description = "Public subnet CIDRs"
  type        = list(string)
  default     = ["10.0.1.0/24", "10.0.2.0/24"]
}

variable "private_subnet_cidrs" {
  description = "Private subnet CIDRs"
  type        = list(string)
  default     = ["10.0.10.0/24", "10.0.11.0/24"]
}

variable "availability_zones" {
  description = "Availability zones"
  type        = list(string)
  default     = ["us-east-1a", "us-east-1b"]
}
```

**outputs.tf**

```hcl
output "vpc_id" {
  description = "VPC ID"
  value       = module.vpc.vpc_id
}

output "public_subnet_ids" {
  description = "Public subnet IDs"
  value       = module.vpc.public_subnet_ids
}

output "private_subnet_ids" {
  description = "Private subnet IDs"
  value       = module.vpc.private_subnet_ids
}

output "app_security_group_id" {
  description = "App security group ID"
  value       = module.app_security_group.security_group_id
}

output "db_security_group_id" {
  description = "Database security group ID"
  value       = module.db_security_group.security_group_id
}
```

---

### Environment-Specific Configuration

**environments/dev/terraform.tfvars**

```hcl
environment             = "dev"
vpc_name               = "dev-vpc"
vpc_cidr               = "10.0.0.0/16"
public_subnet_cidrs    = ["10.0.1.0/24"]
private_subnet_cidrs   = ["10.0.10.0/24"]
availability_zones     = ["us-east-1a"]
```

**environments/prod/terraform.tfvars**

```hcl
environment             = "prod"
vpc_name               = "prod-vpc"
vpc_cidr               = "10.1.0.0/16"
public_subnet_cidrs    = ["10.1.1.0/24", "10.1.2.0/24", "10.1.3.0/24"]
private_subnet_cidrs   = ["10.1.10.0/24", "10.1.11.0/24", "10.1.12.0/24"]
availability_zones     = ["us-east-1a", "us-east-1b", "us-east-1c"]
```

---

### Deploying Different Environments

```bash
# Deploy to dev
terraform plan -var-file=environments/dev/terraform.tfvars
terraform apply -var-file=environments/dev/terraform.tfvars

# Deploy to prod
terraform plan -var-file=environments/prod/terraform.tfvars
terraform apply -var-file=environments/prod/terraform.tfvars
```

---

## 3️⃣ MANAGING TERRAFORM STATE

### Local State (Development Only)

```
❌ Don't use in production!

Problems:
├── State file on laptop (lost if laptop dies)
├── No locking (multiple people can modify)
├── No version history
└── Secrets in plain text
```

---

### Remote State: S3 + DynamoDB (Best Practice)

**backend-config.hcl**

```hcl
bucket         = "my-terraform-state"
key            = "prod/terraform.tfstate"
region         = "us-east-1"
encrypt        = true
dynamodb_table = "terraform-locks"
```

**main.tf**

```hcl
terraform {
  backend "s3" {}  # Configuration in backend-config.hcl
}
```

**Setup S3 + DynamoDB:**

```bash
# 1. Create S3 bucket
aws s3api create-bucket --bucket my-terraform-state

# 2. Enable versioning
aws s3api put-bucket-versioning \
  --bucket my-terraform-state \
  --versioning-configuration Status=Enabled

# 3. Enable encryption
aws s3api put-bucket-encryption \
  --bucket my-terraform-state \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "AES256"
      }
    }]
  }'

# 4. Block public access
aws s3api put-public-access-block \
  --bucket my-terraform-state \
  --public-access-block-configuration \
  "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

# 5. Create DynamoDB table for locking
aws dynamodb create-table \
  --table-name terraform-locks \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5

# 6. Initialize Terraform with backend
terraform init -backend-config=backend-config.hcl
```

---

## 4️⃣ TERRAFORM SECRETS MANAGEMENT

### Problem: Hardcoded Secrets

```hcl
# ❌ BAD - Never do this!
resource "aws_db_instance" "postgres" {
  allocated_storage    = 20
  db_name              = "mydb"
  engine               = "postgres"
  engine_version       = "13.7"
  instance_class       = "db.t3.micro"
  username             = "admin"
  password             = "SuperSecretPassword123"  # ❌ Hardcoded!
  skip_final_snapshot  = true
}

# ❌ This appears in:
# - Git history (forever)
# - Terraform state file
# - AWS CloudTrail logs
# - Team's eyes
```

---

### Solution 1: AWS Secrets Manager

```hcl
# ✅ GOOD - Retrieve from Secrets Manager

data "aws_secretsmanager_secret_version" "db_password" {
  secret_id = "db-password"
}

locals {
  db_password = jsondecode(data.aws_secretsmanager_secret_version.db_password.secret_string)["password"]
}

resource "aws_db_instance" "postgres" {
  allocated_storage    = 20
  db_name              = "mydb"
  engine               = "postgres"
  engine_version       = "13.7"
  instance_class       = "db.t3.micro"
  username             = "admin"
  password             = local.db_password  # ✅ From Secrets Manager
  skip_final_snapshot  = true
}

# Create secret in AWS (one-time)
# aws secretsmanager create-secret \
#   --name db-password \
#   --secret-string '{"password":"SecurePassword123"}'
```

---

### Solution 2: Environment Variables

```hcl
# ✅ From environment variables

variable "db_password" {
  description = "Database password"
  type        = string
  sensitive   = true  # Prevents logging
}

resource "aws_db_instance" "postgres" {
  allocated_storage    = 20
  db_name              = "mydb"
  engine               = "postgres"
  engine_version       = "13.7"
  instance_class       = "db.t3.micro"
  username             = "admin"
  password             = var.db_password
  skip_final_snapshot  = true
}

# Deploy with env var
export TF_VAR_db_password="SecurePassword123"
terraform apply
```

---

### Solution 3: Terraform Cloud/Enterprise (Best for Teams)

```hcl
terraform {
  cloud {
    organization = "my-org"
    
    workspaces {
      name = "dev"
    }
  }
}

# Secrets stored in Terraform Cloud UI (encrypted)
# Never exposed in CLI or state files
```

**Terraform Cloud UI:**
```
Organization Settings
  → Workspaces → dev
    → Variables → Set variables
      Name: db_password
      Value: SecurePassword123
      ✓ Sensitive (hidden from UI)
```

---

### Solution 4: HashiCorp Vault (Enterprise)

```hcl
provider "vault" {
  address = "https://vault.company.com:8200"
}

data "vault_generic_secret" "db_creds" {
  path = "secret/data/database/postgres"
}

resource "aws_db_instance" "postgres" {
  allocated_storage    = 20
  db_name              = "mydb"
  engine               = "postgres"
  engine_version       = "13.7"
  instance_class       = "db.t3.micro"
  username             = data.vault_generic_secret.db_creds.data["username"]
  password             = data.vault_generic_secret.db_creds.data["password"]
  skip_final_snapshot  = true
}
```

---

### Complete Example: RDS with Secrets Manager

```hcl
# variables.tf
variable "db_name" {
  description = "Database name"
  type        = string
  default     = "myapp"
}

variable "db_username" {
  description = "Database username"
  type        = string
  default     = "postgres"
  sensitive   = true
}

variable "db_password" {
  description = "Database password"
  type        = string
  sensitive   = true
}

# main.tf
resource "random_password" "db_password" {
  length  = 32
  special = true
}

# Store secret in AWS Secrets Manager
resource "aws_secretsmanager_secret" "db_password" {
  name_prefix             = "db-password-"
  recovery_window_in_days = 7  # Can recover if deleted

  tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

resource "aws_secretsmanager_secret_version" "db_password" {
  secret_id = aws_secretsmanager_secret.db_password.id
  secret_string = jsonencode({
    username = var.db_username
    password = var.db_password != "" ? var.db_password : random_password.db_password.result
  })
}

# RDS Instance
resource "aws_db_instance" "postgres" {
  identifier     = "myapp-db"
  allocated_storage = 100
  storage_type   = "gp3"
  engine         = "postgres"
  engine_version = "15.0"
  instance_class = "db.t3.medium"

  db_name  = var.db_name
  username = var.db_username
  password = var.db_password != "" ? var.db_password : random_password.db_password.result

  # Security
  multi_az               = true
  storage_encrypted      = true
  kms_key_id             = aws_kms_key.rds.arn
  backup_retention_period = 30
  skip_final_snapshot    = false
  final_snapshot_identifier = "myapp-db-final-snapshot"

  # Network
  db_subnet_group_name   = aws_db_subnet_group.default.name
  vpc_security_group_ids = [aws_security_group.rds.id]
  publicly_accessible    = false

  # Monitoring
  enabled_cloudwatch_logs_exports = ["postgresql"]
  monitoring_interval = 60
  monitoring_role_arn = aws_iam_role.rds_monitoring.arn

  tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

# outputs.tf
output "db_endpoint" {
  description = "Database endpoint"
  value       = aws_db_instance.postgres.endpoint
}

output "db_secret_arn" {
  description = "Secrets Manager ARN"
  value       = aws_secretsmanager_secret.db_password.arn
}
```

**Deploy with secrets:**

```bash
# Option 1: Pass password via env var
export TF_VAR_db_password=$(openssl rand -base64 32)
terraform apply

# Option 2: Use Terraform Cloud (stored securely)
terraform apply

# Option 3: Use AWS Secrets Manager (recommended)
# Secret created automatically, no password input needed
terraform apply
```

---

## 5️⃣ TERRAFORM BEST PRACTICES

### .gitignore (Never commit secrets!)

```
# .gitignore
terraform.tfstate
terraform.tfstate.backup
*.tfstate
*.tfstate.*
*.tfvars
!example.tfvars
.terraform/
.terraform.lock.hcl
crash.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
.env
.env.*.local
```

---

### State File Protection

```hcl
# Enable all protections
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true          # ✓ Encrypt state
    dynamodb_table = "terraform-locks"  # ✓ Lock state
  }
}

# S3 bucket policy: Only Terraform user can access
resource "aws_s3_bucket_policy" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Principal = {
          AWS = "arn:aws:iam::ACCOUNT:role/terraform-role"
        }
        Action   = "s3:*"
        Resource = [
          aws_s3_bucket.terraform_state.arn,
          "${aws_s3_bucket.terraform_state.arn}/*"
        ]
      },
      # Deny unencrypted uploads
      {
        Effect = "Deny"
        Principal = "*"
        Action = "s3:PutObject"
        Resource = "${aws_s3_bucket.terraform_state.arn}/*"
        Condition = {
          StringNotEquals = {
            "s3:x-amz-server-side-encryption" = "AES256"
          }
        }
      }
    ]
  })
}
```

---

### Sensitive Output

```hcl
# Don't expose secrets in output
output "db_password" {
  value = aws_db_instance.postgres.password
  sensitive = true  # Hides in CLI output
}

# Or don't output at all
# output "db_password" {
#   value = "Stored in Secrets Manager: ${aws_secretsmanager_secret.db_password.arn}"
# }
```

---

### Code Quality & Validation

```bash
# Format code
terraform fmt -recursive

# Validate syntax
terraform validate

# Check for security issues
tfsec .

# Lint code
tflint

# Plan and save for review
terraform plan -out=tfplan
terraform show tfplan > plan.txt
# Review plan before applying
terraform apply tfplan
```

---

### CI/CD Integration

**GitHub Actions Example:**

```yaml
name: Terraform

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  terraform:
    runs-on: ubuntu-latest
    env:
      AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
      AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

    steps:
    - uses: actions/checkout@v3

    - uses: hashicorp/setup-terraform@v2
      with:
        terraform_version: 1.5.0

    - name: Terraform Format Check
      run: terraform fmt -check -recursive

    - name: Terraform Validate
      run: terraform validate

    - name: Terraform Plan
      run: terraform plan -out=tfplan

    - name: Save Plan
      run: terraform show -json tfplan > tfplan.json

    - name: Comment PR with Plan
      if: github.event_name == 'pull_request'
      uses: actions/github-script@v6
      with:
        script: |
          const plan = require('./tfplan.json');
          github.rest.issues.createComment({
            issue_number: context.issue.number,
            owner: context.repo.owner,
            repo: context.repo.repo,
            body: `## Terraform Plan\n\`\`\`\n${plan.format_version}\n\`\`\``
          })

    - name: Terraform Apply
      if: github.ref == 'refs/heads/main' && github.event_name == 'push'
      run: terraform apply -auto-approve tfplan
```

---

## 6️⃣ TERRAFORM WORKFLOW (How We Manage It)

### Development Workflow

```
Developer creates feature branch
  ↓
git checkout -b feature/add-rds-database
  ↓
Edit Terraform files (modules/rds/main.tf)
  ↓
terraform plan -var-file=environments/dev/terraform.tfvars
  ↓
Review plan output
  ↓
git add, git commit, git push
  ↓
Create Pull Request
  ↓
GitHub Actions runs: fmt, validate, plan
  ↓
Team reviews PR + plan
  ↓
Approve and merge
  ↓
GitHub Actions runs: terraform apply (auto)
  ↓
Changes deployed to infrastructure
```

---

### Team Collaboration

```
Challenges:
├── Multiple people modifying same infrastructure
├── State file conflicts
├── Accidental overwrites
├── Lack of audit trail
└── Manual approval needed for prod

Solutions:
├── Remote state (S3 + DynamoDB locking)
├── Terraform Cloud (managed state)
├── Code review (Pull Requests)
├── CI/CD automation (GitHub Actions)
├── Manual approval gates (for prod)
└── Audit logging (CloudTrail)
```

---

### Common Commands

```bash
# Initialize (download modules, setup backend)
terraform init

# Plan changes (what will Terraform do?)
terraform plan -var-file=environments/prod/terraform.tfvars

# Apply changes (actually make changes)
terraform apply -var-file=environments/prod/terraform.tfvars

# Destroy resources (cleanup)
terraform destroy -var-file=environments/dev/terraform.tfvars

# Import existing resource (bring unmanaged into Terraform)
terraform import aws_instance.example i-1234567890abcdef0

# Show current state
terraform show

# Inspect variable values
terraform console
```

---

## 7️⃣ INTERVIEW ANSWERS

**Q: Explain this small Terraform module**

> This VPC module creates AWS networking infrastructure. It takes variables (CIDR blocks, AZs) and creates VPC, public/private subnets, Internet Gateway, NAT Gateway, and route tables. The module is reusable - I can use it for dev or prod by passing different variables. Outputs VPC ID and subnet IDs for other modules to reference.

**Q: How do you manage state files?**

> Use remote S3 backend with encryption and DynamoDB for locking. This prevents state loss and conflicts when multiple people work on infrastructure. S3 is versioned (recover old states), encrypted (protect secrets), and locked (one person at a time). Never store state locally in production.

**Q: How do you handle secrets in Terraform?**

> Never hardcode secrets in code. Use AWS Secrets Manager (retrieve at apply time), environment variables, or Terraform Cloud (secrets stored securely). Mark sensitive variables with `sensitive = true` to prevent logging. For teams, use Terraform Cloud variables (encrypted, not in code).

**Q: How do you organize Terraform code?**

> Use modules for reusable components (vpc, security_group, rds). Separate environments (dev, staging, prod) with different terraform.tfvars files. Remote backend with S3 + DynamoDB. Version control everything except .tfstate and sensitive values. CI/CD for automated plan/apply.

**Q: What happens if two people terraform apply simultaneously?**

> DynamoDB lock prevents it. First person's apply acquires lock, second person waits. If connection dies, lock auto-releases after timeout. This prevents state corruption and conflicting changes.

**Q: How do you preview changes before applying?**

> Always run `terraform plan` first. Review output carefully. For teams, require PR review. CI/CD runs plan, shows output in PR, requires approval before apply. Never auto-apply without review in production.
