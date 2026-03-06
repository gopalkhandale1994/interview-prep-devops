# SAST Implementation in GitHub, SAST/DAST/Dependency Scanning & BOM

---

## 1️⃣ SAST IN GITHUB REPOSITORIES

### What is SAST?

```
SAST = Static Application Security Testing
├── Analyzes code WITHOUT running it
├── Finds: SQL injection, XSS, hardcoded secrets, weak crypto
├── When: During development (commit, PR, pipeline)
├── Speed: Fast (seconds to minutes)
├── False positives: Common (must review findings)
└── Goal: Find bugs before they reach production
```

---

## 2️⃣ IMPLEMENT SAST IN GITHUB

### Method 1: GitHub Code Scanning (Built-in)

**Step 1: Enable Code Scanning**

```
GitHub Repository Settings:
  → Security & analysis
  → Code scanning
  → "Set up" CodeQL

OR via CLI:
```

**Step 2: Configure GitHub Actions Workflow**

```yaml
# .github/workflows/codeql-analysis.yml

name: CodeQL Code Scanning

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 2 * * 0'  # Weekly on Sunday

jobs:
  analyze:
    name: Analyze Code
    runs-on: ubuntu-latest
    
    strategy:
      fail-fast: false
      matrix:
        language: [ 'javascript', 'python' ]
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
    
    - name: Initialize CodeQL
      uses: github/codeql-action/init@v2
      with:
        languages: ${{ matrix.language }}
        # Optional: Custom queries
        # queries: security-and-quality
    
    - name: Autobuild
      uses: github/codeql-action/autobuild@v2
      # Or manual build for complex projects
      # - run: |
      #     npm install
      #     npm run build
    
    - name: Perform CodeQL Analysis
      uses: github/codeql-action/analyze@v2
      with:
        category: "/language:${{ matrix.language }}"
```

**Step 3: View Results**

```
GitHub UI:
  Repository → Security tab → Code scanning alerts
  
Shows:
  - Vulnerability type (SQL injection, XSS, etc.)
  - Severity (critical, high, medium, low)
  - File and line number
  - Recommended fix
```

---

### Method 2: SonarQube Integration (More Advanced)

```yaml
# .github/workflows/sonarqube.yml

name: SonarQube Code Quality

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
        fetch-depth: 0  # Full history for analysis
    
    - name: Set up Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run tests with coverage
      run: npm test -- --coverage
    
    - name: SonarQube Scan
      uses: SonarSource/sonarcloud-github-action@master
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
      with:
        args: >
          -Dsonar.projectKey=myapp
          -Dsonar.organization=myorg
          -Dsonar.sources=src
          -Dsonar.tests=tests
          -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info
```

---

### Method 3: Semgrep (Open Source SAST)

```yaml
# .github/workflows/semgrep.yml

name: Semgrep SAST Scan

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  semgrep:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Run Semgrep
      uses: returntocorp/semgrep-action@v1
      with:
        config: >-
          p/security-audit
          p/owasp-top-ten
          p/cwe-top-25
        generateSarif: true
        generateJson: true
    
    - name: Upload SARIF to GitHub
      uses: github/codeql-action/upload-sarif@v2
      if: always()
      with:
        sarif_file: semgrep.sarif
        category: semgrep
```

---

### Method 4: Trivy Container Scanning

```yaml
# .github/workflows/trivy-scan.yml

name: Trivy Container Scan

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  trivy:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Build Docker image
      run: docker build -t myapp:${{ github.sha }} .
    
    - name: Scan with Trivy
      uses: aquasecurity/trivy-action@master
      with:
        image-ref: myapp:${{ github.sha }}
        format: 'sarif'
        output: 'trivy-results.sarif'
        severity: 'CRITICAL,HIGH'
    
    - name: Upload Trivy results
      uses: github/codeql-action/upload-sarif@v2
      with:
        sarif_file: 'trivy-results.sarif'
        category: 'trivy'
    
    - name: Fail if critical vulnerabilities found
      run: |
        if grep -q "CRITICAL" trivy-results.sarif; then
          echo "❌ Critical vulnerabilities found!"
          exit 1
        fi
```

