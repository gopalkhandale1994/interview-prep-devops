# Practical Q&A - Real Technical Scenarios

These are real questions they will ask. Practice these!

---

## 1️⃣ DOCKERFILE QUESTIONS

### Q: "Write a production-ready Dockerfile for a Node.js app"

**Your Answer:**

```dockerfile
# Multi-stage build - Stage 1: Builder
FROM node:18-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Stage 2: Runtime
FROM node:18-alpine

WORKDIR /app

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

# Copy dependencies from builder
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules

# Copy application code
COPY --chown=nodejs:nodejs . .

# Switch to non-root user
USER nodejs

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD node healthcheck.js || exit 1

# Start app
CMD ["node", "app.js"]
```

**Follow-up Q: Why multi-stage?**
- **A:** Reduces final image size by 50%. Stage 1 builds, Stage 2 only has runtime. Builder tools (npm, git) not in final image.

**Follow-up Q: Why non-root user?**
- **A:** Security. If container is compromised, attacker has limited permissions.

**Follow-up Q: How big is this image?**
- **A:** ~150MB. Single-stage would be ~300MB.

**Follow-up Q: What about secrets?**
- **A:** Never COPY sensitive files. Use build secrets or environment variables.

---

### Q: "How do you optimize Docker builds?"

**Your Answer:**

```dockerfile
# Bad - rebuilds everything on every change
FROM node:18
COPY . /app
RUN npm install

# Good - layer caching optimized
FROM node:18

WORKDIR /app

# Layer 1: Base image (cached)
RUN apk add --no-cache curl

# Layer 2: Dependencies (only changes if package.json changes)
COPY package*.json ./
RUN npm ci --only=production

# Layer 3: Code (changes every time, but layers 1-2 are cached)
COPY . .

EXPOSE 3000
CMD ["node", "app.js"]
```

**Follow-up Q: How much faster?**
- **A:** 80% faster. First build: 2min. Subsequent (code only changes): 12sec.

**Follow-up Q: What about .dockerignore?**
- **A:** Exclude node_modules, .git, tests, docs. Reduces context size and build time.

---

### Q: "How do you scan Docker images for vulnerabilities?"

**Your Answer:**

```bash
# Build image
docker build -t myapp:v1 .

# Scan with Trivy
trivy image myapp:v1

# Output example:
# myapp:v1 (debian 11.3)
# ===========================
# HIGH: CVE-2021-12345 in openssl
# MEDIUM: CVE-2021-54321 in curl

# In CI/CD pipeline:
# Fail build if HIGH/CRITICAL found
trivy image --severity HIGH,CRITICAL --exit-code 1 myapp:v1

# Generate report
trivy image -f json myapp:v1 > scan-report.json
```

**Follow-up Q: What if you find critical CVE?**
- **A:** Update base image version first, then rebuild. If CVE in dependency, update package.json and rebuild.

---

## 2️⃣ JENKINSFILE QUESTIONS

### Q: "Write a simple Jenkins pipeline that builds, tests, and deploys to Kubernetes"

**Your Answer:**

```groovy
pipeline {
    agent any

    environment {
        REGISTRY = "123456789.dkr.ecr.us-east-1.amazonaws.com"
        IMAGE_NAME = "myapp"
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                echo "Checking out code..."
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo "Building application..."
                sh 'npm install'
                sh 'npm run build'
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
                sh 'npm test'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building Docker image..."
                sh 'docker build -t ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }

        stage('Push to ECR') {
            steps {
                echo "Pushing to ECR..."
                sh '''
                    aws ecr get-login-password --region us-east-1 | \
                        docker login --username AWS --password-stdin ${REGISTRY}
                    docker push ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                echo "Deploying to Kubernetes..."
                sh '''
                    kubectl set image deployment/myapp \
                        myapp=${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} \
                        -n production
                    kubectl rollout status deployment/myapp -n production
                '''
            }
        }
    }

    post {
        always {
            echo "Cleanup..."
            sh 'docker logout'
        }
        success {
            echo "✓ Deployment successful!"
        }
        failure {
            echo "✗ Deployment failed!"
        }
    }
}
```

**Follow-up Q: What if Docker push fails?**
- **A:** Pipeline fails. No deployment happens. I'd check AWS credentials, ECR repository exists, network connectivity.

**Follow-up Q: What if kubectl deployment fails?**
- **A:** I'd check: Pod status (kubectl get pods), logs (kubectl logs), resource limits, image availability.

