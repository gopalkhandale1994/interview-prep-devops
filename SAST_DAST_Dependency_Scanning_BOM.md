# SAST Implementation in GitHub + Jenkins, SAST/DAST/Dependency Scanning & BOM

---

## 1️⃣ SAST IMPLEMENTATION IN GITHUB + JENKINS

### What is SAST?

```
SAST = Static Application Security Testing
├── Scan source code for vulnerabilities
├── No compilation/execution needed
├── Finds: SQL injection, XSS, hardcoded credentials, etc.
├── When: During development (catch early)
├── Cost: Cheap (just scanning code)
└── Tools: SonarQube, Snyk, Semgrep, CodeQL

BENEFITS:
✓ Find bugs early (before production)
✓ Security best practices enforcement
✓ Cost-effective (prevent expensive production fixes)
✓ Compliance (GDPR, PCI-DSS requirement)
```

---

## 2️⃣ SETUP: SAST IN GITHUB REPOSITORY

### Method 1: GitHub CodeQL (Built-in, Free)

**Step 1: Enable CodeQL in Repository**

```
GitHub UI:
1. Repository → Security → Code scanning
2. Click "Set up code scanning"
3. Select "CodeQL analysis"
4. Click "Create CodeQL workflow"
5. Commit workflow file
```

**Step 2: Workflow File (Auto-generated)**

```yaml
# .github/workflows/codeql.yml
name: CodeQL

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  analyze:
    name: Analyze
    runs-on: ubuntu-latest
    permissions:
      actions: read
      contents: read
      security-events: write

    strategy:
      fail-fast: false
      matrix:
        language: [ 'javascript', 'python' ]

    steps:
    - name: Checkout repository
      uses: actions/checkout@v3

    - name: Initialize CodeQL
      uses: github/codeql-action/init@v2
      with:
        languages: ${{ matrix.language }}

    - name: Autobuild
      uses: github/codeql-action/autobuild@v2

    - name: Perform CodeQL Analysis
      uses: github/codeql-action/analyze@v2
```

**Results appear in:**
```
GitHub UI:
Repository → Security → Code scanning alerts

Example findings:
├── SQL injection vulnerability (High)
├── Hardcoded credentials (Critical)
├── XSS vulnerability (Medium)
└── Weak cryptography (Low)
```

---

### Method 2: SonarQube in GitHub (More Powerful)

**Step 1: Setup SonarQube**

```bash
# Option A: SonarCloud (cloud-hosted, free tier available)
# Visit: https://sonarcloud.io
# Sign up with GitHub
# Create organization

# Option B: Self-hosted SonarQube
docker run -d \
  --name sonarqube \
  -p 9000:9000 \
  -e SONAR_JDBC_URL=jdbc:postgresql://db:5432/sonar \
  sonarqube:latest
```

**Step 2: Create GitHub Workflow for SonarQube**

```yaml
# .github/workflows/sonar.yml
name: SonarQube Scan

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  sonarqube:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
      with:
        fetch-depth: 0  # Full history for better analysis

    - name: Set up Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'

    - name: Install dependencies
      run: npm ci

    - name: Run tests with coverage
      run: npm test -- --coverage --coverage-reporters=lcov

    - name: SonarQube Scan
      uses: SonarSource/sonarcloud-github-action@master
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
      with:
        args: >
          -Dsonar.projectKey=myapp
          -Dsonar.organization=my-org
          -Dsonar.sources=src
          -Dsonar.tests=tests
          -Dsonar.typescript.lcov.reportPaths=coverage/lcov.info
```

**Step 3: Create SONAR_TOKEN**

```
SonarCloud UI:
1. Account Settings → Security → Tokens
2. Click "Generate" new token
3. Copy token
4. Add to GitHub Secrets:
   Repository → Settings → Secrets → New repository secret
   Name: SONAR_TOKEN
   Value: [paste token]
```

---

### Method 3: GitHub Advanced Security (Enterprise Feature)