---

### Method 5: SAST Check on Every Commit (Pre-commit Hooks)

```bash
# .pre-commit-config.yaml

repos:
  # SonarJS (JavaScript/TypeScript)
  - repo: local
    hooks:
      - id: sonarjs-scan
        name: SonarJS SAST
        entry: sonar-scanner
        language: system
        types: [javascript, typescript]
        pass_filenames: false

  # Semgrep
  - repo: https://github.com/returntocorp/semgrep
    rev: v1.45.0
    hooks:
      - id: semgrep
        name: Semgrep SAST
        language: python
        types: [python]

  # Detect secrets
  - repo: https://github.com/Yelp/detect-secrets
    rev: v1.4.0
    hooks:
      - id: detect-secrets
        name: Detect secrets
        entry: detect-secrets scan
        language: python

  # Git secrets
  - repo: https://github.com/gremlin/gitleaks
    rev: v8.18.0
    hooks:
      - id: gitleaks
        name: Gitleaks (detect secrets in Git)
        entry: gitleaks detect --verbose
        language: go
```

**Install pre-commit:**
```bash
pip install pre-commit
pre-commit install

# Test manually
pre-commit run --all-files

# Now runs automatically on git commit
git commit -m "My change"
# → Pre-commit hooks run automatically
```

---

## 3️⃣ SAST BEST PRACTICES IN GITHUB

### Quality Gates (Fail PR if issues found)

```yaml
# .github/workflows/quality-gate.yml

name: Quality Gate

on:
  pull_request:
    branches: [ main ]

jobs:
  quality-gate:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: SonarQube Quality Gate Check
      run: |
        QUALITY_GATE=$(curl -s \
          -H "Authorization: Bearer ${{ secrets.SONAR_TOKEN }}" \
          https://sonarcloud.io/api/qualitygates/project_status?projectKey=myapp \
          | jq -r '.projectStatus.status')
        
        if [ "$QUALITY_GATE" != "OK" ]; then
          echo "❌ Quality Gate failed!"
          echo "Status: $QUALITY_GATE"
          exit 1
        fi
        echo "✅ Quality Gate passed!"
    
    - name: Check for security issues
      run: |
        # Fail if critical issues found
        if grep -q "CRITICAL" sast-results.json; then
          echo "❌ Critical security issues found!"
          exit 1
        fi
```

---

### Approval for Security Issues

```yaml
# Require approval before merging PR with security findings

# .github/workflows/require-approval.yml

name: Require Security Review

on:
  pull_request:
    branches: [ main ]

jobs:
  check-security-approval:
    runs-on: ubuntu-latest
    
    steps:
    - name: Check for security findings
      run: |
        # Check if SAST found issues
        FINDINGS=$(gh pr view $PR_NUMBER \
          --json reviews \
          --jq '.reviews[] | select(.state=="COMMENTED") | .body' \
          --repo $REPO)
        
        if echo "$FINDINGS" | grep -q "security"; then
          echo "⚠️ Security issues found - need approval"
          # Require approval comment from security team
        fi
```

---

## 4️⃣ SAST CONFIGURATION FOR DIFFERENT LANGUAGES

### JavaScript/TypeScript SAST

```yaml
# .github/workflows/js-sast.yml

name: JavaScript SAST

on: [push, pull_request]

jobs:
  sast:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    # Option 1: ESLint with security plugin
    - name: ESLint with security rules
      run: |
        npm install
        npm install --save-dev eslint-plugin-security
        npx eslint . --ext .js,.ts
    
    # Option 2: npm audit
    - name: npm audit
      run: npm audit --audit-level=high
    
    # Option 3: Snyk
    - name: Snyk scan
      uses: snyk/actions/node@master
      env:
        SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
```