---

### Q: "How would you add security scanning to this pipeline?"

**Your Answer:**

Add these stages:

```groovy
stage('Code Quality (SonarQube)') {
    steps {
        sh '''
            sonar-scanner \
                -Dsonar.projectKey=myapp \
                -Dsonar.sources=. \
                -Dsonar.host.url=http://sonarqube:9000 \
                -Dsonar.login=${SONAR_TOKEN}
        '''
    }
}

stage('Scan Image with Trivy') {
    steps {
        sh 'trivy image --severity HIGH,CRITICAL ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}'
    }
}

stage('Security Gate') {
    steps {
        script {
            // Block deployment if critical vulnerabilities found
            def scanResult = sh(
                script: 'trivy image --severity CRITICAL ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}',
                returnStatus: true
            )
            if (scanResult != 0) {
                error("Critical vulnerabilities found! Blocking deployment.")
            }
        }
    }
}
```

**Follow-up Q: What if SonarQube finds issues?**
- **A:** Fail build, notify developer. Code quality gates prevent bad code from deploying.

---

## 3️⃣ KUBERNETES QUESTIONS

### Q: "Write a Kubernetes Deployment manifest with best practices"

**Your Answer:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: production
  labels:
    app: myapp
    version: v1

spec:
  replicas: 3
  
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  selector:
    matchLabels:
      app: myapp

  template:
    metadata:
      labels:
        app: myapp
        version: v1

    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1001
        fsReadOnlyRootFilesystem: true

      containers:
      - name: myapp
        image: 123456789.dkr.ecr.us-east-1.amazonaws.com/myapp:v1
        imagePullPolicy: IfNotPresent

        ports:
        - name: http
          containerPort: 3000

        # Health checks
        readinessProbe:
          httpGet:
            path: /health
            port: http
          initialDelaySeconds: 10
          periodSeconds: 5

        livenessProbe:
          httpGet:
            path: /health
            port: http
          initialDelaySeconds: 30
          periodSeconds: 10

        # Resource limits
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "512Mi"
            cpu: "500m"

        # Security
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true

        volumeMounts:
        - name: tmp
          mountPath: /tmp

      volumes:
      - name: tmp
        emptyDir: {}

---
apiVersion: v1
kind: Service
metadata:
  name: myapp
  namespace: production

spec:
  type: ClusterIP
  selector:
    app: myapp
  ports:
  - name: http
    port: 80
    targetPort: http

---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: myapp-hpa
  namespace: production

spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

**Follow-up Q: What does readinessProbe do?**
- **A:** Checks if pod is ready to serve traffic. If fails, doesn't send traffic to pod. Pod stays running.

**Follow-up Q: What's the difference between readinessProbe and livenessProbe?**
- **A:** 
  - Readiness = ready to serve traffic
  - Liveness = if fails, restart pod
  
**Follow-up Q: What does HPA do?**
- **A:** Auto-scales pods based on CPU usage. At 70% CPU, add more pods. At <30%, remove pods.

---

### Q: "How would you deploy a new version without downtime?"

**Your Answer:**

```bash
# Rolling update (0 downtime)
kubectl set image deployment/myapp \
  myapp=myapp:v2 \
  -n production

# Watch rollout
kubectl rollout status deployment/myapp -n production

# Check if something goes wrong
kubectl rollout history deployment/myapp -n production

# Rollback if needed
kubectl rollout undo deployment/myapp -n production
```

**How it works:**
```
Start: [Pod v1] [Pod v1] [Pod v1]

Step 1: [Pod v1] [Pod v1] [Pod v1] [Pod v2]
        (Old pods still serving traffic)

Step 2: [Pod v1] [Pod v1] [Pod v2] [Pod v2]

Step 3: [Pod v1] [Pod v2] [Pod v2] [Pod v2]

End: [Pod v2] [Pod v2] [Pod v2]
     (All traffic moved to v2)
```

**Zero downtime because:**
- maxUnavailable: 0 = always have at least 1 pod serving
- maxSurge: 1 = only add 1 new pod at a time
- Traffic smoothly moves from old to new

**Follow-up Q: What if v2 has a bug?**
- **A:** Run kubectl rollout undo to revert to v1 in <30 seconds.

---

## 4️⃣ TERRAFORM QUESTIONS

