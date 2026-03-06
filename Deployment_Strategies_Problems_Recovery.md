# Deployment Strategies, Problems & Solutions, Disaster Recovery

---

## 1️⃣ DEPLOYMENT STRATEGIES

### A. BLUE-GREEN DEPLOYMENT (Best for Zero Downtime)

**What is it?**
- Blue = current production version running
- Green = new version staged and ready
- Switch traffic instantly from Blue to Green
- If Green fails, switch back to Blue (rollback in seconds)

**How it works:**

```yaml
# Blue (Current - Running)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: blue
  template:
    metadata:
      labels:
        app: myapp
        version: blue
    spec:
      containers:
      - name: myapp
        image: myapp:v1.0.0

---
# Green (New - Staged)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: green
  template:
    metadata:
      labels:
        app: myapp
        version: green
    spec:
      containers:
      - name: myapp
        image: myapp:v1.0.1

---
# Service (Traffic Control)
apiVersion: v1
kind: Service
metadata:
  name: myapp
spec:
  selector:
    app: myapp
    version: blue  # Points to Blue
  ports:
  - port: 80
    targetPort: 3000
```

**Switch traffic from Blue to Green:**

```bash
# Step 1: Deploy Green with new version
kubectl set image deployment/myapp-green \
  myapp=myapp:v1.0.1 \
  -n production

# Step 2: Test Green is healthy
kubectl get pods -n production -l version=green
# All pods should be Running

# Step 3: Check Green endpoints
kubectl get endpoints myapp-green -n production

# Step 4: Run smoke tests on Green
curl http://myapp-green.svc.cluster.local/health
# Should return 200

# Step 5: Switch traffic
kubectl patch service myapp -p '{"spec":{"selector":{"version":"green"}}}'

# Step 6: Monitor Green (watch error rates)
# If errors < 1%: Success!
# If errors > 5%: ROLLBACK

# Step 7: Rollback if needed (instant, <5 seconds)
kubectl patch service myapp -p '{"spec":{"selector":{"version":"blue"}}}'

# Step 8: Investigate what failed in Green
kubectl logs -l version=green
```

**Advantages:**
- ✅ Zero downtime
- ✅ Instant rollback (seconds)
- ✅ Full testing in production environment
- ✅ Easy to rollback

**Disadvantages:**
- ❌ Costs 2x infrastructure (need 2 full stacks)
- ❌ Database schema changes tricky (both versions must be compatible)
- ❌ Temporary high resource usage during switch