---

### Python SAST

```yaml
# .github/workflows/python-sast.yml

name: Python SAST

on: [push, pull_request]

jobs:
  sast:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.11'
    
    # Option 1: Bandit (Python security linter)
    - name: Bandit security scan
      run: |
        pip install bandit
        bandit -r src/ -f json -o bandit-report.json
    
    # Option 2: Semgrep
    - name: Semgrep Python scan
      run: |
        pip install semgrep
        semgrep --config=p/python --json -o semgrep-report.json
    
    # Option 3: Safety (dependency check)
    - name: Safety check
      run: |
        pip install safety
        safety check --json --output safety-report.json
```

---

## 5️⃣ DAST (Dynamic Application Security Testing)

### What is DAST?

```
DAST = Dynamic Application Security Testing
├── Tests RUNNING application
├── Finds: Authentication bypass, business logic flaws, APIs
├── When: After deployment (staging/prod)
├── Speed: Slow (minutes to hours)
├── False positives: Less (but slower)
└── Requires: Running application to test
```

---

### DAST Implementation: OWASP ZAP

```yaml
# .github/workflows/dast-owasp-zap.yml

name: DAST - OWASP ZAP

on:
  schedule:
    - cron: '0 2 * * 0'  # Weekly
  workflow_dispatch:

jobs:
  dast:
    runs-on: ubuntu-latest
    
    services:
      # Start application to test
      app:
        image: myapp:latest
        ports:
          - 3000:3000
        env:
          NODE_ENV: test
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Wait for app to start
      run: |
        for i in {1..30}; do
          if curl -f http://localhost:3000/health; then
            echo "✅ App is ready"
            exit 0
          fi
          echo "Waiting for app..."
          sleep 2
        done
        echo "❌ App failed to start"
        exit 1
    
    - name: Run OWASP ZAP scan
      uses: zaproxy/action-baseline@v0.4.0
      with:
        target: 'http://localhost:3000'
        rules_file_name: '.zap/rules.tsv'
        cmd_options: '-a'
    
    - name: Upload ZAP report
      if: always()
      uses: actions/upload-artifact@v3
      with:
        name: zap-report
        path: report_html.html
    
    - name: Fail if high severity found
      run: |
        if grep -q "High" report_md.md; then
          echo "❌ High severity vulnerabilities found!"
          exit 1
        fi
```

---

### DAST: Nuclei Scanner

```yaml
# .github/workflows/dast-nuclei.yml

name: DAST - Nuclei

on: [workflow_dispatch, schedule]

jobs:
  nuclei:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Run Nuclei DAST scan
      uses: projectdiscovery/nuclei-action@main
      with:
        target: 'http://myapp.com'
        templates: 'cves/'
        output: 'nuclei-report.json'
        args: '-severity critical,high'
    
    - name: Upload results
      uses: actions/upload-artifact@v3
      with:
        name: nuclei-report
        path: nuclei-report.json
```

---

## 6️⃣ DEPENDENCY SCANNING & VULNERABILITY DETECTION

### What is Dependency Scanning?

```
Dependency Scanning = Check for known vulnerabilities in libraries
├── Checks: npm, pip, maven, composer, etc.
├── Finds: Known CVEs in dependencies
├── When: During build/deploy
├── Examples: npm audit, pip safety, Snyk, Dependabot
└── Goal: Prevent using outdated/vulnerable packages
```

---

### Method 1: GitHub Dependabot (Built-in)

```
GitHub Repository Settings:
  → Security & analysis
  → Dependabot alerts: Enable
  → Dependabot security updates: Enable
  → Dependabot version updates: Enable
  
Automatically:
  - Scans dependencies daily
  - Creates PR with security fixes
  - Creates PR with version updates
```

**Configure Dependabot:**