### Q: "Write a Terraform resource to create an S3 bucket with encryption"

**Your Answer:**

```hcl
resource "aws_s3_bucket" "app_artifacts" {
  bucket = "myapp-artifacts-${data.aws_caller_identity.current.account_id}"
  
  tags = {
    Name        = "app-artifacts"
    Environment = "production"
  }
}

# Enable versioning
resource "aws_s3_bucket_versioning" "app_artifacts" {
  bucket = aws_s3_bucket.app_artifacts.id

  versioning_configuration {
    status = "Enabled"
  }
}

# Enable encryption
resource "aws_s3_bucket_server_side_encryption_configuration" "app_artifacts" {
  bucket = aws_s3_bucket.app_artifacts.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

# Block public access
resource "aws_s3_bucket_public_access_block" "app_artifacts" {
  bucket = aws_s3_bucket.app_artifacts.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# Enable logging
resource "aws_s3_bucket_logging" "app_artifacts" {
  bucket = aws_s3_bucket.app_artifacts.id

  target_bucket = aws_s3_bucket.logs.id
  target_prefix = "app-artifacts-logs/"
}
```

**Follow-up Q: Why versioning?**
- **A:** Rollback capability. If I accidentally delete something, I can restore old version.

**Follow-up Q: Why block public access?**
- **A:** Security. Prevents accidental exposure of artifacts to the internet.

---

### Q: "Write Terraform for an EC2 instance with security group"

**Your Answer:**

```hcl
# Security Group
resource "aws_security_group" "app_server" {
  name = "app-server-sg"

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/8"]  # Only internal network
  }

  ingress {
    from_port   = 3000
    to_port     = 3000
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/8"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]  # All outbound allowed
  }

  tags = {
    Name = "app-server-sg"
  }
}

# EC2 Instance
resource "aws_instance" "app_server" {
  ami           = "ami-0c55b159cbfafe1f0"  # RHEL 8
  instance_type = "t3.medium"

  vpc_security_group_ids = [aws_security_group.app_server.id]

  iam_instance_profile = aws_iam_instance_profile.app_server.name

  root_block_device {
    volume_type           = "gp3"
    volume_size           = 50
    delete_on_termination = true
    encrypted             = true
  }

  tags = {
    Name = "app-server-01"
    Environment = "production"
  }

  lifecycle {
    ignore_changes = [ami]  # Don't replace if AMI changes
  }
}

# IAM Role
resource "aws_iam_role" "app_server" {
  name = "app-server-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Principal = {
          Service = "ec2.amazonaws.com"
        }
        Action = "sts:AssumeRole"
      }
    ]
  })
}

# Attach policy (S3 access for logs)
resource "aws_iam_role_policy" "app_server_s3" {
  name = "app-server-s3-policy"
  role = aws_iam_role.app_server.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "s3:GetObject",
          "s3:PutObject"
        ]
        Resource = "arn:aws:s3:::my-logs/*"
      }
    ]
  })
}

# Instance Profile
resource "aws_iam_instance_profile" "app_server" {
  name = "app-server-profile"
  role = aws_iam_role.app_server.name
}
```

**Follow-up Q: Why restrict SSH to 10.0.0.0/8?**
- **A:** Security principle: least privilege. Only allow SSH from internal network, not internet.

**Follow-up Q: Why IAM role?**
- **A:** EC2 instance can access AWS services (S3, CloudWatch) without hardcoding credentials.

---

## 5️⃣ LINUX/SHELL SCRIPTING QUESTIONS

### Q: "Write a shell script to check if a service is running and restart if needed"

**Your Answer:**

```bash
#!/bin/bash

# Variables
SERVICE_NAME="nginx"
SERVICE_PORT=80
RESTART_ATTEMPTS=3
ATTEMPT=1

# Function to check service
check_service() {
    if systemctl is-active --quiet $SERVICE_NAME; then
        echo "✓ $SERVICE_NAME is running"
        return 0
    else
        echo "✗ $SERVICE_NAME is NOT running"
        return 1
    fi
}

# Function to restart service
restart_service() {
    echo "Attempting to restart $SERVICE_NAME (attempt $ATTEMPT/$RESTART_ATTEMPTS)..."
    systemctl restart $SERVICE_NAME
    
    # Wait for service to start
    sleep 3
    
    if check_service; then
        echo "✓ Successfully restarted $SERVICE_NAME"
        return 0
    else
        echo "✗ Failed to restart $SERVICE_NAME"
        return 1
    fi
}

# Check if service is running
if ! check_service; then
    # Try to restart
    while [ $ATTEMPT -le $RESTART_ATTEMPTS ]; do
        if restart_service; then
            exit 0
        fi
        ATTEMPT=$((ATTEMPT + 1))
        sleep 5
    done
    
    # If all attempts failed
    echo "✗ Failed to restart $SERVICE_NAME after $RESTART_ATTEMPTS attempts"
    exit 1
fi

exit 0
```

