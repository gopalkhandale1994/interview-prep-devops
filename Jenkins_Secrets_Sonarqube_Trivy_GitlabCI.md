# Jenkins Secrets Management, Integrations, Pipeline Types & GitLab CI/CD

---

## 1️⃣ JENKINS SECRETS MANAGEMENT

### A. Types of Secrets in Jenkins

```
1. AWS Credentials (access keys, secret keys)
2. Docker Registry Credentials (username, password, token)
3. GitHub/GitLab Tokens (for repo access)
4. SonarQube Token (code quality)
5. Database Passwords
6. API Keys (third-party services)
7. Kubernetes Kubeconfig (for deployments)
8. SSH Keys (for server access)
```

### B. Store Secrets in Jenkins (3 Methods)

**Method 1: Jenkins Credentials Plugin (UI)**

```
Jenkins Dashboard → Manage Jenkins → Manage Credentials

Step 1: Click "System" (under Stores scoped to Jenkins)
Step 2: Click "Global credentials"
Step 3: Click "Add Credentials"

Select type:
- Username with password (for DockerHub, GitHub)
- Secret text (for API keys, tokens)
- SSH Username with private key (for servers)
- AWS Credentials (for AWS)
```

**Visual:**
```
Jenkins Credentials Store
├── Global Credentials
│   ├── docker-credentials (Username/Password)
│   ├── github-token (Secret text)
│   ├── sonarqube-token (Secret text)
│   ├── aws-credentials (AWS Credentials)
│   └── kubernetes-secret (Secret text)
```

**Method 2: Store Credentials in Jenkinsfile (Declarative)**

```groovy
pipeline {
    agent any

    environment {
        // Reference stored credentials
        DOCKER_CREDS = credentials('docker-credentials')
        AWS_CREDS = credentials('aws-credentials')
        SONAR_TOKEN = credentials('sonarqube-token')
        GITHUB_TOKEN = credentials('github-token')
        
        // Jenkins automatically masks these in logs!
        REGISTRY = "docker.io"
    }

    stages {
        stage('Use Secrets') {
            steps {
                script {
                    echo "Docker Username: ${DOCKER_CREDS_USR}"
                    echo "Docker Password: ${DOCKER_CREDS_PSW}"
                    
                    echo "AWS Access Key: ${AWS_CREDS_KEY}"
                    echo "AWS Secret Key: ${AWS_CREDS_SECRET}"
                    
                    echo "Sonar Token: ${SONAR_TOKEN}"
                    
                    // In logs, passwords show as: ****
                }
            }
        }

        stage('Docker Login') {
            steps {
                sh '''
                    echo "${DOCKER_CREDS_PSW}" | \
                    docker login -u "${DOCKER_CREDS_USR}" --password-stdin ${REGISTRY}
                '''
            }
        }

        stage('AWS Operations') {
            steps {
                sh '''
                    aws configure set aws_access_key_id ${AWS_CREDS_KEY}
                    aws configure set aws_secret_access_key ${AWS_CREDS_SECRET}
                    aws s3 ls
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout ${REGISTRY}'
        }
    }
}
```

**Important: Secret Masking in Logs**
```
// Jenkins automatically masks secrets:

❌ BAD Output (before fix):
12:34:56 Docker login with password: dkr_pat_abc123def456ghi789

✅ GOOD Output (after fix):
12:34:56 Docker login with password: ****
```

**Method 3: HashiCorp Vault Integration (Enterprise)**

```groovy
// For large organizations, use external vault

pipeline {
    agent any

    options {
        // Use Vault plugin
        timestamps()
    }

    stages {
        stage('Get Secrets from Vault') {
            steps {
                withVault([
                    vaultSecrets: [
                        [path: 'secret/data/docker', secretValues: [
                            [envVar: 'DOCKER_USER', vaultKey: 'username'],
                            [envVar: 'DOCKER_PASS', vaultKey: 'password']
                        ]],
                        [path: 'secret/data/sonarqube', secretValues: [
                            [envVar: 'SONAR_TOKEN', vaultKey: 'token']
                        ]],
                        [path: 'secret/data/aws', secretValues: [
                            [envVar: 'AWS_KEY', vaultKey: 'access_key'],
                            [envVar: 'AWS_SECRET', vaultKey: 'secret_key']
                        ]]
                    ]
                ]) {
                    sh '''
                        echo "Using secrets from Vault"
                        docker login -u ${DOCKER_USER} -p ${DOCKER_PASS}
                        sonar-scanner -Dsonar.login=${SONAR_TOKEN}
                    '''
                }
            }
        }
    }
}
```