```yaml
# .github/dependabot.yml

version: 2
updates:
  # npm dependencies
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "daily"
    open-pull-requests-limit: 5
    allow:
      - dependency-type: "direct"
    reviewers:
      - "devops-team"
    assignees:
      - "devops-engineer"
    labels:
      - "dependencies"
      - "npm"
  
  # GitHub Actions
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"

  # Docker images
  - package-ecosystem: "docker"
    directory: "/docker"
    schedule:
      interval: "weekly"

  # Python
  - package-ecosystem: "pip"
    directory: "/python-app"
    schedule:
      interval: "daily"
```

---

### Method 2: npm audit (JavaScript)

```yaml
# .github/workflows/npm-audit.yml

name: npm Audit

on: [push, pull_request]

jobs:
  npm-audit:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run npm audit
      run: |
        npm audit --audit-level=high
        # Creates npm-audit.json report
        npm audit --json > npm-audit.json
    
    - name: Upload audit results
      uses: actions/upload-artifact@v3
      if: always()
      with:
        name: npm-audit-report
        path: npm-audit.json
    
    - name: Comment PR with results
      if: github.event_name == 'pull_request'
      uses: actions/github-script@v6
      with:
        script: |
          const fs = require('fs');
          const audit = JSON.parse(fs.readFileSync('npm-audit.json', 'utf8'));
          
          const vulnerabilities = audit.metadata.vulnerabilities;
          const critical = vulnerabilities.critical || 0;
          const high = vulnerabilities.high || 0;
          
          const message = `
          ## 📦 npm Audit Results
          - Critical: ${critical}
          - High: ${high}
          ${critical > 0 ? '❌ FAILED' : '✅ PASSED'}
          `;
          
          github.rest.issues.createComment({
            issue_number: context.issue.number,
            owner: context.repo.owner,
            repo: context.repo.repo,
            body: message
          });
```

---

### Method 3: Snyk (Advanced Dependency Scanning)

```yaml
# .github/workflows/snyk-scan.yml

name: Snyk Dependency Scan

on: [push, pull_request]

jobs:
  snyk:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - name: Install Snyk
      run: npm install -g snyk
    
    - name: Authenticate with Snyk
      run: snyk auth ${{ secrets.SNYK_TOKEN }}
    
    - name: Test for vulnerabilities
      run: |
        snyk test \
          --severity-threshold=high \
          --json-file-output=snyk-results.json
    
    - name: Generate SARIF report
      run: |
        snyk test \
          --sarif-file-output=snyk-results.sarif
    
    - name: Upload to GitHub Security
      uses: github/codeql-action/upload-sarif@v2
      with:
        sarif_file: snyk-results.sarif
    
    - name: Fail if vulnerabilities found
      if: failure()
      run: echo "❌ Vulnerabilities found! Review results above."
```

---

### Method 4: pip safety (Python)

```yaml
# .github/workflows/python-safety.yml

name: Python Safety Check

on: [push, pull_request]

jobs:
  safety:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.11'
    
    - name: Install dependencies
      run: pip install -r requirements.txt
    
    - name: Run Safety check
      run: |
        pip install safety
        safety check --json > safety-report.json
        safety check
    
    - name: Upload report
      uses: actions/upload-artifact@v3
      if: always()
      with:
        name: safety-report
        path: safety-report.json
```

---

## 7️⃣ SOFTWARE BILL OF MATERIALS (BOM)

### What is BOM?

```
BOM = Software Bill of Materials
├── List of all dependencies & components
├── Includes: Name, version, license, CVE
├── Format: SBOM (SPDX, CycloneDX)
├── Use: Compliance, vulnerability tracking, audits
└── Required for: Government contracts, security audits
```

---

### Generate BOM: CycloneDX

```bash
# Installation
npm install -g @cyclonedx/cyclonedx-npm

# Generate BOM
cyclonedx-npm -o bom.json -o bom.xml

# Output: bom.json and bom.xml with all dependencies
```