```yaml
name: Advanced Security Scanning

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  security:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write

    steps:
    - uses: actions/checkout@v3

    # CodeQL
    - uses: github/codeql-action/init@v2
      with:
        languages: javascript

    # Semgrep (SAST)
    - uses: returntocorp/semgrep-action@v1
      with:
        generateSarif: true
        
    # Dependency scanning (built-in)
    - name: Run dependency check
      run: |
        npm audit --json > npm-audit.json || true

    # Upload results
    - name: Upload SARIF
      uses: github/codeql-action/upload-sarif@v2
      with:
        sarif_file: semgrep.sarif
```

---

## 3️⃣ SAST WITH JENKINS

### Complete Jenkins Pipeline with SAST

```groovy
pipeline {
    agent any

    environment {
        SONAR_HOST_URL = "http://sonarqube:9000"
        SONAR_TOKEN = credentials('sonarqube-token')
        REGISTRY = "docker.io"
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

        stage('Install Dependencies') {
            steps {
                echo "Installing dependencies..."
                sh 'npm install'
            }
        }

        stage('Run Unit Tests') {
            steps {
                echo "Running unit tests..."
                sh 'npm test -- --coverage'
            }
        }

        // ========== SAST SCANNING ==========
        stage('SonarQube SAST Scan') {
            steps {
                echo "Running SonarQube SAST analysis..."
                script {
                    withSonarQubeEnv('SonarQube') {
                        sh '''
                            sonar-scanner \
                              -Dsonar.projectKey=myapp \
                              -Dsonar.sources=src \
                              -Dsonar.tests=tests \
                              -Dsonar.typescript.lcov.reportPaths=coverage/lcov.info \
                              -Dsonar.javascript.node.maxFileSize=10000
                        '''
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                echo "Waiting for Quality Gate..."
                script {
                    timeout(time: 5, unit: 'MINUTES') {
                        def qg = waitForQualityGate()
                        if (qg.status != 'OK') {
                            error "Quality Gate failed! Status: ${qg.status}"
                        }
                    }
                }
            }
        }

        // ========== DEPENDENCY SCANNING ==========
        stage('Dependency Check') {
            steps {
                echo "Checking for vulnerable dependencies..."
                sh '''
                    npm audit --json > npm-audit.json || true
                    npm audit --audit-level=moderate
                '''
            }
        }

        // ========== SECRET SCANNING ==========
        stage('Scan for Secrets') {
            steps {
                echo "Scanning for hardcoded secrets..."
                sh '''
                    # Using git-secrets
                    git secrets --scan
                    
                    # Or using truffleHog
                    trufflehog filesystem . --json > secrets-report.json || true
                '''
            }
        }

        // ========== BUILD ==========
        stage('Build Docker Image') {
            steps {
                echo "Building Docker image..."
                sh 'docker build -t ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }

        // ========== CONTAINER SCANNING (SAST on Docker image) ==========
        stage('Container Image Scan (Trivy)') {
            steps {
                echo "Scanning Docker image for vulnerabilities..."
                sh '''
                    trivy image --format json \
                      --output trivy-report.json \
                      ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                    
                    # Fail if CRITICAL found
                    trivy image --severity CRITICAL \
                      --exit-code 1 \
                      ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }

        // ========== DEPLOYMENT ==========
        stage('Push to Registry') {
            when {
                expression {
                    return currentBuild.result == null || \
                           currentBuild.result == 'SUCCESS'
                }
            }
            steps {
                echo "Pushing image to registry..."
                sh '''
                    echo ${REGISTRY_PASSWORD} | docker login -u ${REGISTRY_USER} --password-stdin
                    docker push ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                    docker logout
                '''
            }
        }

        stage('Deploy to Staging') {
            when {
                expression {
                    return currentBuild.result == null || \
                           currentBuild.result == 'SUCCESS'
                }
            }
            steps {
                echo "Deploying to staging..."
                sh '''
                    kubectl set image deployment/myapp-staging \
                      myapp=${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} \
                      -n staging
                    kubectl rollout status deployment/myapp-staging -n staging
                '''
            }
        }
    }

    post {
        always {
            echo "Archiving security reports..."
            archiveArtifacts artifacts: '**/*-report.json,**/*.sarif',
                             allowEmptyArchive: true
            
            // Publish reports to Jenkins
            publishHTML([
                reportDir: 'coverage',
                reportFiles: 'index.html',
                reportName: 'Code Coverage Report'
            ])
        }

        success {
            echo "✓ Pipeline succeeded - all security checks passed"
        }

        failure {
            echo "✗ Pipeline failed - security vulnerabilities found"
            // Notify team
            // mail to: 'devops@company.com', subject: 'Build Failed', body: 'Security checks failed'
        }
    }
}
```

