# Practical Coding Questions for DevOps Interview

They may ask you to write code on the spot or explain how you'd build something. Here are realistic scenarios:

---

## 1️⃣ DOCKERFILE (Easy - Very Likely)

**Question:** "Write a Dockerfile for a Node.js application. Include best practices like multi-stage build and security."

**Your Answer:**

```dockerfile
# Stage 1: Build
FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm install --only=production

# Stage 2: Runtime (smaller image)
FROM node:18-alpine

WORKDIR /app

# Create non-root user (security best practice)
RUN addgroup -g 1001 -S nodejs && adduser -S nodejs -u 1001

# Copy only necessary files from builder stage
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --chown=nodejs:nodejs . .

# Switch to non-root user
USER nodejs

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD node healthcheck.js || exit 1

EXPOSE 3000

CMD ["node", "app.js"]
```

**Why this is good:**
- ✅ Multi-stage build (smaller final image)
- ✅ Non-root user (security)
- ✅ Only installs production dependencies
- ✅ Health check included
- ✅ Uses Alpine (lightweight)

**Common variations they might ask:**
- "What about caching? How would you optimize builds?" → Answer: Use .dockerignore, order commands from least to most changeable
- "How would you scan this for vulnerabilities?" → Answer: Use Trivy: `trivy image myapp:latest`

---

## 2️⃣ JENKINSFILE (High Likelihood - Core DevOps Skill)

**Question:** "Write a Jenkins pipeline (Jenkinsfile) for a Node.js microservice. Include building, testing, security scanning, and deployment to Kubernetes."

**Your Answer:**

```groovy
pipeline {
    agent any

    environment {
        REGISTRY = "your-aws-account.dkr.ecr.us-east-1.amazonaws.com"
        IMAGE_NAME = "myapp"
        IMAGE_TAG = "${BUILD_NUMBER}"
        DOCKER_IMAGE = "${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}"
        SONAR_TOKEN = credentials('sonarqube-token')
    }

    stages {
        stage('Checkout') {
            steps {
                echo "Checking out code from GitHub..."
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                echo "Installing dependencies..."
                sh 'npm install'
            }
        }

        stage('Unit Tests') {
            steps {
                echo "Running unit tests..."
                sh 'npm test'
            }
        }

        stage('Static Analysis (SonarQube)') {
            steps {
                echo "Running SonarQube SAST scan..."
                sh '''
                    sonar-scanner \
                        -Dsonar.projectKey=myapp \
                        -Dsonar.sources=. \
                        -Dsonar.host.url=http://sonarqube:9000 \
                        -Dsonar.login=${SONAR_TOKEN}
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building Docker image..."
                sh '''
                    docker build -t ${DOCKER_IMAGE} .
                    docker tag ${DOCKER_IMAGE} ${REGISTRY}/${IMAGE_NAME}:latest
                '''
            }
        }

        stage('Scan Container Image (Trivy)') {
            steps {
                echo "Scanning Docker image for vulnerabilities..."
                sh '''
                    trivy image --severity HIGH,CRITICAL ${DOCKER_IMAGE}
                    trivy image --format json ${DOCKER_IMAGE} > trivy-report.json
                '''
            }
        }

        stage('Push to ECR') {
            steps {
                echo "Pushing image to AWS ECR..."
                sh '''
                    aws ecr get-login-password --region us-east-1 | \
                        docker login --username AWS --password-stdin ${REGISTRY}
                    docker push ${DOCKER_IMAGE}
                    docker push ${REGISTRY}/${IMAGE_NAME}:latest
                '''
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo "Deploying to staging EKS cluster..."
                sh '''
                    kubectl set image deployment/myapp-staging \
                        myapp=${DOCKER_IMAGE} \
                        -n staging --record
                    kubectl rollout status deployment/myapp-staging -n staging
                '''
            }
        }

        stage('Smoke Tests') {
            steps {
                echo "Running smoke tests on staging..."
                sh '''
                    sleep 10
                    curl -f http://myapp-staging.staging.svc.cluster.local:3000/health \
                        || exit 1
                '''
            }
        }

        stage('Approval for Production') {
            steps {
                echo "Waiting for approval to deploy to production..."
                input message: 'Deploy to Production?', ok: 'Deploy'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo "Deploying to production EKS cluster..."
                sh '''
                    kubectl set image deployment/myapp-prod \
                        myapp=${DOCKER_IMAGE} \
                        -n production --record
                    kubectl rollout status deployment/myapp-prod -n production
                '''
            }
        }
    }

    post {
        always {
            echo "Cleaning up..."
            sh 'docker logout'
        }
        success {
            echo "Pipeline succeeded!"
            // Send Slack notification
            // slackSend(channel: '#devops', message: "Deployment successful: ${IMAGE_TAG}")
        }
        failure {
            echo "Pipeline failed!"
            // Send Slack notification with error details
        }
    }
}
```