---

### CycloneDX BOM Example

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.4",
  "serialNumber": "urn:uuid:1234-5678",
  "version": 1,
  "metadata": {
    "timestamp": "2024-03-06T14:35:00Z",
    "component": {
      "type": "application",
      "name": "MyApp",
      "version": "1.0.0"
    }
  },
  "components": [
    {
      "type": "library",
      "name": "express",
      "version": "4.18.2",
      "purl": "pkg:npm/express@4.18.2",
      "licenses": [
        {
          "license": {
            "name": "MIT"
          }
        }
      ]
    },
    {
      "type": "library",
      "name": "postgres",
      "version": "13.0",
      "purl": "pkg:npm/pg@13.0",
      "licenses": [
        {
          "license": {
            "name": "MIT"
          }
        }
      ]
    }
  ]
}
```

---

### Generate BOM in CI/CD

```yaml
# .github/workflows/generate-bom.yml

name: Generate Software Bill of Materials

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  bom:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    # JavaScript/npm BOM
    - name: Generate npm BOM
      run: |
        npm install
        npm install -g @cyclonedx/cyclonedx-npm
        cyclonedx-npm -o sbom.json
    
    # Python BOM
    - name: Generate Python BOM
      run: |
        pip install -r requirements.txt
        pip install cyclonedx-bom
        cyclonedx-bom -o sbom-python.json -F json
    
    # Docker image BOM
    - name: Generate Docker BOM
      run: |
        syft myapp:latest -o json > sbom-docker.json
    
    - name: Upload BOMs
      uses: actions/upload-artifact@v3
      with:
        name: sbom
        path: sbom*.json
    
    - name: Commit BOM to repo
      run: |
        git config user.name "bot"
        git config user.email "bot@example.com"
        git add sbom.json
        git commit -m "chore: update SBOM"
        git push
```

---

### Scan BOM for Vulnerabilities

```yaml
# .github/workflows/scan-bom.yml

name: Scan BOM for Vulnerabilities

on:
  push:
    paths: [ 'sbom.json' ]

jobs:
  scan-bom:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    # Use Grype to scan BOM
    - name: Scan SBOM with Grype
      run: |
        curl -sSfL https://raw.githubusercontent.com/anchore/grype/main/install.sh | sh -s -- -b /usr/local/bin
        grype sbom:sbom.json -o json > vulnerabilities.json
    
    - name: Check vulnerabilities
      run: |
        CRITICAL=$(jq '[.matches[] | select(.vulnerability.severity=="Critical")] | length' vulnerabilities.json)
        if [ "$CRITICAL" -gt 0 ]; then
          echo "❌ Found $CRITICAL critical vulnerabilities"
          exit 1
        fi
        echo "✅ No critical vulnerabilities found"
    
    - name: Upload vulnerability report
      uses: actions/upload-artifact@v3
      if: always()
      with:
        name: vulnerability-report
        path: vulnerabilities.json
```

---

## 8️⃣ COMPLETE SECURITY SCANNING WORKFLOW

```yaml
# .github/workflows/complete-security.yml
# Full SAST + DAST + Dependency + BOM scanning

name: Complete Security Scan

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 2 * * 0'