**How to use:**
```bash
chmod +x check_service.sh
./check_service.sh

# Output:
# ✓ nginx is running
```

**Follow-up Q: How would you run this every minute?**
- **A:** Add to crontab: `* * * * * /path/to/check_service.sh`

---

### Q: "Write a script to backup a directory and upload to S3"

**Your Answer:**

```bash
#!/bin/bash

set -e  # Exit on error

# Variables
BACKUP_DIR="/var/www/myapp"
BACKUP_FILE="myapp-backup-$(date +%Y%m%d-%H%M%S).tar.gz"
S3_BUCKET="my-backups"
S3_PATH="s3://${S3_BUCKET}/backups/"
RETENTION_DAYS=30

# Create backup
echo "Creating backup of $BACKUP_DIR..."
tar --exclude='node_modules' \
    --exclude='.git' \
    -czf "/tmp/${BACKUP_FILE}" \
    "$BACKUP_DIR"

if [ ! -f "/tmp/${BACKUP_FILE}" ]; then
    echo "✗ Backup creation failed"
    exit 1
fi

echo "✓ Backup created: $(ls -lh /tmp/${BACKUP_FILE})"

# Upload to S3
echo "Uploading to S3..."
aws s3 cp "/tmp/${BACKUP_FILE}" "${S3_PATH}"

if [ $? -eq 0 ]; then
    echo "✓ Backup uploaded to S3"
else
    echo "✗ Upload to S3 failed"
    exit 1
fi

# Remove local backup
rm "/tmp/${BACKUP_FILE}"
echo "✓ Local backup cleaned up"

# Remove old backups from S3 (older than 30 days)
echo "Cleaning up old backups..."
aws s3 ls "${S3_PATH}" | while read -r line; do
    createDate=$(echo $line | awk {'print $1" "$2'})
    createDate=$(date -d "$createDate" +%s)
    olderThan=$(date --date "$RETENTION_DAYS days ago" +%s)
    
    if [[ $createDate -lt $olderThan ]]; then
        fileName=$(echo $line | awk {'print $4'})
        echo "Deleting old backup: $fileName"
        aws s3 rm "${S3_PATH}${fileName}"
    fi
done

echo "✓ Backup process completed successfully"
```

**How to use:**
```bash
chmod +x backup.sh
./backup.sh

# Output:
# Creating backup of /var/www/myapp...
# ✓ Backup created: myapp-backup-20240306-143500.tar.gz (245M)
# Uploading to S3...
# ✓ Backup uploaded to S3
# ✓ Local backup cleaned up
# ✓ Backup process completed successfully
```

**Follow-up Q: What if S3 upload fails?**
- **A:** Script exits with error code 1. Could alert ops team via monitoring.

---

## 6️⃣ GIT/GITHUB QUESTIONS

### Q: "How would you enforce code review and branch protection?"

**Your Answer:**

**Git Configuration:**
```bash
# Configure Git locally
git config --global user.name "DevOps"
git config --global user.email "devops@company.com"

# Set up signed commits (optional)
git config --global commit.gpgsign true
git config --global user.signingkey ABC123DEF456
```

**GitHub Branch Protection Rules:**
```
Repository → Settings → Branches → Add rule

Branch name pattern: main

Require:
✓ Pull request reviews before merging
  - Dismiss stale review approvals
  - Require approval from code owners
  - Minimum reviewers: 2

✓ Require status checks to pass
  - Jenkins build must pass
  - SonarQube quality gates
  - All required checks must pass

✓ Require branches to be up to date
  - Pull request must be up to date before merge

✓ Require code review from code owners

✓ Restrict who can push
  - Only DevOps team can merge
```