**When to use:**
- Critical production apps (can't afford downtime)
- Frequent deployments
- Have extra infrastructure capacity

---

### B. CANARY DEPLOYMENT (Safest for Complex Apps)

**What is it?**
- Deploy to small percentage (5%) of users first
- Monitor for errors
- If no errors, gradually increase to 100%
- If errors detected, rollback automatically

**How it works:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-stable
spec:
  replicas: 19  # 95% of traffic
  template:
    metadata:
      labels:
        app: myapp
        version: v1.0.0
    spec:
      containers:
      - name: myapp
        image: myapp:v1.0.0

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-canary
spec:
  replicas: 1  # 5% of traffic
  template:
    metadata:
      labels:
        app: myapp
        version: v1.0.1
    spec:
      containers:
      - name: myapp
        image: myapp:v1.0.1

---
# Service routes to both
apiVersion: v1
kind: Service
metadata:
  name: myapp
spec:
  selector:
    app: myapp  # Routes to BOTH v1.0.0 and v1.0.1
  ports:
  - port: 80
    targetPort: 3000
```

**Automated Canary Process:**

```groovy
pipeline {
    stages {
        stage('Deploy Canary (5%)') {
            steps {
                sh '''
                    # Deploy new version with 1 replica
                    kubectl set image deployment/myapp-canary \
                      myapp=myapp:v1.0.1 \
                      -n production
                    
                    kubectl rollout status deployment/myapp-canary
                '''
            }
        }

        stage('Monitor Canary (10 minutes)') {
            steps {
                sh '''
                    #!/bin/bash
                    
                    for i in {1..10}; do
                        echo "Monitoring minute $i..."
                        
                        # Get error rate
                        ERROR_RATE=$(curl http://prometheus:9090 \
                          /api/v1/query?query=rate[error_count,5m])
                        
                        P95_LATENCY=$(curl http://prometheus:9090 \
                          /api/v1/query?query=p95[latency,5m])
                        
                        echo "Error Rate: $ERROR_RATE%"
                        echo "P95 Latency: ${P95_LATENCY}ms"
                        
                        # If errors spike, rollback immediately
                        if (( $(echo "$ERROR_RATE > 5" | bc -l) )); then
                            echo "ERROR RATE TOO HIGH! Rolling back..."
                            kubectl set image deployment/myapp-canary \
                              myapp=myapp:v1.0.0 \
                              -n production
                            exit 1
                        fi
                        
                        sleep 60
                    done
                '''
            }
        }

        stage('Increase to 25%') {
            steps {
                sh '''
                    # Scale canary to 5 replicas (25% of traffic)
                    kubectl scale deployment myapp-canary \
                      --replicas=5 \
                      -n production
                    
                    sleep 300  # Monitor 5 more minutes
                '''
            }
        }

        stage('Increase to 50%') {
            steps {
                sh '''
                    kubectl scale deployment myapp-canary \
                      --replicas=10 \
                      -n production
                    
                    sleep 300
                '''
            }
        }

        stage('Final Push (100%)') {
            steps {
                sh '''
                    # Update stable to new version
                    kubectl set image deployment/myapp-stable \
                      myapp=myapp:v1.0.1 \
                      -n production
                    
                    # Scale down canary
                    kubectl scale deployment myapp-canary \
                      --replicas=0 \
                      -n production
                '''
            }
        }
    }
}
```

**Advantages:**
- ✅ Detect issues early (with only 5% users affected)
- ✅ Gradual rollout (safer)
- ✅ Zero downtime
- ✅ Automatic rollback if errors

**Disadvantages:**
- ❌ Slower rollout (30-60 minutes vs instant)
- ❌ Complex monitoring needed
- ❌ Two versions running simultaneously

**When to use:**
- Large applications with many users
- Unknown impact of changes
- Can't afford errors affecting many users

---

### C. ROLLING DEPLOYMENT (Standard, Kubernetes Default)

**What is it?**
- Gradually replace old pods with new ones
- Always have some running during update
- Slowest approach but simplest

**How it works:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 10

  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2       # Max 2 new pods at once
      maxUnavailable: 1 # Max 1 old pod removed at once

  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: myapp:v1.0.1
```

**Timeline:**
```
Minute 0: [Old] [Old] [Old] [Old] [Old] [Old] [Old] [Old] [Old] [Old]

Minute 1: [Old] [Old] [Old] [Old] [Old] [Old] [Old] [Old] [Old] [New] [New]
          (Added 2 new, removed 1 old)

Minute 2: [Old] [Old] [Old] [Old] [Old] [Old] [Old] [Old] [New] [New] [New]

Minute 3: [Old] [Old] [Old] [Old] [Old] [Old] [Old] [New] [New] [New] [New]

...

Minute 10: [New] [New] [New] [New] [New] [New] [New] [New] [New] [New]
           (All pods updated)
```

**Advantages:**
- ✅ Simple (Kubernetes handles it)
- ✅ No extra infrastructure needed
- ✅ Automatic rollback with `kubectl rollout undo`

**Disadvantages:**
- ❌ Slower than Blue-Green
- ❌ Both versions running together (database compatibility needed)
- ❌ Rollback takes time

**When to use:**
- Standard deployments
- When Blue-Green infrastructure not available
- Non-critical apps

---

## 2️⃣ REAL PROBLEMS I FACED & HOW I OVERCAME THEM

### PROBLEM 1: Deployment Cycles Taking 8 Hours (Production Bottleneck)

**Situation:**
- At Tron Softtech, deployments took 8+ hours
- Manual build process
- Multiple approval gates (each person had to manually verify)
- Developers waiting entire day for code to reach production
- Release velocity was terrible

**Root Causes:**
1. No CI/CD automation—everything manual
2. No parallel jobs—everything sequential
3. Manual testing between each stage
4. Unclear approval process
5. Infrastructure provisioning was manual

**What I Did:**

**Phase 1: Automated Build (Week 1)**
```groovy
// Before: Manual shell scripts
# ./build.sh (30 minutes, prone to human error)

// After: Automated Jenkins pipeline
pipeline {
    stages {
        stage('Build') {
            steps {
                sh 'npm ci --only=production'
                sh 'npm run build'
            }
        }
        stage('Test') {
            steps {
                sh 'npm test'
            }
        }
    }
}
// Result: 10 minutes, consistent, no human error
```

**Phase 2: Parallel Execution (Week 2)**
```groovy
pipeline {
    stages {
        stage('Build & Test') {
            parallel {
                stage('Build') {
                    steps { sh 'npm run build' }
                }
                stage('Unit Tests') {
                    steps { sh 'npm test' }
                }
                stage('Lint') {
                    steps { sh 'npm run lint' }
                }
                stage('Security Scan') {
                    steps { sh 'sonar-scanner' }
                }
            }
        }
    }
}
// Result: 15 minutes (was 45+ sequential)
```

**Phase 3: Automated Infrastructure Provisioning (Week 3)**
```terraform
// Before: Manual EC2 creation, manual security group setup
// After: Infrastructure as Code

resource "aws_instance" "app_server" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.medium"
  # ... auto-provisioned with Terraform
}

// Jenkins triggers: terraform apply
```

**Phase 4: Automated Deployment with Health Checks (Week 4)**
```groovy
stage('Deploy & Verify') {
    steps {
        sh '''
            # Deploy
            kubectl set image deployment/myapp myapp=myapp:${BUILD_NUMBER}
            
            # Auto-verify health (not manual!)
            for i in {1..30}; do
                if curl -f http://myapp/health; then
                    echo "✓ Deployment successful"
                    exit 0
                fi
                sleep 10
            done
            
            echo "✗ Health check failed. Rolling back..."
            kubectl rollout undo deployment/myapp
            exit 1
        '''
    }
}
```

**Results:**
- **Before:** 8 hours
- **After:** 1.5 hours
- **Improvement:** 81% reduction!

**Impact:**
- 10-15 deployments/day vs 2-3 per day
- Developers happy (fast feedback)
- Fewer bugs in production (fast rollout = easy fix)
- Revenue impact: Faster feature delivery to customers

---

### PROBLEM 2: 200+ Critical CVEs Not Being Fixed (Security Nightmare)

**Situation:**
- At Aziro, Trivy scans found 200+ critical vulnerabilities
- Developers didn't know about them
- No process to track them
- Security team overwhelmed

**Root Causes:**
1. No automated scanning in pipeline
2. Security checks were manual (done once per quarter)
3. No alerting when vulnerabilities found
4. No clear remediation process
5. Developers unaware of CVE impact

**What I Did:**

**Step 1: Automated Scanning in Pipeline**
```groovy
stage('Security Scan') {
    steps {
        sh '''
            trivy image --format json myapp:${BUILD_NUMBER} > trivy-report.json
            
            # Count critical CVEs
            CRITICAL_COUNT=$(jq '[.Results[].Vulnerabilities[] | select(.Severity=="CRITICAL")] | length' trivy-report.json)
            
            if [ $CRITICAL_COUNT -gt 0 ]; then
                echo "✗ Found $CRITICAL_COUNT critical CVEs"
                exit 1  # BLOCK DEPLOYMENT
            fi
        '''
    }
}
```

**Step 2: Automated Alerts**
```bash
# Slack notification on every CVE
# Jira ticket auto-created for each critical CVE
# Email to dev team

Example Slack:
🚨 SECURITY ALERT
Deployment BLOCKED: 3 critical CVEs found in myapp:v1.2.3
- CVE-2021-12345 (OpenSSL)
- CVE-2021-54321 (libssl)
Action required: Update dependencies
Jira ticket: SECURITY-1234
```

**Step 3: Dependency Scanning & Tracking**
```bash
# Before: Manual npm list and check
# After: Automated with tracking

# Generate SBOM (Software Bill of Materials)
cyclonedx-npm --output-file bom.json

# Track in SonarQube
# Dashboard shows: CVE count, trend, age
```

**Step 4: Automated Remediation Process**
```groovy
// When CVE found:
// 1. Alert sent
// 2. Jira ticket created
// 3. Dev team has 24h (critical) or 7d (high) to fix
// 4. Auto-reminder emails

stage('Verify CVE Fix') {
    steps {
        sh '''
            # After dev fixes, verify
            npm audit  # Should show fixed
            trivy image  # Should show reduced count
        '''
    }
}
```

**Step 5: Metrics & Dashboard**
```
CVE Tracking Dashboard:
- Total CVEs: 200
- Fixed: 195 (97.5%)
- In Progress: 3
- Avg Time to Fix: 3 days
- Target: < 5 days for critical

Trend: ↓ (Improving each week)
```

**Results:**
- **Before:** 200 CVEs, no tracking, fixing took months
- **After:** 195 fixed, 3 in progress, <7 day fix time
- **Improvement:** 97.5% remediation rate, <5 day MTTR

**Impact:**
- Zero security incidents from known CVEs
- Compliance with ISO 27001
- Security team happy
- Customers trust us

---

### PROBLEM 3: Database Schema Change Broke Production (Downtime Incident)

**Situation:**
- At Rapidops, deployed app version expecting new column in database
- DBA deployed schema change separately (not coordinated)
- App tried to access column that didn't exist yet
- Cascading failures, complete outage, 4 hours downtime

**Root Causes:**
1. App deployment ≠ Database deployment timing
2. No coordination between app and DB teams
3. No rollback strategy
4. No staging validation

**What I Did:**

**Step 1: Database Migration Strategy**

```sql
-- Old approach (breaks things):
ALTER TABLE users ADD COLUMN phone VARCHAR(20);

-- New approach (safe):
-- Phase 1: Add column with DEFAULT (backwards compatible)
ALTER TABLE users ADD COLUMN phone VARCHAR(20) DEFAULT '';

-- Phase 2: Deploy app that reads/writes new column
-- Phase 3: Remove DEFAULT (app assumes it exists)
ALTER TABLE users MODIFY COLUMN phone VARCHAR(20) NOT NULL;
```

**Step 2: Coordinated Deployment Process**

```groovy
pipeline {
    stages {
        stage('Pre-Deployment Check') {
            steps {
                sh '''
                    # Verify database is ready
                    # Check if required columns exist
                    mysql -h prod-db.rds.amazonaws.com \
                      -u admin -p${DB_PASSWORD} \
                      -e "DESCRIBE users;" | grep phone
                    
                    if [ $? -ne 0 ]; then
                        echo "✗ Database not ready! Missing phone column"
                        exit 1
                    fi
                '''
            }
        }

        stage('Deploy App') {
            steps {
                // Deploy code that uses new column
            }
        }

        stage('Verify') {
            steps {
                sh '''
                    # Verify app can access column
                    curl http://myapp/api/user/1 | grep phone
                '''
            }
        }
    }
}
```

**Step 3: Backwards Compatibility Testing**

```yaml
# In staging, test:
# 1. Old app + new database (should work with defaults)
# 2. New app + new database (should work with new columns)
# 3. New app + old database (should fail gracefully)

Test Checklist:
✓ Old version can run with new schema
✓ New version can run with new schema
✓ Rollback: Old version works with old schema
```

**Step 4: Automated Rollback Strategy**

```bash
# If deployment fails:
# 1. Rollback application
# 2. Don't touch database (it's compatible with both)
# 3. Investigate

# Database-only issues need manual DBA:
# 1. Run point-in-time restore
# 2. Investigate what went wrong
# 3. Remediate
```

**Step 5: Runbook for DB Changes**

```markdown
## Database Change Runbook

1. Create migration script (idempotent - safe to run twice)
   ```sql
   ALTER TABLE users ADD COLUMN IF NOT EXISTS phone VARCHAR(20);
   ```

2. Test in staging
3. Get approval from DBA
4. Schedule change in maintenance window (low traffic)
5. Take backup BEFORE change
6. Run migration
7. Verify data integrity
8. Deploy app version that uses new column
9. Monitor for errors

If error:
- Rollback app (instant)
- Rollback DB from backup (manual, but quick with RDS)
```

**Results:**
- **Before:** DB changes caused production outages
- **After:** 0 outages from DB changes over 12 months
- **Prevention:** Clear process, automation, testing

**Impact:**
- Zero downtime on database schema changes
- Coordinated releases with DBA team
- Staging validation catches issues early

---

### PROBLEM 4: Kubernetes Cluster Node Ran Out of Disk Space (Silent Killer)

**Situation:**
- At Aziro, one Kubernetes node's disk filled up
- Docker image pulls started failing
- Pods went into ImagePullBackOff
- Took 2 hours to diagnose because not monitoring disk space

**Root Causes:**
1. No disk space monitoring
2. Docker images cached on node (never cleaned)
3. Logs accumulating and not rotated
4. No alerting on disk usage

**What I Did:**

**Step 1: Monitoring & Alerting**

```yaml
# Prometheus rule to alert on disk space
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: disk-space-alerts
spec:
  groups:
  - name: kubernetes.rules
    interval: 30s
    rules:
    - alert: HighDiskUsage
      expr: |
        (node_filesystem_avail_bytes{fstype=~"ext4|xfs"} / 
         node_filesystem_size_bytes) < 0.1
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "High disk usage on {{ $labels.node }}"
        
    - alert: CriticalDiskUsage
      expr: |
        (node_filesystem_avail_bytes{fstype=~"ext4|xfs"} / 
         node_filesystem_size_bytes) < 0.05
      for: 1m
      labels:
        severity: critical
      annotations:
        summary: "CRITICAL: Node {{ $labels.node }} disk almost full!"
```

**Step 2: Automated Disk Cleanup**

```bash
#!/bin/bash
# Run daily via cron

# Clean old Docker images
docker image prune -a --force --filter "until=72h"

# Clean old logs
find /var/log -type f -name "*.log" -mtime +30 -delete

# Clean Docker build cache
docker builder prune -a --force

# Clean temp directories
rm -rf /tmp/*

echo "Disk cleanup completed"
df -h
```

**Step 3: Configure Log Rotation**

```bash
# /etc/logrotate.d/kubernetes

/var/log/containers/*.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    copytruncate
}

/var/log/pods/*/*.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    copytruncate
}
```

**Step 4: Docker Daemon Configuration**

```json
// /etc/docker/daemon.json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "storage-driver": "overlay2",
  "storage-opts": [
    "overlay2.override_kernel_check=true"
  ]
}
```

**Step 5: Kubernetes Eviction Policy**

```yaml
# kubelet configuration
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
evictionHard:
  memory.available: "5%"
  nodefs.available: "10%"
  imagefs.available: "10%"
evictionSoft:
  memory.available: "10%"
  nodefs.available: "15%"
evictionSoftGracePeriod:
  memory.available: "2m"
  nodefs.available: "2m"
```

**Results:**
- **Before:** Disk full outages every 2-3 weeks
- **After:** Never happened again
- **Improvement:** Proactive monitoring + automated cleanup

**Impact:**
- Reduced MTTR for pod launch issues
- Zero disk-space outages
- Automatic remediation

---

## 3️⃣ BACKUP & DISASTER RECOVERY

### RDS DATABASE BACKUPS

**Automated Backup Strategy:**

```terraform
resource "aws_db_instance" "production" {
  identifier     = "myapp-prod-db"
  engine         = "mysql"
  instance_class = "db.t3.medium"
  allocated_storage = 100

  # Automated backups
  backup_retention_period = 30  # 30 days
  backup_window          = "03:00-04:00"  # 3 AM UTC
  multi_az               = true  # High availability

  # Storage encryption
  storage_encrypted = true
  kms_key_id       = aws_kms_key.rds.arn

  # Monitoring
  enabled_cloudwatch_logs_exports = [
    "error",
    "general",
    "slowquery"
  ]

  # Enable backtracking (for MySQL only)
  # Allows point-in-time recovery without full restore

  tags = {
    Name = "myapp-prod-db"
    Environment = "production"
  }
}

# RDS Backup Schedule
resource "aws_backup_vault" "rds" {
  name = "rds-backup-vault"
}

resource "aws_backup_plan" "rds_daily" {
  name = "rds-daily-backup"

  rule {
    rule_name       = "daily_backups"
    target_vault_name = aws_backup_vault.rds.name
    schedule        = "cron(0 3 ? * * *)"  # 3 AM daily

    lifecycle {
      delete_after = 30  # Keep for 30 days
      cold_storage_after = 7  # Move to cold storage after 7 days
    }
  }
}
```

**Manual Backup via CLI:**

```bash
# Create manual snapshot
aws rds create-db-snapshot \
  --db-instance-identifier myapp-prod-db \
  --db-snapshot-identifier myapp-backup-$(date +%Y%m%d-%H%M%S)

# List backups
aws rds describe-db-snapshots \
  --db-instance-identifier myapp-prod-db

# Output:
# DBSnapshotIdentifier: myapp-backup-20240306-143500
# Status: available
# SnapshotType: manual
# SnapshotCreateTime: 2024-03-06T14:35:00.000Z
```

**Point-in-Time Recovery:**

```bash
# If you need to recover to a specific time
# (e.g., accidental data deletion at 2:30 PM)

aws rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier myapp-prod-db \
  --target-db-instance-identifier myapp-prod-db-restored \
  --restore-time "2024-03-06T14:25:00Z"  # 5 min before incident

# Wait for recovery
aws rds describe-db-instances \
  --db-instance-identifier myapp-prod-db-restored

# Verify recovered data is good
# Then switch application to point to recovered database

# Finally, delete original corrupted database
aws rds delete-db-instance \
  --db-instance-identifier myapp-prod-db \
  --skip-final-snapshot
```

---

### INFRASTRUCTURE BACKUPS

**Backup Everything:**

```bash
#!/bin/bash
# Daily infrastructure backup script

BACKUP_DATE=$(date +%Y%m%d-%H%M%S)
S3_BUCKET="company-backups"

echo "=== Infrastructure Backup Started ==="

# 1. Backup EKS Configuration
echo "Backing up EKS cluster configuration..."
kubectl get all --all-namespaces -o yaml > /tmp/eks-config-${BACKUP_DATE}.yaml
aws s3 cp /tmp/eks-config-${BACKUP_DATE}.yaml s3://${S3_BUCKET}/eks/

# 2. Backup Persistent Volumes
echo "Backing up Kubernetes persistent volumes..."
kubectl get pvc --all-namespaces -o yaml > /tmp/pvc-${BACKUP_DATE}.yaml
aws s3 cp /tmp/pvc-${BACKUP_DATE}.yaml s3://${S3_BUCKET}/pvc/

# 3. Backup Secrets (encrypted)
echo "Backing up Kubernetes secrets..."
kubectl get secrets --all-namespaces -o yaml | \
  aws kms encrypt \
    --key-id arn:aws:kms:us-east-1:123456:key/abc123 \
    --plaintext "$(cat)" > /tmp/secrets-${BACKUP_DATE}.enc
aws s3 cp /tmp/secrets-${BACKUP_DATE}.enc s3://${S3_BUCKET}/secrets/

# 4. Backup ConfigMaps
echo "Backing up ConfigMaps..."
kubectl get configmaps --all-namespaces -o yaml > /tmp/configmaps-${BACKUP_DATE}.yaml
aws s3 cp /tmp/configmaps-${BACKUP_DATE}.yaml s3://${S3_BUCKET}/configmaps/

# 5. Backup Terraform State
echo "Backing up Terraform state..."
aws s3 sync /path/to/terraform/state/ s3://${S3_BUCKET}/terraform-state/

# 6. Backup Application Code
echo "Backing up application repository..."
git bundle create /tmp/repo-${BACKUP_DATE}.bundle --all
aws s3 cp /tmp/repo-${BACKUP_DATE}.bundle s3://${S3_BUCKET}/git/

# 7. Cleanup local files
rm /tmp/*-${BACKUP_DATE}*

echo "=== Infrastructure Backup Completed ==="
echo "Backups stored in s3://${S3_BUCKET}/"
```

---

### FULL DISASTER RECOVERY PROCESS

**Scenario: Entire AWS Region Goes Down (or Catastrophic Data Loss)**

**Step 1: Prepare (Before Disaster)**

```terraform
# Multi-region setup in Terraform

# Primary region (us-east-1)
provider "aws" {
  region = "us-east-1"
  alias  = "primary"
}

# Backup region (us-west-2)
provider "aws" {
  region = "us-west-2"
  alias  = "backup"
}

# Create identical infrastructure in both regions
# Database replicated across regions
# DNS failover configured

resource "aws_route53_health_check" "primary_health" {
  ip_address        = aws_lb.primary.dns_name
  port              = 443
  type              = "HTTPS"
  failure_threshold = 3
  request_interval  = 30
}

resource "aws_route53_record" "failover" {
  zone_id = aws_route53_zone.main.zone_id
  name    = "myapp.com"
  type    = "A"

  failover_routing_policy {
    type = "PRIMARY"
  }

  alias {
    name                   = aws_lb.primary.dns_name
    zone_id                = aws_lb.primary.zone_id
    evaluate_target_health = true
  }
  set_identifier = "primary"
}

# Secondary region failover DNS
resource "aws_route53_record" "failover_secondary" {
  zone_id = aws_route53_zone.main.zone_id
  name    = "myapp.com"
  type    = "A"

  failover_routing_policy {
    type = "SECONDARY"
  }

  alias {
    name                   = aws_lb.backup.dns_name
    zone_id                = aws_lb.backup.zone_id
    evaluate_target_health = true
  }
  set_identifier = "secondary"
}
```

**Step 2: Execute Recovery (During Disaster)**

```bash
#!/bin/bash
# Disaster Recovery Runbook

echo "=== DISASTER RECOVERY ACTIVATED ==="

# Step 1: Identify what's down
echo "Step 1: Checking primary region health..."
aws ec2 describe-instances --region us-east-1 --output table
# If no instances available, primary is down

# Step 2: Verify backup region is ready
echo "Step 2: Verifying backup region..."
aws ec2 describe-instances --region us-west-2 --output table
# Should show running instances

# Step 3: DNS failover (automatic if Route53 configured)
echo "Step 3: Initiating DNS failover..."
# Route53 automatically directs traffic to backup region
# Can also manually trigger:

aws route53 update-resource-record-sets \
  --hosted-zone-id Z123456 \
  --change-batch '{
    "Changes": [{
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "myapp.com",
        "Type": "A",
        "AliasTarget": {
          "HostedZoneId": "Z456789",
          "DNAMEName": "backup-lb.us-west-2.elb.amazonaws.com",
          "EvaluateTargetHealth": false
        }
      }
    }]
  }'

# Step 4: Verify traffic flowing to backup region
echo "Step 4: Verifying traffic..."
sleep 30  # Wait for DNS propagation
curl -v https://myapp.com | grep "region: us-west-2"

# Step 5: Restore from backup if needed
echo "Step 5: Restoring from backup..."
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier myapp-restored \
  --db-snapshot-identifier myapp-backup-20240306
  --region us-west-2

# Step 6: Verify application
echo "Step 6: Application verification..."
curl https://myapp.com/health
curl https://myapp.com/api/status

echo "=== DISASTER RECOVERY COMPLETE ==="
```

**Step 3: Monitor & Communicate**

```bash
# Real-time monitoring during recovery
watch -n 5 'aws ec2 describe-instance-status \
  --region us-west-2 \
  --query "InstanceStatuses[].{Instance:InstanceId,Status:InstanceStatus.Status}"'

# Send updates to stakeholders
send_slack_message "🚨 INCIDENT: us-east-1 region down. Failing over to us-west-2. ETA 5 min."
send_email_alert "ops-team@company.com" "DISASTER RECOVERY ACTIVATED"
```

**Step 4: Post-Recovery (Return to Normal)**

```bash
# Once primary region is back online

# Step 1: Verify primary region fully recovered
aws ec2 describe-instances --region us-east-1

# Step 2: Sync any data changes from backup region
# Database replication will catch up automatically

# Step 3: Test failback
# Deploy a test application to primary
# Verify it works

# Step 4: Gradual traffic shift (blue-green style)
# 10% traffic to primary
# Monitor for 30 minutes
# 50% traffic
# Monitor for 30 minutes
# 100% traffic to primary

# Step 5: Keep backup region as warm standby
# Both regions fully synced
# Ready for next incident

echo "✓ Failback to primary complete"
```

---

## 4️⃣ WHAT IF SOMETHING GOES WRONG?

### Scenario A: Database Corruption (Data Issue)

**Problem:** SELECT query returns corrupted data (missing columns, wrong values)

**Symptoms:**
- Application errors (null reference exceptions)
- Customers report wrong data
- Started happening after a deployment

**Recovery (5-10 minutes):**

```bash
# Step 1: Identify issue timestamp (when did it start?)
# Check logs: 2024-03-06 14:32:15

# Step 2: Stop accepting writes
# Put app in read-only mode
kubectl set env deployment/myapp MODE=READONLY

# Step 3: Restore from backup BEFORE corruption
aws rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier myapp-prod-db \
  --target-db-instance-identifier myapp-prod-db-recovered \
  --restore-time "2024-03-06T14:30:00Z"  # 2 min before issue

# Step 4: Verify recovered data
mysql -h myapp-prod-db-recovered.c123456.us-east-1.rds.amazonaws.com \
  -u admin -p ${DB_PASSWORD} \
  -e "SELECT * FROM users LIMIT 5;"

# Step 5: Swap databases (DNS change)
# Point application to recovered database
kubectl set env deployment/myapp \
  DB_HOST=myapp-prod-db-recovered.c123456.us-east-1.rds.amazonaws.com

# Step 6: Remove read-only mode
kubectl set env deployment/myapp MODE=READWRITE

# Step 7: Monitor for errors
kubectl logs -f deployment/myapp

# Step 8: Investigate root cause
# Why did corruption happen?
# Was it the application code? The database?
# Review git changes around 14:30
# Review database audit logs

# Step 9: Fix the bug
# Deploy corrected code
# Re-run migrations

# Step 10: Delete corrupted database
aws rds delete-db-instance \
  --db-instance-identifier myapp-prod-db \
  --skip-final-snapshot
```

**Prevention for Next Time:**
```groovy
// Add data validation to pipeline
stage('Data Integrity Check') {
    steps {
        sh '''
            # After deployment, verify critical data
            mysql -h ${DB_HOST} -e "SELECT COUNT(*) FROM users;"
            if [ $? -ne 0 ]; then
                echo "Data integrity check failed!"
                exit 1
            fi
        '''
    }
}
```

---

### Scenario B: Complete Pod Crash Loop (All Pods Down)

**Problem:** All Kubernetes pods crash immediately after deployment

**Symptoms:**
- Pods in CrashLoopBackOff status
- Application unreachable
- Errors in logs

**Recovery (3-5 minutes):**

```bash
# Step 1: Immediate rollback (FASTEST)
kubectl rollout undo deployment/myapp -n production

# Verify
kubectl get pods -n production
# Pods should be Running now

# Step 2: Check what went wrong
kubectl logs --previous myapp-xyz123 -n production
# Output: "Cannot find module 'express'"
# Issue: npm install didn't run in Docker build

# Step 3: Fix the code
# In Dockerfile: ensure npm install runs
git log --oneline -n 5
git show <bad-commit>
# Fix the issue
git revert <bad-commit>
git push origin main
# Jenkins auto-deploys fixed version

# Step 4: Monitor
kubectl logs -f deployment/myapp -n production
```

**Prevention:**
```groovy
stage('Test Docker Image') {
    steps {
        sh '''
            # Actually run the container to verify
            docker run --rm myapp:${BUILD_NUMBER} npm list
            # Should succeed if dependencies installed
        '''
    }
}
```

---

### Scenario C: Memory Leak (Gradual Degradation)

**Problem:** Application performance degrades over hours/days

**Symptoms:**
- P95 latency increases gradually
- Memory usage creeps up
- Eventually pods get OOMKilled (out of memory)

**Recovery:**

```bash
# Step 1: Immediate mitigation
# Restart pods (temporary fix)
kubectl rollout restart deployment/myapp -n production

# This gives you time to investigate

# Step 2: Identify memory leak
# Check memory graph in monitoring
# Look for pattern: memory increases over time

# Step 3: Profile the application
# Add debugging endpoints
kubectl exec -it <pod-name> -- jps -l  # For Java apps
# Or for Node.js:
kubectl exec -it <pod-name> -- node --inspect

# Step 4: Fix the code
# Common causes:
# - Unclosed database connections
# - Caching without eviction
# - Event listener leak

# Example fix:
// Before (leaky):
app.get('/data', (req, res) => {
  let data = expensiveQuery();
  cache[req.url] = data;  // Cache grows forever!
  res.json(data);
});

// After (fixed):
const NodeCache = require("node-cache");
const cache = new NodeCache({ stdTTL: 600 });  // Auto-evict after 10 min

app.get('/data', (req, res) => {
  let data = cache.get(req.url);
  if (!data) {
    data = expensiveQuery();
    cache.set(req.url, data);
  }
  res.json(data);
});

# Step 5: Deploy fixed version
# Should show memory stabilizing

# Step 6: Monitor for improvement
kubectl top pods -n production
# Memory usage should stay constant now
```

**Prevention:**
```groovy
stage('Memory Profiling') {
    steps {
        sh '''
            # Run app and check memory over time
            docker run --memory=512m myapp:${BUILD_NUMBER} &
            
            for i in {1..10}; do
                ps aux | grep node | grep -v grep | awk '{print "Memory: " $6 " KB"}'
                sleep 30
            done
            
            # Check if memory is increasing
            # If increasing > 5MB per minute, fail build
        '''
    }
}
```

---

## 5️⃣ DOWNTIME MINIMIZATION CHECKLIST

**Before Every Deployment:**

```
□ Backup database
□ Verify backup is restorable
□ Test rollback procedure
□ Check application health checks are working
□ Verify staging environment is updated
□ Run all tests (unit, integration, smoke)
□ Code review completed
□ Security scanning passed
□ Load testing completed
□ Capacity planning done
□ Have runbook ready
□ Alert stakeholders
□ Have on-call engineer available
□ Verify monitoring is working
□ Plan rollback strategy
```

**During Deployment:**

```
□ Monitor application health
□ Watch error rates
□ Check latency metrics
□ Monitor database performance
□ Check disk space
□ Verify logs for errors
□ Be ready to rollback (fingers on trigger)
```

**After Deployment:**

```
□ Monitor for 30 minutes
□ Verify no memory leaks
□ Check database replication lag
□ Verify backups completed
□ Send success notification
□ Document what was deployed
□ Plan post-mortem if issues occurred
```

---

## 📊 RECOVERY TIME OBJECTIVES (RTO) & RECOVERY POINT OBJECTIVES (RPO)

**My targets at Aziro:**

| Scenario | RTO | RPO | Strategy |
|----------|-----|-----|----------|
| Pod crash | 30 sec | 0 | Auto-restart + k8s health checks |
| Node failure | 2 min | 0 | Pod rescheduling |
| Database corruption | 10 min | 5 min | Point-in-time restore |
| Region outage | 5 min | 0 | DNS failover + multi-region |
| Complete data loss | 1 hour | 24 hours | Cross-region backup restore |

---

**Key Principles for Zero Downtime:**
1. **Automate everything** (deployments, backups, failover)
2. **Test before prod** (staging must be identical)
3. **Monitor everything** (know problems before users do)
4. **Have runbooks** (don't think during incident, execute)
5. **Gradual rollouts** (canary, rolling, blue-green)
6. **Fast rollback** (always have escape hatch)
7. **Good communication** (alert teams immediately)