jobs:
  sast:
    name: SAST (Static Code Analysis)
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: github/codeql-action/init@v2
        with:
          languages: [ 'javascript' ]
      - uses: github/codeql-action/autobuild@v2
      - uses: github/codeql-action/analyze@v2

  dependencies:
    name: Dependency Scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm audit --json > npm-audit.json
      - run: npm audit --audit-level=high
      - uses: actions/upload-artifact@v3
        with:
          name: npm-audit
          path: npm-audit.json

  container-scan:
    name: Container Vulnerability Scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: docker build -t myapp:${{ github.sha }} .
      - uses: aquasecurity/trivy-action@master
        with:
          image-ref: myapp:${{ github.sha }}
          format: 'sarif'
          output: 'trivy-results.sarif'
      - uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'

  bom:
    name: Generate Software BOM
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npx @cyclonedx/cyclonedx-npm -o sbom.json
      - uses: actions/upload-artifact@v3
        with:
          name: sbom
          path: sbom.json

  dast:
    name: DAST (Dynamic Testing)
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    services:
      app:
        image: myapp:${{ github.sha }}
        ports:
          - 3000:3000
    steps:
      - uses: actions/checkout@v3
      - name: Wait for app
        run: sleep 5
      - uses: zaproxy/action-baseline@v0.4.0
        with:
          target: 'http://localhost:3000'

  security-report:
    name: Security Summary
    runs-on: ubuntu-latest
    needs: [ sast, dependencies, container-scan, bom ]
    if: always()
    steps:
      - name: Generate report
        run: |
          echo "## 🔒 Security Scan Results"
          echo "✅ SAST: Completed"
          echo "✅ Dependency Scan: Completed"
          echo "✅ Container Scan: Completed"
          echo "✅ BOM: Generated"
          echo "✅ DAST: Scheduled (main branch only)"
```

---

## 9️⃣ BEST PRACTICES FOR SAST IN GITHUB

```yaml
# ✅ DO:

# 1. Scan on every PR
on:
  push:
    branches: [ main ]
  pull_request:  # Scan PRs!
    branches: [ main ]

# 2. Fail build on critical issues
- name: Fail on critical
  run: |
    if grep -q "CRITICAL" results.json; then
      exit 1
    fi

# 3. Generate reports (SARIF format)
output: 'results.sarif'

# 4. Upload to GitHub (visible in UI)
uses: github/codeql-action/upload-sarif@v2

# 5. Set up pre-commit hooks (local scanning)
# .pre-commit-config.yaml with semgrep, gitleaks

# 6. Review findings regularly
# Don't ignore findings

# 7. Use multiple tools (defense in depth)
# SAST + DAST + Dependency + Container scanning

# ❌ DON'T:

# Don't ignore CRITICAL findings
# Don't use only one tool (false sense of security)
# Don't skip DAST (static analysis misses runtime issues)
# Don't store secrets in config
# Don't run security scans only weekly (too slow feedback)
```

---

## 🔟 INTERVIEW ANSWERS ON SECURITY SCANNING

**Q: How do you implement SAST in GitHub?**

> I configure GitHub Code Scanning (CodeQL) with GitHub Actions workflow. YAML file defines:
> 1. Trigger on push/PR
> 2. Initialize CodeQL for language (JavaScript, Python, etc.)
> 3. Build code
> 4. Analyze and upload SARIF results
> Results show in GitHub UI - line number, severity, fix recommendation. I also use Semgrep for custom rules, Trivy for container scanning, npm audit for dependencies.

**Q: What's the difference between SAST and DAST?**

> SAST (Static) analyzes code without running (CodeQL, Semgrep) - fast but misses runtime issues. DAST (Dynamic) tests running app (OWASP ZAP, Nuclei) - slower but finds logic flaws, API issues. I use both:
> - SAST on every PR (instant feedback)
> - DAST on main branch (overnight scans)

**Q: How do you handle dependency vulnerabilities?**

> Enable GitHub Dependabot (automatic daily scans). It creates PRs with:
> 1. Security fixes (auto-merge if tests pass)
> 2. Version updates (if compatible)
> Also run `npm audit` in CI pipeline. Fail build if high-severity found. Generate SBOM (CycloneDX) showing all dependencies - required for compliance audits.

**Q: What's a Software Bill of Materials (BOM)?**

> BOM lists all dependencies, versions, licenses, known CVEs. Format: CycloneDX JSON/XML. I generate with `cyclonedx-npm`, commit to repo, scan with Grype for vulnerabilities. Required for government contracts, security audits, license compliance. Updated on every release.