**Key points to explain:**
- ✅ Environment variables for secrets (AWS creds, tokens)
- ✅ Checkout → Build → Test → Scan → Push → Deploy flow
- ✅ Security scanning (SonarQube, Trivy)
- ✅ Manual approval gate before production
- ✅ Rollout status check (waits until deployment is ready)
- ✅ Post-build actions (cleanup, notifications)

**They might ask:**
- "How would you handle secrets?" → Answer: Use Jenkins credentials or AWS Secrets Manager
- "What if Trivy finds critical vulnerabilities?" → Answer: Fail the build, require fixes before deployment
- "How do you roll back if something goes wrong?" → Answer: `kubectl rollout undo` or deploy previous image tag

---

## 3️⃣ KUBERNETES MANIFEST FILES (High Likelihood)

**Question:** "Write Kubernetes manifests to deploy a Node.js microservice with 3 replicas, including Deployment, Service, ConfigMap, and resource limits. Include health checks."

**Your Answer:**

```yaml
---
# ConfigMap for application configuration
apiVersion: v1
kind: ConfigMap
metadata:
  name: myapp-config
  namespace: production
data:
  NODE_ENV: "production"
  LOG_LEVEL: "info"
  PORT: "3000"

---
# Deployment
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
      # Security context
      securityContext:
        runAsNonRoot: true
        runAsUser: 1001
        fsReadOnlyRootFilesystem: true

      containers:
      - name: myapp
        image: 123456789.dkr.ecr.us-east-1.amazonaws.com/myapp:v1.0
        imagePullPolicy: IfNotPresent
        
        ports:
        - name: http
          containerPort: 3000
          protocol: TCP
        
        # Environment variables from ConfigMap
        envFrom:
        - configMapRef:
            name: myapp-config
        
        # Resource requests and limits
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        
        # Readiness probe (when to send traffic)
        readinessProbe:
          httpGet:
            path: /health
            port: http
          initialDelaySeconds: 10
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 3
        
        # Liveness probe (restart if unhealthy)
        livenessProbe:
          httpGet:
            path: /health
            port: http
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 3
          failureThreshold: 3
        
        # Startup probe (for slow-starting apps)
        startupProbe:
          httpGet:
            path: /health
            port: http
          initialDelaySeconds: 0
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 30
        
        # Security context for container
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities:
            drop:
            - ALL
        
        # Volume mounts for temporary files
        volumeMounts:
        - name: tmp
          mountPath: /tmp
        - name: cache
          mountPath: /app/cache
      
      # Volumes
      volumes:
      - name: tmp
        emptyDir: {}
      - name: cache
        emptyDir: {}
      
      # Pod disruption budget (for high availability)
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values:
                  - myapp
              topologyKey: kubernetes.io/hostname

---
# Service
apiVersion: v1
kind: Service
metadata:
  name: myapp
  namespace: production
  labels:
    app: myapp
spec:
  type: ClusterIP
  selector:
    app: myapp
  ports:
  - name: http
    port: 80
    targetPort: http
    protocol: TCP
  sessionAffinity: ClientIP

---
# Horizontal Pod Autoscaler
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
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

**Key points to highlight:**
- ✅ ConfigMap for configuration management
- ✅ 3 replicas for high availability
- ✅ Resource requests/limits (prevents overcommit)
- ✅ Readiness, liveness, startup probes (reliability)
- ✅ Security context (non-root user, read-only filesystem)
- ✅ Pod anti-affinity (spread across nodes)
- ✅ HPA for auto-scaling based on metrics

**They might ask:**
- "What's the difference between readiness and liveness?" → Answer: Readiness = ready to serve traffic, Liveness = if not healthy, restart the pod
- "How would you handle database migrations?" → Answer: Use init containers or Jobs that run before deployment
- "How do you handle secrets?" → Answer: Use Kubernetes Secrets or external secret management (AWS Secrets Manager)

---

## 4️⃣ TERRAFORM MODULE (Medium Likelihood)

**Question:** "Write a Terraform module to create an EKS cluster with auto-scaling node groups."

**Your Answer:**

### File: `modules/eks/main.tf`

```hcl
# EKS Cluster
resource "aws_eks_cluster" "main" {
  name            = var.cluster_name
  role_arn        = aws_iam_role.cluster.arn
  version         = var.kubernetes_version

  vpc_config {
    subnet_ids              = var.subnet_ids
    endpoint_private_access = true
    endpoint_public_access  = true
    public_access_cidrs     = var.allowed_cidr_blocks
  }

  # Enable control plane logging
  enabled_cluster_log_types = [
    "api",
    "audit",
    "authenticator",
    "controllerManager",
    "scheduler"
  ]

  depends_on = [
    aws_iam_role_policy_attachment.cluster_policy
  ]

  tags = {
    Name        = var.cluster_name
    Environment = var.environment
  }
}