---

## 4️⃣ SAST vs DAST vs Dependency Scanning

### Comparison

```
┌────────────────────────────────────────────────────────────┐
│              SAST vs DAST vs Dependency                    │
├────────────────────────────────────────────────────────────┤
│ ASPECT       │ SAST       │ DAST       │ Dependency       │
├──────────────┼────────────┼────────────┼──────────────────┤
│ When         │ Build-time │ Runtime    │ Build-time       │
│ What scans   │ Source code│ Running app│ Dependencies     │
│ Access       │ Code view  │ Black-box  │ Package files    │
│ Speed        │ Fast       │ Slow       │ Very fast        │
│ Coverage     │ High       │ Limited    │ Complete         │
│ Cost         │ Low        │ Medium     │ Low              │
│ False pos    │ Many       │ Few        │ Few              │
│ Finds        │ Logic bugs │ Runtime    │ Known CVEs       │
│              │ Code issues│ issues     │                  │
│ Tools        │ SonarQube  │ OWASP ZAP  │ npm audit        │
│              │ Semgrep    │ Burp       │ Snyk             │
│              │ CodeQL     │ Acunetix   │ Dependabot       │
├──────────────┼────────────┼────────────┼──────────────────┤
│ Use both? YES!                                             │
│ SAST finds code issues                                     │
│ DAST finds runtime issues                                  │
│ Dependency finds known CVEs in libraries                   │
│                                                             │
│ Best practice: All three in CI/CD pipeline                │
└────────────────────────────────────────────────────────────┘
```

---

## 5️⃣ SAST TOOLS COMPARISON

### SonarQube

```
STRENGTHS:
✓ Most comprehensive (code quality + security)
✓ Integrates with Jenkins, GitHub, GitLab
✓ Quality gates (block deployment if failed)
✓ Custom rules
✓ Community + commercial versions

WEAKNESSES:
✗ Self-hosted version complex
✗ Can be slow on large codebases
✗ License expensive for enterprise

SETUP:
├── Docker: docker run -p 9000:9000 sonarqube
├── Jenkins integration: Sonar Scanner plugin
├── GitHub: sonarcloud.io
└── Cost: Free (community), $10k+/year (enterprise)

EXAMPLE:
sonar-scanner \
  -Dsonar.projectKey=myapp \
  -Dsonar.sources=src \
  -Dsonar.host.url=http://sonarqube:9000 \
  -Dsonar.login=${SONAR_TOKEN}
```

### Semgrep

```
STRENGTHS:
✓ Very fast (seconds)
✓ Easy to write custom rules
✓ Great for finding security issues
✓ Low false positives
✓ Free open-source version

WEAKNESSES:
✗ Not as comprehensive as SonarQube
✗ Fewer customization options
✗ Smaller rule database

SETUP:
├── npm: npm install -g semgrep
├── Docker: docker run returntocorp/semgrep
├── GitHub Actions: returntocorp/semgrep-action
└── Cost: Free (open-source)

EXAMPLE:
semgrep --config=p/security-audit src/
```

### CodeQL (GitHub)