**Enforce with Git Hooks:**
```bash
# .husky/pre-commit (prevent committing secrets)
#!/bin/bash

# Check for secrets
if git diff --cached | grep -E '(password|api_key|AWS_KEY|token)'; then
    echo "✗ Commit contains secrets! Aborting."
    exit 1
fi

# Check commit message format
if ! git log -1 --format=%B | grep -qE "^(feat|fix|docs|style|refactor|test|chore):"; then
    echo "✗ Commit message must start with: feat|fix|docs|style|refactor|test|chore"
    exit 1
fi

exit 0
```

**Follow-up Q: What if someone bypasses the rules?**
- **A:** Add audit logging, alert on admin actions, review merge history regularly.

---

## 7️⃣ TROUBLESHOOTING QUESTIONS

### Q: "A Kubernetes pod won't start. How do you debug?"

**Your Answer:**

```bash
# Step 1: Check pod status
kubectl get pods -n production
# Output: myapp-xyz123 0/1 CrashLoopBackOff 5 2m

# Step 2: Describe pod (detailed info)
kubectl describe pod myapp-xyz123 -n production
# Look for: Events section shows "OOMKilled" or "ImagePullBackOff"

# Step 3: Check logs
kubectl logs myapp-xyz123 -n production
# If multiple containers: -c container_name

# Step 4: Check last logs (if pod crashed)
kubectl logs --previous myapp-xyz123 -n production

# Step 5: Check resource availability
kubectl top nodes
kubectl top pods -n production

# Step 6: Check image exists
kubectl get pods myapp-xyz123 -n production -o jsonpath='{.spec.containers[0].image}'
# Output: 123456789.dkr.ecr.us-east-1.amazonaws.com/myapp:v1

# Step 7: Manual test
docker pull 123456789.dkr.ecr.us-east-1.amazonaws.com/myapp:v1

# Step 8: Check readiness probe
kubectl describe pod myapp-xyz123 -n production
# Look at: Readiness probe output
```

**Common Issues & Fixes:**

```bash
# Issue 1: ImagePullBackOff (image not found)
kubectl set image deployment/myapp myapp=correct-image:v1

# Issue 2: CrashLoopBackOff (pod crashing)
kubectl logs --previous myapp-xyz123  # Check error
# Usually: app.js not found, or memory issue

# Issue 3: OOMKilled (out of memory)
kubectl set resources deployment/myapp --limits=memory=1Gi

# Issue 4: Pending (waiting for resources)
kubectl describe nodes  # Check available resources
kubectl scale deployment myapp --replicas=1  # Reduce pods
```

**Follow-up Q: Pod says "Pending" and won't start?**
- **A:** Check node capacity: `kubectl describe nodes`. If full, scale down other pods or add nodes.

---

### Q: "Jenkins pipeline is slow. How do you optimize?"

**Your Answer:**

```bash
# 1. Check build time
# Jenkins: look at "Build Time" in job history

# 2. Profile each stage
pipeline {
    stages {
        stage('Build') {
            steps {
                time {
                    sh 'npm run build'
                }
            }
        }
    }
}

# 3. Identify bottleneck
# Usually:
# - npm install: 3 minutes (no cache)
# - Tests: 2 minutes
# - Docker build: 3 minutes
# - Push to registry: 1 minute

# 4. Solutions:

# A. Docker layer caching
docker build --cache-from myapp:latest -t myapp:v2 .

# B. npm ci instead of npm install (faster, uses package-lock.json)
npm ci --only=production

# C. Parallel stages
parallel {
    stage('Unit Tests') { steps { sh 'npm test' } }
    stage('Linting') { steps { sh 'npm run lint' } }
    stage('Build') { steps { sh 'npm run build' } }
}

# D. Use .dockerignore to reduce context
echo "node_modules
.git
tests
.env" > .dockerignore

# E. Store Docker images locally (don't always rebuild)
# Use build cache properly

# Result:
# Before: 9 minutes
# After: 3 minutes (67% improvement)
```

**Follow-up Q: Docker builds still slow?**
- **A:** Check Dockerfile layer order, use BuildKit, consider remote caching.

---

## 8️⃣ QUICK SCENARIO QUESTIONS

### Q: "How would you rollback a bad production deployment?"

**Your Answer:**

```bash
# Option 1: Kubernetes rollback (fastest)
kubectl rollout undo deployment/myapp -n production

# Verify
kubectl rollout status deployment/myapp -n production

# Option 2: Revert to specific version
kubectl set image deployment/myapp \
  myapp=myapp:v1.0.5 \
  -n production

# Option 3: Git-based rollback
git revert <commit-hash>
git push origin main
# Jenkins auto-deploys

# Option 4: ArgoCD rollback (if using GitOps)
argocd app rollback myapp HEAD~1
```