# EKS Node Group
resource "aws_eks_node_group" "main" {
  cluster_name    = aws_eks_cluster.main.name
  node_group_name = "${var.cluster_name}-node-group"
  node_role_arn   = aws_iam_role.node.arn
  subnet_ids      = var.subnet_ids
  version         = var.kubernetes_version

  scaling_config {
    desired_size = var.desired_size
    max_size     = var.max_size
    min_size     = var.min_size
  }

  instance_types = var.instance_types

  # Update strategy
  update_config {
    max_unavailable_percentage = 25
  }

  # IAM instance profile
  launch_template {
    id      = aws_launch_template.node.id
    version = aws_launch_template.node.latest_version_number
  }

  tags = {
    Name        = "${var.cluster_name}-node-group"
    Environment = var.environment
  }

  depends_on = [
    aws_iam_role_policy_attachment.node_policy,
    aws_iam_role_policy_attachment.cni_policy
  ]
}

# Launch template for node customization
resource "aws_launch_template" "node" {
  name_prefix = "${var.cluster_name}-"
  description = "Launch template for ${var.cluster_name}"

  block_device_mappings {
    device_name = "/dev/xvda"

    ebs {
      volume_size           = var.root_volume_size
      volume_type           = "gp3"
      delete_on_termination = true
      encrypted             = true
    }
  }

  metadata_options {
    http_endpoint               = "enabled"
    http_tokens                 = "required"  # IMDSv2 only
    http_put_response_hop_limit = 1
  }

  monitoring {
    enabled = true
  }

  tag_specifications {
    resource_type = "instance"
    tags = {
      Name = "${var.cluster_name}-node"
    }
  }
}

# CloudWatch Log Group for cluster logs
resource "aws_cloudwatch_log_group" "cluster" {
  name              = "/aws/eks/${var.cluster_name}/cluster"
  retention_in_days = var.log_retention_days

  tags = {
    Name        = "${var.cluster_name}-logs"
    Environment = var.environment
  }
}

# OIDC Provider for IRSA (IAM Roles for Service Accounts)
data "tls_certificate" "cluster" {
  url = aws_eks_cluster.main.identity[0].oidc[0].issuer
}

resource "aws_iam_openid_connect_provider" "cluster" {
  client_id_list  = ["sts.amazonaws.com"]
  thumbprint_list = [data.tls_certificate.cluster.certificates[0].sha1_fingerprint]
  url             = aws_eks_cluster.main.identity[0].oidc[0].issuer

  tags = {
    Name = "${var.cluster_name}-oidc"
  }
}
```

### File: `modules/eks/iam.tf`

```hcl
# EKS Cluster IAM Role
resource "aws_iam_role" "cluster" {
  name = "${var.cluster_name}-cluster-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Principal = {
          Service = "eks.amazonaws.com"
        }
        Action = "sts:AssumeRole"
      }
    ]
  })
}

resource "aws_iam_role_policy_attachment" "cluster_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
  role       = aws_iam_role.cluster.name
}

# EKS Node IAM Role
resource "aws_iam_role" "node" {
  name = "${var.cluster_name}-node-role"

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

resource "aws_iam_role_policy_attachment" "node_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy"
  role       = aws_iam_role.node.name
}

resource "aws_iam_role_policy_attachment" "cni_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy"
  role       = aws_iam_role.node.name
}

resource "aws_iam_role_policy_attachment" "registry_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly"
  role       = aws_iam_role.node.name
}
```

### File: `modules/eks/variables.tf`

```hcl
variable "cluster_name" {
  description = "Name of the EKS cluster"
  type        = string
}

variable "environment" {
  description = "Environment name"
  type        = string
}

variable "kubernetes_version" {
  description = "Kubernetes version"
  type        = string
  default     = "1.28"
}

variable "subnet_ids" {
  description = "Subnet IDs for the cluster"
  type        = list(string)
}

variable "desired_size" {
  description = "Desired number of nodes"
  type        = number
  default     = 3
}

variable "min_size" {
  description = "Minimum number of nodes"
  type        = number
  default     = 2
}

variable "max_size" {
  description = "Maximum number of nodes"
  type        = number
  default     = 10
}

variable "instance_types" {
  description = "EC2 instance types"
  type        = list(string)
  default     = ["t3.medium"]
}