```
STRENGTHS:
✓ Free for public repos
✓ Integrated in GitHub (no setup)
✓ Powerful query language
✓ Best for finding complex logic bugs

WEAKNESSES:
✗ Only works with GitHub
✗ Slower than Semgrep
✗ Query language has learning curve

SETUP:
├── GitHub: Auto-setup in Security tab
├── Self-hosted: github/codeql-action
└── Cost: Free (public repos), paid (private)

EXAMPLE:
# Auto-runs on every push
```

### Snyk

```
STRENGTHS:
✓ Best for dependency scanning
✓ Excellent for open-source projects
✓ Fixes recommendations (automated)
✓ Great UI

WEAKNESSES:
✗ Expensive for enterprise
✗ Dependency-focused (less SAST)

SETUP:
├── CLI: npm install -g snyk
├── GitHub: Connect repo
├── Jenkins: Snyk plugin
└── Cost: Free (limited), $200+/month (pro)

EXAMPLE:
snyk test --severity-threshold=high
snyk code test
```

---

## 6️⃣ DEPENDENCY SCANNING / VULNERABILITY SCANNING

### npm audit (Built-in)

```bash
# Check for vulnerabilities
npm audit

# Output:
# found 3 vulnerabilities
# ├── 1 critical
# ├── 1 high
# └── 1 moderate

# Show details
npm audit --json

# Fix automatically
npm audit fix

# Block specific severity
npm audit --audit-level=high
# Exits with error if high/critical found

# In CI/CD:
npm audit --production --audit-level=moderate
# Only check production dependencies
```

### Snyk Code + Dependency Check

```bash
# Install Snyk
npm install -g snyk
snyk auth  # Login with GitHub

# Test dependencies
snyk test

# Test code (SAST)
snyk code test

# Generate report
snyk test --json > snyk-report.json

# Monitor (continuous scanning)
snyk monitor
# Sends report to snyk.io for ongoing monitoring
```

### OWASP Dependency-Check

```bash
# Install
docker pull owasp/dependency-check:latest

# Scan project
docker run --rm \
  -v $(pwd):/src \
  owasp/dependency-check \
  --scan /src \
  --format HTML \
  --project "MyApp"

# Output: dependency-check-report.html
```

### Dependabot (GitHub Automated)

```
GitHub UI:
1. Repository → Settings → Code security and analysis
2. Enable "Dependabot version updates"
3. Create .github/dependabot.yml

# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 5

# Auto-creates PRs for security updates!
```

---

### Jenkins Pipeline with Full Dependency Scanning

```groovy
stage('Dependency Scanning') {
    parallel {
        stage('npm audit') {
            steps {
                sh '''
                    echo "Running npm audit..."
                    npm audit --json > npm-audit.json || true
                    npm audit --production --audit-level=high
                '''
            }
        }

        stage('Snyk Test') {
            steps {
                sh '''
                    echo "Running Snyk..."
                    snyk test --json > snyk-report.json || true
                    snyk test --severity-threshold=high
                '''
            }
        }

        stage('OWASP Dependency-Check') {
            steps {
                sh '''
                    echo "Running OWASP Dependency-Check..."
                    docker run --rm \
                      -v $(pwd):/src \
                      -v $(pwd)/dependency-check:/report \
                      owasp/dependency-check \
                      --scan /src \
                      --format JSON \
                      --format HTML \
                      --project "myapp"
                '''
            }
        }
    }
}
```

---

## 7️⃣ DAST (Dynamic Application Security Testing)

### DAST vs SAST

```
SAST: Scans code (static)
DAST: Scans running application (dynamic)

When to use DAST:
├── After deployment to staging
├── Need to find runtime issues
├── Test actual interactions
└── Verify security controls work

Tools: OWASP ZAP, Burp Suite, Acunetix
```

### OWASP ZAP in Jenkins