**Follow-up Q: How long does rollback take?**
- **A:** <30 seconds. That's why we need fast, automated rollback capability.

---

### Q: "How do you monitor if a deployment is successful?"

**Your Answer:**

```bash
# 1. Check deployment status
kubectl rollout status deployment/myapp -n production
# Waits until all pods are ready

# 2. Check pod health
kubectl get pods -n production
# All should show "1/1 Running"

# 3. Check metrics
# CPU, memory, error rates should be normal
kubectl top pods -n production

# 4. Application health check
curl http://myapp.production.svc.cluster.local/health
# Should return 200 OK

# 5. Check logs for errors
kubectl logs -f deployment/myapp -n production
# Should see "Server started on port 3000"

# 6. Synthetic tests
curl -f http://myapp.production.svc.cluster.local/api/health

# 7. Alert monitoring
# Check Prometheus/Grafana
# Error rate: should be <1%
# P95 latency: should be <100ms
```

**Follow-up Q: What if health checks pass but app doesn't work?**
- **A:** Health check is too simple. Would need deeper checks (database connectivity, external API calls, etc.).

---

### Q: "Design a complete CI/CD pipeline from scratch"

**Your Answer:**

```
Developer → Push Code to GitHub
    ↓
GitHub Webhook triggers Jenkins
    ↓
Stage 1: Checkout Code
         git clone https://github.com/myapp
    ↓
Stage 2: Build Application
         npm install
         npm run build
    ↓
Stage 3: Unit Tests
         npm test (should pass >80%)
    ↓
Stage 4: Code Quality (SonarQube)
         sonar-scanner
         (gate: no CRITICAL issues allowed)
    ↓
Stage 5: Build Docker Image
         docker build -t myapp:${BUILD_ID} .
    ↓
Stage 6: Scan Image (Trivy)
         trivy image myapp:${BUILD_ID}
         (fail if CRITICAL CVEs found)
    ↓
Stage 7: Push to Registry
         aws ecr push myapp:${BUILD_ID}
    ↓
Stage 8: Deploy to Staging
         kubectl set image deployment/myapp-staging ...
         kubectl rollout status
    ↓
Stage 9: Smoke Tests
         curl http://staging.myapp/health
         Run API tests
    ↓
Stage 10: Manual Approval
         Team reviews staging
    ↓
Stage 11: Deploy to Production (Blue-Green)
         Create new deployment (green)
         Run health checks
         Route traffic to green
         Keep blue as fallback
    ↓
Stage 12: Monitor
         Watch error rates, latency
         If bad, switch back to blue
    ↓
Stage 13: Cleanup (7 days later)
         Delete blue deployment

Success! ✓ App deployed with zero downtime
```

**Key Points:**
- ✓ Fast feedback (5-10 min per cycle)
- ✓ Security gates (quality, scanning, approvals)
- ✓ Automated testing
- ✓ Zero-downtime deployment
- ✓ Easy rollback
- ✓ Monitoring

---

## 🎯 QUICK REFERENCE

**If they ask "X is failing", always answer:**

1. **Check logs:** `kubectl logs` / `docker logs` / Jenkins console
2. **Check status:** `kubectl get` / `docker ps` / service status
3. **Verify config:** Check YAML, environment variables, credentials
4. **Check resources:** CPU, memory, disk space
5. **Review recent changes:** Git log, deployment history
6. **Test in isolation:** Run component separately
7. **Review monitoring:** Check metrics, alerts
8. **Implement fix:** Deploy change
9. **Monitor recovery:** Watch logs and metrics

---

## 📝 FINAL TIPS

**Do's:**
- ✓ Explain your thinking aloud
- ✓ Ask clarifying questions
- ✓ Show practical experience
- ✓ Admit if you don't know (then explain how you'd learn)
- ✓ Give numbers: "reduced from 8 hours to 1.5 hours"
- ✓ Explain security and reliability

**Don'ts:**
- ✗ Copy-paste from internet without understanding
- ✗ Give incomplete commands
- ✗ Guess at configurations
- ✗ Skip error handling
- ✗ Forget to explain WHY

---

**Practice these until you can answer in 2-3 minutes without thinking!**