variable "root_volume_size" {
  description = "Root volume size in GB"
  type        = number
  default     = 50
}

variable "log_retention_days" {
  description = "CloudWatch log retention in days"
  type        = number
  default     = 7
}

variable "allowed_cidr_blocks" {
  description = "CIDR blocks allowed to access cluster"
  type        = list(string)
  default     = ["0.0.0.0/0"]
}
```

### File: `modules/eks/outputs.tf`

```hcl
output "cluster_id" {
  description = "The name/id of the EKS cluster"
  value       = aws_eks_cluster.main.id
}

output "cluster_arn" {
  description = "The Amazon Resource Name (ARN) of the cluster"
  value       = aws_eks_cluster.main.arn
}

output "cluster_endpoint" {
  description = "Endpoint for EKS control plane"
  value       = aws_eks_cluster.main.endpoint
}

output "cluster_certificate_authority_data" {
  description = "Base64 encoded certificate data"
  value       = aws_eks_cluster.main.certificate_authority[0].data
  sensitive   = true
}

output "oidc_provider_arn" {
  description = "ARN of the OIDC provider"
  value       = aws_iam_openid_connect_provider.cluster.arn
}

output "node_group_id" {
  description = "EKS node group ID"
  value       = aws_eks_node_group.main.id
}
```

### How to use this module:

```hcl
module "eks" {
  source = "./modules/eks"

  cluster_name       = "production-cluster"
  environment        = "production"
  kubernetes_version = "1.28"
  subnet_ids         = var.private_subnet_ids
  desired_size       = 3
  max_size           = 10
  instance_types     = ["t3.medium", "t3.large"]
}
```

**Key points to highlight:**
- ✅ Modular design (reusable)
- ✅ Auto-scaling node groups
- ✅ IAM roles with least privilege
- ✅ Logging enabled for audit trail
- ✅ OIDC provider for IRSA (service accounts)
- ✅ Security best practices (IMDSv2, encryption)
- ✅ Outputs for easy reference

---

## 5️⃣ BONUS: CI/CD Pipeline Flow Diagram (They might ask you to explain)

**Question:** "Walk me through your entire CI/CD pipeline from code commit to production deployment."

**Your Answer (describe this flow):**

```
Developer commits code
        ↓
GitHub webhook triggers Jenkins
        ↓
Stage 1: Checkout code from GitHub
        ↓
Stage 2: Build application (npm install, compile)
        ↓
Stage 3: Run unit tests
        ↓
Stage 4: Static code analysis (SonarQube SAST)
        ↓
Stage 5: Build Docker image
        ↓
Stage 6: Scan container with Trivy (check for CVEs)
        ↓
[If vulnerabilities found → FAIL build, alert developer]
        ↓
Stage 7: Push image to AWS ECR
        ↓
Stage 8: Deploy to Staging EKS cluster
        ↓
Stage 9: Run smoke tests on staging
        ↓
Stage 10: Manual approval gate (human review)
        ↓
Stage 11: Deploy to Production EKS cluster
        ↓
Stage 12: Health checks and monitoring
        ↓
[If deployment fails → Automatic rollback to previous version]
```

**Explain each stage:**
- Early failure detection (tests before deployment)
- Security scanning prevents vulnerable code from deploying
- Staging environment for validation
- Manual approval adds human oversight
- Automatic rollback ensures reliability

---

## 🎯 How to Prepare:

1. **Practice writing these on paper or a text editor** (not IDE with autocomplete)
2. **Understand why each line matters** (don't just memorize)
3. **Be ready to explain trade-offs:**
   - "Why multi-stage Docker build?" → Smaller images, faster deployments
   - "Why readiness probe?" → Ensure traffic only goes to healthy pods
   - "Why Terraform modules?" → Reusability, consistency

4. **Have variations ready:**
   - Python app? Java app? Adjust Dockerfile accordingly
   - GitLab CI? Azure DevOps? Same logic, different syntax
   - ECS instead of EKS? Similar concepts, different service

5. **Common follow-up questions:**
   - "How would you monitor this?" → Prometheus, Grafana, CloudWatch
   - "What about disaster recovery?" → Multi-region setup, backups
   - "How do you handle secrets?" → AWS Secrets Manager, not in code
   - "Scale this to 100 microservices?" → Helm charts, GitOps, ArgoCD

---

## ✅ Interview Tips:

- Don't try to write perfect code—write working code
- Explain what you're doing as you write
- Ask clarifying questions ("Should this be multi-region?")
- Admit if you don't remember exact syntax ("I'd look up the exact port number")
- Focus on security, reliability, scalability (the big picture)

Good luck! 🚀