```groovy
stage('DAST - OWASP ZAP') {
    steps {
        sh '''
            # Start ZAP in daemon mode
            docker run -d \
              --name owasp-zap \
              -p 8080:8080 \
              owasp/zap2docker-stable \
              zap-webdriver.sh

            # Wait for service
            sleep 10

            # Run baseline scan
            docker run --rm \
              --link owasp-zap \
              -v $(pwd):/zap/report \
              owasp/zap2docker-stable \
              zap-baseline.sh \
              -t http://owasp-zap:8080 \
              -r baseline-report.html

            # Stop ZAP
            docker stop owasp-zap
            docker rm owasp-zap
        '''
    }
}
```

---

## 8️⃣ SBOM (Software Bill of Materials)

### What is SBOM?

```
SBOM = Inventory of all software components
├── Libraries
├── Dependencies
├── Versions
├── Licenses
└── Known vulnerabilities

Why SBOM matters:
├── Compliance (GDPR, PCI-DSS requires it)
├── Supply chain security
├── License management
├── Vulnerability tracking
└── Incident response
```

### Generate SBOM with CycloneDX

```bash
# Install
npm install -g @cyclonedx/npm

# Generate SBOM
cyclonedx-npm --output-file bom.json

# Or generate SBOM
cyclonedx-npm --output-file bom.xml

# Output format:
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.4",
  "version": 1,
  "components": [
    {
      "type": "library",
      "name": "express",
      "version": "4.18.0",
      "purl": "pkg:npm/express@4.18.0",
      "licenses": [
        { "license": { "name": "MIT" } }
      ]
    },
    {
      "type": "library",
      "name": "lodash",
      "version": "4.17.21",
      "vulnerabilities": [
        {
          "ref": "CVE-2021-12345",
          "severity": "high"
        }
      ]
    }
  ]
}
```

### SBOM Generation in Jenkins

```groovy
stage('Generate SBOM') {
    steps {
        sh '''
            # Install CycloneDX
            npm install -g @cyclonedx/npm

            # Generate SBOM
            cyclonedx-npm --output-file bom.json
            cyclonedx-npm --output-file bom.xml

            # Generate with npm audit data
            npm audit --json > npm-audit.json
            cyclonedx-npm --output-file bom-audit.json
        '''
    }
}

post {
    always {
        archiveArtifacts artifacts: 'bom.json,bom.xml',
                         allowEmptyArchive: true

        // Publish to artifact repository
        sh '''
            curl -X PUT \
              -F file=@bom.json \
              https://artifactory.company.com/api/bom/${BUILD_NUMBER}/bom.json
        '''
    }
}
```

### SBOM Tools

```
CycloneDX (Recommended)
├── Standard format (SPDX compatible)
├── npm, Python, Java, Go support
├── Includes vulnerability data
└── Free & open-source

SPDX
├── Linux Foundation standard
├── Comprehensive
├── More complex
└── Free & open-source

Syft (Anchore)
├── Fast SBOM generation
├── Works with containers
├── Good integration
└── Free & open-source
```

---

## 9️⃣ COMPLETE SECURITY SCANNING PIPELINE