---

### C. Best Practices for Secrets

```groovy
pipeline {
    agent any

    environment {
        // ✓ DO: Reference stored credentials
        DOCKER_CREDS = credentials('docker-credentials')
        
        // ✗ DON'T: Hardcode credentials
        // DOCKER_PASS = "dkr_pat_abc123..."
    }

    stages {
        stage('Good Secret Usage') {
            steps {
                sh '''
                    // ✓ Good: Use variable substitution
                    docker login -u "${DOCKER_CREDS_USR}" \
                                -p "${DOCKER_CREDS_PSW}"
                    
                    // ✗ Bad: Printing secrets (accidentally)
                    # Don't do: echo "${DOCKER_CREDS_PSW}"
                    
                    // ✓ Good: Jenkins masks it anyway
                    # Even if you print, Jenkins shows: ****
                '''
            }
        }

        stage('Cleanup') {
            steps {
                sh 'docker logout'
                // Clear sensitive variables
            }
        }
    }
}
```

**Secret Rotation:**
```bash
# Every 90 days, rotate credentials
# Jenkins Credentials → Edit credential
# Update with new token/password
# All future builds use new credential
# Old builds unaffected (snapshot in time)
```

---

## 2️⃣ SONARQUBE INTEGRATION

### A. What is SonarQube?

```
SonarQube = Code Quality & Security Scanner
├── Static Code Analysis (SAST)
│   ├── Finds bugs (null pointer, logic errors)
│   ├── Code smells (complexity, duplication)
│   └── Security vulnerabilities
├── Test Coverage
│   ├── Line coverage (% of code tested)
│   └── Branch coverage
├── Code Metrics
│   ├── Complexity
│   ├── Duplication
│   └── Technical debt
└── Quality Gates (pass/fail criteria)
```

### B. Install SonarQube

**Option 1: Docker (Easiest)**

```bash
# Start SonarQube
docker run -d \
  --name sonarqube \
  -p 9000:9000 \
  -e SONAR_JDBC_URL=jdbc:postgresql://db:5432/sonar \
  -e SONAR_JDBC_USERNAME=sonar \
  -e SONAR_JDBC_PASSWORD=sonar \
  sonarqube:latest

# Access at http://localhost:9000
# Default login: admin / admin
```

**Option 2: Kubernetes**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sonarqube
spec:
  replicas: 1
  selector:
    matchLabels:
      app: sonarqube
  template:
    metadata:
      labels:
        app: sonarqube
    spec:
      containers:
      - name: sonarqube
        image: sonarqube:latest
        ports:
        - containerPort: 9000
        env:
        - name: SONAR_JDBC_URL
          value: jdbc:postgresql://postgres:5432/sonar
        - name: SONAR_JDBC_USERNAME
          valueFrom:
            secretKeyRef:
              name: sonar-secrets
              key: username
        - name: SONAR_JDBC_PASSWORD
          valueFrom:
            secretKeyRef:
              name: sonar-secrets
              key: password
        resources:
          requests:
            memory: "2Gi"
            cpu: "1000m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
```

### C. Generate SonarQube Token

```
SonarQube UI:
1. Login as admin
2. Click Profile (top-right)
3. Click "My Account"
4. Click "Security" tab
5. Click "Generate Tokens"
6. Give name: "Jenkins"
7. Click "Generate"
8. Copy token: squ_abc123def456ghi789...

Save this in Jenkins Credentials as: sonarqube-token
```

### D. Integrate SonarQube with Jenkins

**Step 1: Install SonarQube Scanner Plugin**

```
Jenkins → Manage Jenkins → Manage Plugins
Search: "SonarQube Scanner"
Install "SonarQube Scanner for Jenkins"
Restart Jenkins
```

**Step 2: Configure SonarQube Server**

```
Jenkins → Manage Jenkins → Configure System
Scroll to: SonarQube Servers
Click: Add SonarQube
Name: SonarQube
Server URL: http://sonarqube:9000
Server authentication token: (select sonarqube-token)
Save
```

**Step 3: Add to Jenkinsfile**

```groovy
pipeline {
    agent any

    tools {
        // Use SonarQube Scanner installed on Jenkins
        'SonarQubeScanner' {
            installation 'SonarQube Scanner 4.8'
        }
    }

    environment {
        SONAR_TOKEN = credentials('sonarqube-token')
        SONAR_HOST_URL = 'http://sonarqube:9000'
    }

    stages {
        stage('Build') {
            steps {
                sh 'npm install'
                sh 'npm run build'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    withSonarQubeEnv('SonarQube') {
                        sh '''
                            sonar-scanner \
                              -Dsonar.projectKey=myapp \
                              -Dsonar.sources=src \
                              -Dsonar.tests=tests \
                              -Dsonar.typescript.lcov.reportPaths=coverage/lcov.info \
                              -Dsonar.projectVersion=${BUILD_NUMBER} \
                              -Dsonar.login=${SONAR_TOKEN}
                        '''
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                script {
                    // Wait for SonarQube to finish analysis
                    timeout(time: 5, unit: 'MINUTES') {
                        waitForQualityGate abortPipeline: true
                    }
                }
            }
        }
    }
}
```

### E. Quality Gates (Pass/Fail Criteria)

**Create Custom Quality Gate:**

```
SonarQube UI:
1. Go to: Quality Gates
2. Click: Create
3. Name: "MyApp Production"
4. Add conditions:
   ✓ Coverage >= 80%
   ✓ Duplicated Lines <= 3%
   ✓ Bugs == 0
   ✓ Security Hotspots >= 0 (review all)
   ✓ Code Smells <= 10
5. Set as: Default Quality Gate

Now every scan checks against these rules
```

**Pipeline Integration:**

```groovy
stage('Quality Gate') {
    steps {
        script {
            def qg = waitForQualityGate()
            
            if (qg.status != 'OK') {
                echo "Quality Gate failed: ${qg.status}"
                
                // Option 1: Fail the build
                error("Quality Gate failed!")
                
                // Option 2: Warn but continue
                // unstable("Quality Gate failed but continuing")
            }
        }
    }
}
```

### F. SonarQube Dashboard

**What you see in Dashboard:**

```
Project: myapp

Overall Status: ❌ FAILED (Quality Gate)
├─ Coverage: 75% (target: 80%) ❌
├─ Bugs: 3 ❌
├─ Code Smells: 25
├─ Duplicates: 2.5% (target: 3%) ✓
├─ Security Hotspots: 1
│  ├── SQL Injection Risk (file: api.js:45)
│  ├── Hardcoded Password (file: config.js:12)
│  └── Cross-Site Scripting (file: form.js:78)
└─ Maintainability: D (Complex code)
```

**View Detailed Issues:**

```
Click on any issue to see:
- File name and line number
- Problem description
- Why it's a problem
- How to fix it
- Severity (Critical/Major/Minor)
```

---

## 3️⃣ TRIVY INTEGRATION (Container Security)

### A. What is Trivy?

```
Trivy = Container & Vulnerability Scanner
├── Scans Docker images for CVEs
├── Scans Kubernetes configs for security issues
├── Scans Filesystems for vulnerable packages
├── Generates reports (JSON, SARIF, HTML)
└── CI/CD friendly (exit codes, fast)
```

### B. Install Trivy

```bash
# On Jenkins server
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin

# Or Docker
docker run aquasec/trivy image --help

# Or Jenkins Plugin
# Jenkins → Manage Plugins → Search "Trivy"
# Install "Aqua Security: Trivy"
```

### C. Integrate Trivy into Jenkins Pipeline

**Simple Scanning:**

```groovy
stage('Scan Image with Trivy') {
    steps {
        sh '''
            # Scan Docker image
            trivy image --format json \
              --output trivy-report.json \
              myapp:${BUILD_NUMBER}
            
            # Display summary
            trivy image myapp:${BUILD_NUMBER}
        '''
    }
}
```

**With Severity Filtering:**

```groovy
stage('Scan & Block High Severity') {
    steps {
        sh '''
            # Fail if HIGH or CRITICAL found
            trivy image \
              --severity HIGH,CRITICAL \
              --exit-code 1 \
              myapp:${BUILD_NUMBER}
        '''
    }
}
```

**Complete Scanning Pipeline:**

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = "myapp"
        IMAGE_TAG = "${BUILD_NUMBER}"
        REGISTRY = "123456789.dkr.ecr.us-east-1.amazonaws.com"
    }

    stages {
        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} .
                    docker tag ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} \
                             ${REGISTRY}/${IMAGE_NAME}:latest
                '''
            }
        }

        stage('Scan Image - Critical') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'FAILURE') {
                    sh '''
                        echo "Scanning for CRITICAL vulnerabilities..."
                        trivy image \
                          --severity CRITICAL \
                          --exit-code 1 \
                          --format json \
                          --output trivy-critical.json \
                          ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                    '''
                }
            }
        }

        stage('Scan Image - High') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE') {
                    sh '''
                        echo "Scanning for HIGH vulnerabilities..."
                        trivy image \
                          --severity HIGH \
                          --exit-code 1 \
                          --format json \
                          --output trivy-high.json \
                          ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                    '''
                }
            }
        }

        stage('Scan Image - All') {
            steps {
                sh '''
                    echo "Full vulnerability scan..."
                    trivy image \
                      --format table \
                      --format sarif \
                      --output trivy-all.sarif \
                      ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }

        stage('Publish Results') {
            steps {
                publishHTML([
                    reportDir: '.',
                    reportFiles: 'trivy-all.sarif',
                    reportName: 'Trivy Security Report'
                ])
            }
        }

        stage('Push to Registry') {
            when {
                expression {
                    // Only push if security scan passed
                    return currentBuild.result == null || \
                           currentBuild.result == 'SUCCESS'
                }
            }
            steps {
                sh '''
                    aws ecr get-login-password --region us-east-1 | \
                      docker login --username AWS --password-stdin ${REGISTRY}
                    docker push ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                    docker push ${REGISTRY}/${IMAGE_NAME}:latest
                '''
            }
        }
    }

    post {
        always {
            // Archive security reports
            archiveArtifacts artifacts: 'trivy-*.json,trivy-*.sarif',
                             allowEmptyArchive: true
            
            // Cleanup
            sh 'docker logout ${REGISTRY}'
        }
        
        failure {
            echo "❌ Build failed due to security vulnerabilities"
        }
        
        success {
            echo "✓ All security checks passed"
        }
    }
}
```

### D. Trivy with Kubernetes Manifests

```groovy
stage('Scan Kubernetes YAML') {
    steps {
        sh '''
            # Scan K8s manifests for misconfigurations
            trivy config ./k8s/ \
              --format json \
              --output trivy-k8s.json
            
            # Examples of what it finds:
            # - Containers running as root
            # - No resource limits
            # - Missing security context
            # - Exposed ports
        '''
    }
}
```

---

## 4️⃣ JENKINS PIPELINE TYPES

### A. Declarative Pipeline (Recommended - 80% of use cases)

**Advantages:**
- ✓ Simple syntax
- ✓ Easier to read
- ✓ Pre-defined structure
- ✓ Built-in validations

```groovy
pipeline {
    agent any
    
    options {
        timestamps()
        timeout(time: 1, unit: 'HOURS')
    }
    
    parameters {
        string(name: 'ENVIRONMENT', defaultValue: 'staging', description: 'Environment')
        booleanParam(name: 'DEPLOY', defaultValue: false, description: 'Deploy?')
    }

    environment {
        REGISTRY = "docker.io"
        BUILD_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'npm install && npm run build'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
        }

        stage('Deploy') {
            when {
                expression { params.DEPLOY == true }
            }
            steps {
                echo "Deploying to ${params.ENVIRONMENT}"
            }
        }
    }

    post {
        always {
            echo "Pipeline finished"
        }
        
        success {
            echo "✓ Pipeline succeeded"
        }
        
        failure {
            echo "✗ Pipeline failed"
        }
        
        unstable {
            echo "⚠ Pipeline unstable"
        }
    }
}
```

### B. Scripted Pipeline (Advanced - Complex Logic)

**When to use:** Complex workflows, advanced control flow, multiple conditions

```groovy
node('linux') {
    try {
        stage('Checkout') {
            checkout scm
        }

        stage('Build') {
            sh 'npm install && npm run build'
        }

        stage('Test') {
            // Complex logic - run different tests based on branch
            if (env.BRANCH_NAME == 'main') {
                sh 'npm run test:full'
            } else {
                sh 'npm run test:quick'
            }
        }

        stage('Quality Gate') {
            def result = sh(
                script: 'npm run sonar',
                returnStatus: true
            )
            
            if (result != 0) {
                currentBuild.result = 'UNSTABLE'
            }
        }

        stage('Security Scan') {
            parallel(
                'SAST': {
                    sh 'sonar-scanner'
                },
                'Container Scan': {
                    sh 'trivy image myapp'
                },
                'Dependency Check': {
                    sh 'npm audit'
                }
            )
        }

        stage('Deploy') {
            if (env.BRANCH_NAME == 'main' && currentBuild.result != 'UNSTABLE') {
                sh 'kubectl apply -f k8s/'
                echo "✓ Deployed to production"
            } else {
                echo "⚠ Skipping deployment (branch: ${env.BRANCH_NAME})"
            }
        }

    } catch (Exception e) {
        echo "Pipeline failed: ${e}"
        currentBuild.result = 'FAILURE'
        throw e
    } finally {
        // Cleanup
        sh 'docker logout'
    }
}
```

### C. Differences: Declarative vs Scripted

| Feature | Declarative | Scripted |
|---------|-------------|----------|
| Syntax | Simple, structured | Groovy-based, flexible |
| Learning curve | Easy | Hard |
| Error handling | Built-in | Manual (try/catch) |
| Performance | Same | Same |
| When to use | 80% of cases | Complex logic |
| Example | `pipeline { stages { ... } }` | `node { stage { ... } }` |

---

## 5️⃣ GITLAB CI/CD

### A. What is GitLab CI/CD?

```
GitLab CI/CD = Native CI/CD in GitLab
├── No separate Jenkins needed (integrated)
├── Runs in containers by default
├── Pipeline defined in .gitlab-ci.yml
├── GitOps-friendly
└── Cheaper (no Jenkins infrastructure)
```

### B. Basic GitLab CI/CD Structure

**File:** `.gitlab-ci.yml` (in root of repo)

```yaml
# Define when to run tests
stages:
  - build
  - test
  - scan
  - deploy

# Global variables
variables:
  REGISTRY: "registry.gitlab.com"
  DOCKER_IMAGE: "$REGISTRY/$CI_PROJECT_PATH"

# Build stage
build:
  stage: build
  image: node:18
  script:
    - npm install
    - npm run build
  artifacts:
    paths:
      - dist/
    expire_in: 1 hour
  only:
    - merge_requests
    - main

# Test stage
test:unit:
  stage: test
  image: node:18
  script:
    - npm install
    - npm test -- --coverage
  coverage: '/Coverage: \d+\.\d+%/'
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml

test:lint:
  stage: test
  image: node:18
  script:
    - npm install
    - npm run lint

# Security scanning
scan:sast:
  stage: scan
  image: returntocorp/semgrep
  script:
    - semgrep --json -o sast-report.json src/
  artifacts:
    reports:
      sast: sast-report.json
  only:
    - merge_requests

scan:sonarqube:
  stage: scan
  image: node:18
  script:
    - npm install
    - npx sonar-scanner
      -Dsonar.projectKey=myapp
      -Dsonar.sources=src
      -Dsonar.host.url=$SONAR_HOST_URL
      -Dsonar.login=$SONAR_TOKEN
  only:
    - merge_requests
    - main

# Container scanning
scan:container:
  stage: scan
  image: aquasec/trivy
  script:
    - trivy image --format json --output trivy-report.json $DOCKER_IMAGE:$CI_COMMIT_SHA
  artifacts:
    reports:
      container_scanning: trivy-report.json
  only:
    - main

# Deploy to staging
deploy:staging:
  stage: deploy
  image: bitnami/kubectl
  script:
    - kubectl set image deployment/myapp-staging
        myapp=$DOCKER_IMAGE:$CI_COMMIT_SHA
        -n staging
    - kubectl rollout status deployment/myapp-staging -n staging
  only:
    - main
  environment:
    name: staging
    url: https://staging.myapp.com

# Deploy to production (manual)
deploy:production:
  stage: deploy
  image: bitnami/kubectl
  script:
    - kubectl set image deployment/myapp
        myapp=$DOCKER_IMAGE:$CI_COMMIT_SHA
        -n production
    - kubectl rollout status deployment/myapp -n production
  only:
    - main
  when: manual
  environment:
    name: production
    url: https://myapp.com
```

### C. GitLab CI/CD vs Jenkins

| Feature | GitLab CI/CD | Jenkins |
|---------|-------------|---------|
| Setup | Integrated, no installation | Separate server needed |
| Configuration | .gitlab-ci.yml | Jenkinsfile |
| Runner | Container-based | Agents/executors |
| Cost | Free (GitLab) | Server + maintenance |
| Learning | Easy (YAML) | Moderate (Groovy) |
| Maturity | Mature (good for most) | Very mature (enterprise) |
| Plugins | Built-in integrations | 1000+ plugins |

### D. GitLab Runner Setup

**What is a Runner?**
```
Runner = Machine that executes GitLab CI/CD jobs
├── Kubernetes runner (pod per job)
├── Docker runner (container per job)
├── Shell runner (runs on host)
└── SSH runner (remote machines)
```

**Install Docker Runner:**

```bash
# 1. Install GitLab Runner
curl -L https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh | sudo bash
sudo apt-get install gitlab-runner

# 2. Register Runner
sudo gitlab-runner register \
  --url https://gitlab.com/ \
  --registration-token <YOUR_TOKEN> \
  --executor docker \
  --docker-image ubuntu:20.04 \
  --description "Docker Runner"

# 3. Start runner
sudo gitlab-runner start
```

**Register Kubernetes Runner (Better for scaling):**

```bash
# Using Helm
helm repo add gitlab https://charts.gitlab.io
helm install gitlab-runner gitlab/gitlab-runner \
  --set gitlabUrl=https://gitlab.com/ \
  --set gitlabRegistrationToken=<TOKEN> \
  --set runners.tags="kubernetes"
```

### E. GitLab CI/CD Environment Variables

**Define Variables in `.gitlab-ci.yml`:**

```yaml
variables:
  REGISTRY: "registry.gitlab.com"
  DB_HOST: "db.internal"

build:
  script:
    - echo "Registry: $REGISTRY"
    - echo "Database: $DB_HOST"
```

**Secure Variables (Masked in Logs):**

```
GitLab UI:
Project → Settings → CI/CD → Variables

Add:
Name: DOCKER_PASSWORD
Value: [your-secret-password]
✓ Masked
✓ Protected (only on main branch)

Then in .gitlab-ci.yml:
script:
  - docker login -u $DOCKER_USER -p $DOCKER_PASSWORD
  # Logs show: docker login -u myuser -p ****
```

### F. GitLab CI/CD Pipeline Conditions

```yaml
stages:
  - build
  - test
  - deploy

# Run on all branches
build:
  stage: build
  script: npm run build

# Only on main branch
test:production:
  stage: test
  script: npm test
  only:
    - main

# Only on merge requests
test:merge_request:
  stage: test
  script: npm run test:quick
  only:
    - merge_requests

# Run on specific branch pattern
deploy:staging:
  stage: deploy
  script: kubectl apply -f k8s/staging
  only:
    - /^release\/.*$/  # Matches: release/v1.0, release/v1.1, etc.

# Run on tags only
deploy:release:
  stage: deploy
  script: kubectl apply -f k8s/prod
  only:
    - tags

# Run when manual
deploy:manual:
  stage: deploy
  script: echo "Manual deployment"
  when: manual
  only:
    - main

# Skip job
skip:old_build:
  stage: build
  script: echo "Never runs"
  when: never
```

### G. Complete GitLab Pipeline Example

```yaml
# .gitlab-ci.yml - Production-ready

stages:
  - build
  - test
  - scan
  - deploy

variables:
  REGISTRY: "$CI_REGISTRY"
  DOCKER_IMAGE: "$CI_REGISTRY_IMAGE"
  DOCKER_TLS_CERTDIR: "/certs"
  SONAR_HOST_URL: "http://sonarqube.internal:9000"

build:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  before_script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
  script:
    - docker build -t $DOCKER_IMAGE:$CI_COMMIT_SHA .
    - docker tag $DOCKER_IMAGE:$CI_COMMIT_SHA $DOCKER_IMAGE:latest
    - docker push $DOCKER_IMAGE:$CI_COMMIT_SHA
    - docker push $DOCKER_IMAGE:latest
  only:
    - main
    - merge_requests

test:unit:
  stage: test
  image: node:18
  script:
    - npm ci
    - npm test -- --coverage
  coverage: '/Coverage: \d+\.\d+%/'
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml
  allow_failure: false

test:lint:
  stage: test
  image: node:18
  script:
    - npm ci
    - npm run lint
  allow_failure: true

scan:sonarqube:
  stage: scan
  image: node:18
  script:
    - npm ci
    - npx sonar-scanner
      -Dsonar.projectKey=$CI_PROJECT_PATH_SLUG
      -Dsonar.sources=src
      -Dsonar.host.url=$SONAR_HOST_URL
      -Dsonar.login=$SONAR_TOKEN
  only:
    - main
    - merge_requests

scan:trivy:
  stage: scan
  image: aquasec/trivy:latest
  script:
    - trivy image --severity HIGH,CRITICAL --exit-code 1 $DOCKER_IMAGE:$CI_COMMIT_SHA
  only:
    - main

scan:secrets:
  stage: scan
  image: trufflesecurity/trufflehog:latest
  script:
    - trufflehog filesystem . --json
  allow_failure: true

deploy:staging:
  stage: deploy
  image: bitnami/kubectl:latest
  script:
    - kubectl set image deployment/myapp
        myapp=$DOCKER_IMAGE:$CI_COMMIT_SHA
        -n staging
    - kubectl rollout status deployment/myapp -n staging
  environment:
    name: staging
    url: https://staging.myapp.com
  only:
    - main

deploy:production:
  stage: deploy
  image: bitnami/kubectl:latest
  script:
    - kubectl set image deployment/myapp
        myapp=$DOCKER_IMAGE:$CI_COMMIT_SHA
        -n production
    - kubectl rollout status deployment/myapp -n production
  environment:
    name: production
    url: https://myapp.com
  when: manual
  only:
    - main
  needs:
    - scan:trivy
    - test:unit
```

---

## 6️⃣ JENKINS vs GITLAB CI/CD: QUICK COMPARISON

### Jenkins Pipeline Example

```groovy
pipeline {
    agent any
    
    environment {
        DOCKER_REGISTRY = "docker.io"
        SONAR_TOKEN = credentials('sonarqube-token')
    }
    
    stages {
        stage('Build') {
            steps {
                sh 'npm install && npm run build'
            }
        }
        
        stage('Test') {
            steps {
                sh 'npm test'
            }
        }
        
        stage('SonarQube') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'sonar-scanner'
                }
            }
        }
        
        stage('Trivy Scan') {
            steps {
                sh 'trivy image myapp:latest'
            }
        }
        
        stage('Deploy') {
            when { branch 'main' }
            steps {
                sh 'kubectl apply -f k8s/'
            }
        }
    }
}
```

### Same Pipeline in GitLab CI/CD

```yaml
stages:
  - build
  - test
  - scan
  - deploy

build:
  stage: build
  image: node:18
  script:
    - npm install
    - npm run build

test:
  stage: test
  image: node:18
  script:
    - npm test

sonarqube:
  stage: scan
  image: node:18
  script:
    - npx sonar-scanner -Dsonar.login=$SONAR_TOKEN

trivy:
  stage: scan
  image: aquasec/trivy
  script:
    - trivy image myapp:latest

deploy:
  stage: deploy
  image: bitnami/kubectl
  script:
    - kubectl apply -f k8s/
  only:
    - main
```

---

## 7️⃣ QUICK REFERENCE: JENKINS SECRETS CHECKLIST

✅ DO:
- Use Jenkins Credentials Store
- Reference credentials in Jenkinsfile: `credentials('secret-name')`
- Let Jenkins mask secrets in logs (automatic)
- Rotate credentials every 90 days
- Use least privilege (only permissions needed)
- Store in HashiCorp Vault for enterprise

❌ DON'T:
- Hardcode secrets in Jenkinsfile
- Print secrets to logs
- Store in Git repositories
- Use same credential for multiple services
- Share passwords over email/Slack

---

## 📊 DECISION MATRIX: JENKINS vs GITLAB CI/CD

| Scenario | Jenkins | GitLab CI/CD |
|----------|---------|-------------|
| Already have Jenkins | ✓ Use it | Consider for new projects |
| Starting fresh | ⚠ Complex setup | ✓ Easier start |
| Complex pipelines | ✓ More flexible | Still good |
| Security scanning integration | ✓ Many plugins | ✓ Built-in |
| Team size > 50 | ✓ Better scaling | ✓ Also good |
| Learning curve | Moderate | Easy |
| Cost | Server/maintenance | Included in GitLab |
| Enterprise features | ✓ Mature | Good |