```groovy
// Jenkinsfile with all security checks

pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 1, unit: 'HOURS')
    }

    environment {
        REGISTRY = "docker.io"
        IMAGE_NAME = "myapp"
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        // ========== UNIT TESTS ==========
        stage('Tests') {
            steps {
                sh 'npm ci && npm test -- --coverage'
            }
        }

        // ========== SAST SCANNING ==========
        stage('Security - SAST') {
            parallel {
                stage('SonarQube') {
                    steps {
                        withSonarQubeEnv('SonarQube') {
                            sh 'sonar-scanner \
                              -Dsonar.projectKey=myapp \
                              -Dsonar.sources=src'
                        }
                    }
                }

                stage('Semgrep') {
                    steps {
                        sh '''
                            semgrep --config=p/security-audit \
                              --json \
                              --output=semgrep-report.json \
                              src/ || true
                        '''
                    }
                }

                stage('Secret Scan') {
                    steps {
                        sh '''
                            git secrets --scan
                            trufflehog filesystem . \
                              --json > secrets-report.json || true
                        '''
                    }
                }
            }
        }

        // ========== QUALITY GATE ==========
        stage('Quality Gate') {
            steps {
                script {
                    timeout(time: 5, unit: 'MINUTES') {
                        def qg = waitForQualityGate()
                        if (qg.status != 'OK') {
                            error "Quality Gate failed!"
                        }
                    }
                }
            }
        }

        // ========== DEPENDENCY SCANNING ==========
        stage('Security - Dependencies') {
            parallel {
                stage('npm audit') {
                    steps {
                        sh 'npm audit --json > npm-audit.json || true'
                    }
                }

                stage('Snyk') {
                    steps {
                        sh '''
                            snyk test --json > snyk-report.json || true
                            snyk code test --json > snyk-code.json || true
                        '''
                    }
                }

                stage('OWASP') {
                    steps {
                        sh '''
                            docker run --rm \
                              -v $(pwd):/src \
                              owasp/dependency-check \
                              --scan /src \
                              --format JSON \
                              --format HTML
                        '''
                    }
                }
            }
        }

        // ========== BUILD ==========
        stage('Build') {
            steps {
                sh '''
                    docker build \
                      -t ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} .
                    docker tag ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} \
                              ${REGISTRY}/${IMAGE_NAME}:latest
                '''
            }
        }

        // ========== SBOM GENERATION ==========
        stage('Generate SBOM') {
            steps {
                sh '''
                    npm install -g @cyclonedx/npm
                    cyclonedx-npm --output-file bom.json
                '''
            }
        }

        // ========== CONTAINER SCANNING ==========
        stage('Security - Container') {
            steps {
                sh '''
                    trivy image --format json \
                      --output trivy-report.json \
                      ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}

                    trivy image --severity CRITICAL \
                      --exit-code 1 \
                      ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }

        // ========== DEPLOYMENT ==========
        stage('Deploy Staging') {
            when {
                expression {
                    return currentBuild.result == null || \
                           currentBuild.result == 'SUCCESS'
                }
            }
            steps {
                sh '''
                    kubectl set image deployment/myapp-staging \
                      myapp=${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} \
                      -n staging
                '''
            }
        }

        // ========== DAST SCANNING ==========
        stage('Security - DAST') {
            steps {
                sh '''
                    # OWASP ZAP baseline scan
                    docker run --rm \
                      -v $(pwd):/zap/report \
                      owasp/zap2docker-stable \
                      zap-baseline.sh \
                      -t http://myapp-staging.example.com \
                      -r dast-report.html
                '''
            }
        }

        // ========== DEPLOY PRODUCTION ==========
        stage('Deploy Production') {
            when {
                branch 'main'
            }
            input {
                message "Deploy to production?"
                ok "Deploy"
            }
            steps {
                sh '''
                    kubectl set image deployment/myapp \
                      myapp=${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} \
                      -n production
                '''
            }
        }
    }

    post {
        always {
            echo "Archiving security reports..."
            archiveArtifacts artifacts: '''
                **/npm-audit.json,
                **/snyk*.json,
                **/semgrep*.json,
                **/trivy*.json,
                **/bom.json,
                **/dependency-check-report.html,
                **/dast-report.html
            ''', allowEmptyArchive: true

            publishHTML([
                reportDir: '.',
                reportFiles: 'dependency-check-report.html',
                reportName: 'OWASP Report'
            ])
        }

        success {
            echo "✓ All security checks passed!"
        }

        failure {
            echo "✗ Security checks failed!"
        }
    }
}
```

---

## 🔟 SECURITY METRICS & DASHBOARD

### Jenkins Dashboard

```
Security Dashboard:
├── Code Quality (SonarQube)
│   ├── Coverage: 85%
│   ├── Bugs: 3
│   ├── Code Smells: 15
│   └── Security Issues: 0
│
├── Dependencies (npm audit, Snyk)
│   ├── Critical: 0
│   ├── High: 1 (lodash 4.17.20)
│   ├── Medium: 3
│   └── Low: 5
│
├── Secrets Found: 0
│
├── Container Scan (Trivy)
│   ├── Critical: 0
│   ├── High: 2
│   └── Medium: 5
│
└── DAST Findings: 2 (both low severity)
```

### Metrics to Track

```
Weekly Security Report:
├── SAST Issues Found: 5 (down from 12 last week)
├── SAST Issues Fixed: 4 (80% remediation)
├── Avg Fix Time: 2 days
├── Critical Vulnerabilities: 0
├── High Vulnerabilities: 2 (fixing)
├── Code Coverage: 85% (↑ from 80%)
├── Dependency Audit Score: A+
└── DAST Incidents: 0
```

---

## 1️⃣1️⃣ BEST PRACTICES CHECKLIST

```
✅ SAST:
  □ Run on every commit (not just main)
  □ Fail build if critical found
  □ Set baseline (don't introduce new issues)
  □ Review all new findings
  □ Suppress false positives with justification

✅ DEPENDENCY:
  □ Use package-lock.json (lock versions)
  □ Scan production dependencies only
  □ Auto-update via Dependabot
  □ Manual review before merging
  □ Monthly full scan + remediation

✅ SECRETS:
  □ Pre-commit hooks (git secrets)
  □ Scan repository history
  □ Rotate any exposed secrets
  □ Alert on hardcoded values
  □ Use secret management (Vault, Secrets Manager)

✅ SBOM:
  □ Generate for every release
  □ Track in artifact repository
  □ Include in security assessments
  □ Review licenses
  □ Update on dependency changes

✅ DAST:
  □ Run after staging deployment
  □ Cover main user flows
  □ Document findings
  □ Re-test after fixes
  □ Monthly automated scans

✅ AUTOMATION:
  □ No manual security reviews
  □ Automatic PR checks
  □ Automatic blocking of failing builds
  □ Automatic notifications
  □ Automatic remediation where possible
```

---

## 📊 QUICK REFERENCE

```
┌─────────────────────────────────────────────┐
│ Security Scanning Tool Selection            │
├─────────────────────────────────────────────┤
│ Use Case         │ Tool Recommendation      │
├──────────────────┼────────────────────────┤
│ GitHub SAST      │ CodeQL (free, built-in)│
│ Jenkins SAST     │ SonarQube + Semgrep    │
│ Dependencies     │ npm audit + Snyk       │
│ Secrets          │ git-secrets + TruffleH │
│ Container        │ Trivy (free, fast)     │
│ DAST             │ OWASP ZAP (free)       │
│ SBOM             │ CycloneDX              │
│ Complete scan    │ All of above (CI/CD)   │
└─────────────────────────────────────────────┘
```

---

## 🎯 INTERVIEW ANSWERS

**Q: How do you implement SAST in GitHub?**

> Use GitHub CodeQL (built-in, free) or SonarCloud. CodeQL runs automatically on every push. For more control, I set up SonarQube with workflow that runs sonar-scanner on every commit. Blocks PR merge if Quality Gate fails.

**Q: What security scanning do you use?**

> Four layers: SAST (SonarQube finds code issues), dependency scanning (npm audit + Snyk finds vulnerable libraries), secret scanning (truffleHog prevents exposed credentials), container scanning (Trivy finds OS vulnerabilities). All fail build if critical found.

**Q: SAST vs DAST - when to use?**

> SAST during build (catch code issues early, fast). DAST on staging after deployment (catch runtime issues, how app behaves). Both needed. SAST finds 80% of issues, DAST finds remaining 20%.

**Q: What's SBOM and why do you need it?**

> Software Bill of Materials - inventory of all libraries, versions, licenses. Required for compliance (GDPR, PCI-DSS). Use CycloneDX to generate automatically in CI/CD. Helps with vulnerability tracking and incident response.

**Q: How do you prevent secrets in Git?**

> Pre-commit hooks with git-secrets (block if credentials detected). Repository scan with TruffleHog. CI/CD scan (fail if secrets found). Rotate any exposed secrets immediately. Never commit .env files.
