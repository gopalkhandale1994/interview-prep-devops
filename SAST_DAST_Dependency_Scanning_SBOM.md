# Security Scanning: SAST in GitHub, DAST, Dependency Scanning & BOM

---

## 1️⃣ SAST (Static Application Security Testing)

### Q: What is SAST?

**A:**
```
SAST = Find security vulnerabilities in source code (before execution)
├── Scans code without running it
├── Finds: SQL injection, XSS, hardcoded secrets, weak crypto
├── Speed: Fast (seconds to minutes)
├── False positives: High (needs review)
├── When: During development, in CI/CD
└── Cost: Free to $100k+/year

Tools:
├── Free: SonarQube Community, Semgrep, Checkmarx CxAST
├── GitHub native: CodeQL, Secret scanning
├── Commercial: SonarQube Pro, Checkmarx, Veracode, Fortify
└── Language-specific: Bandit (Python), Gosec (Go), Brakeman (Ruby)
```

---

## 2️⃣ IMPLEMENTING SAST IN GITHUB

### Method 1: GitHub CodeQL (Built-in, Free)

**What is CodeQL?**
```
CodeQL = GitHub's native code analysis engine
├── Finds logic bugs and security issues
├── Free for public repos, paid for private
├── Integrates with GitHub Actions
└── No setup needed (optional advanced setup)
```

**Enable CodeQL:**

```
GitHub Repository → Settings → Code security & analysis
→ Enable "Code scanning - CodeQL"
→ Choose "Set up CodeQL" or "Using GitHub's default setup"
```

**Or manually in workflow:**

```yaml
# .github/workflows/codeql.yml
name: CodeQL

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 0 * * 0'  # Weekly scan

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
        language: ['javascript', 'python']

    steps:
    - name: Checkout repository
      uses: actions/checkout@v3

    - name: Initialize CodeQL
      uses: github/codeql-action/init@v2
      with:
        languages: ${{ matrix.language }}
        # Optional: specify additional queries
        queries: security-and-quality

    - name: Autobuild
      uses: github/codeql-action/autobuild@v2

    - name: Perform CodeQL Analysis
      uses: github/codeql-action/analyze@v2
```

**CodeQL Results:**
```
GitHub → Security → Code scanning alerts
Shows:
├── File location
├── Line number
├── Vulnerability type (SQL injection, XSS, etc.)
├── Severity (Critical, High, Medium, Low)
└── Remediation steps
```

---

### Method 2: SonarQube (More Comprehensive)

**Why SonarQube over CodeQL?**
```
CodeQL:
✓ Free for public repos
✓ Built-in
✗ Limited languages
✗ Focus on security bugs

SonarQube:
✓ More languages (25+)
✓ Code quality + security
✓ Coverage metrics
✓ Technical debt tracking
✗ Requires separate setup
```

**Setup SonarQube:**

```yaml
# .github/workflows/sonarqube.yml
name: SonarQube Scan

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  sonarqube:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
      with:
        fetch-depth: 0  # Full history for better analysis

    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'

    - name: Install dependencies
      run: npm ci

    - name: Run tests with coverage
      run: npm run test -- --coverage

    - name: SonarQube Scan
      uses: SonarSource/sonarcloud-github-action@master
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        SONARQUBE_TOKEN: ${{ secrets.SONARQUBE_TOKEN }}
      with:
        args: >
          -Dsonar.projectKey=my-org_my-project
          -Dsonar.organization=my-org
          -Dsonar.sources=src
          -Dsonar.tests=tests
          -Dsonar.typescript.lcov.reportPaths=coverage/lcov.info
```

**Configure SonarQube:**
```
SonarQube Dashboard → Project → Quality Gates
Set minimum standards:
├── Coverage >= 80%
├── Bugs == 0
├── Code Smells <= 10
├── Security Hotspots: Review all
├── Duplicates <= 3%
└── Block deployment if failed
```

---

### Method 3: Semgrep (Best for Custom Rules)

**What is Semgrep?**
```
Semgrep = Pattern-based code scanning
├── Find custom security patterns
├── Fast (runs in seconds)
├── Easy rules syntax (YAML)
├── Free & open source
└── Great for: Custom vulnerabilities, internal standards
```

**Setup Semgrep:**

```yaml
# .github/workflows/semgrep.yml
name: Semgrep

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  semgrep:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3

    - name: Run Semgrep
      uses: returntocorp/semgrep-action@v1
      with:
        # Use pre-built rulesets
        config: >-
          p/security-audit
          p/owasp-top-ten
          p/cwe-top-25
          p/nodejs
```

**Custom Semgrep Rule Example:**

```yaml
# .semgrep.yml
rules:
  # Find hardcoded API keys
  - id: hardcoded-api-key
    pattern-either:
      - pattern: |
          const API_KEY = "..."
      - pattern: |
          apiKey: "..."
    message: "Hardcoded API key found!"
    languages: [javascript, typescript]
    severity: CRITICAL

  # Find console.log in production code
  - id: console-log-production
    pattern: console.log(...)
    message: "console.log() should be removed in production"
    languages: [javascript, typescript]
    severity: MEDIUM
    paths:
      include:
        - src/**
      exclude:
        - src/**/*.test.js
        - src/**/*.spec.js
```

---

## 3️⃣ DAST (Dynamic Application Security Testing)

### Q: What is DAST? How does it differ from SAST?

**A:**
```
SAST (Static)              | DAST (Dynamic)
─────────────────────────────────────────────────
Scans code                 | Scans running app
No execution               | Executes code
Fast (seconds)             | Slow (minutes+)
Logic bugs                 | Runtime vulnerabilities
Low false positives        | High false positives
During development         | After deployment/staging
Example: SQL injection     | Example: Broken auth
         pattern           |          actual behavior
```

---

### DAST Example: OWASP ZAP in GitHub Actions

```yaml
# .github/workflows/dast-zap.yml
name: DAST - OWASP ZAP

on:
  push:
    branches: [main]
  schedule:
    - cron: '0 0 * * 0'  # Weekly

jobs:
  dast:
    runs-on: ubuntu-latest
    services:
      # Start app container for testing
      app:
        image: myapp:latest
        ports:
          - 3000:3000
        env:
          NODE_ENV: test

    steps:
    - uses: actions/checkout@v3

    - name: Wait for app to start
      run: sleep 10

    - name: Run ZAP scan
      uses: zaproxy/action-baseline@v0.7.0
      with:
        target: 'http://localhost:3000'
        rules_file_name: '.zap/rules.tsv'
        cmd_options: '-a'

    - name: Upload ZAP results
      if: always()
      uses: actions/upload-artifact@v3
      with:
        name: zap-report
        path: report_html.html
```

---

### DAST Tools

```
1. OWASP ZAP (Free)
   ├── Easiest to setup
   ├── Good for beginners
   └── Finds: Injection, auth issues, XSS

2. Burp Suite Community (Free)
   ├── More features than ZAP
   ├── Professional version expensive
   └── Industry standard

3. Acunetix (Commercial)
   ├── Most comprehensive
   ├── Enterprise features
   └── High accuracy

When to use DAST:
├── After SAST passes
├── Staging environment (don't test prod)
├── Weekly or before release
└── Find runtime vulnerabilities
```

---

## 4️⃣ DEPENDENCY SCANNING

### Q: What is dependency scanning? Why critical?

**A:**
```
Dependency Scanning = Find vulnerable packages you depend on
├── Checks all npm, pip, gem, etc. packages
├── Compares against vulnerability databases
├── Examples: Log4j RCE, Spring4Shell, jQuery XSS
└── Critical because: You're liable for transitive vulnerabilities

Example:
Your app depends on: lodash 4.0.0 (vulnerable)
├── User: npm list lodash
├── Shows: Lodash has CVE-2018-16487
├── Action: npm update lodash
```

---

### Method 1: GitHub Dependabot (Built-in, Free)

**Enable Dependabot:**

```
GitHub → Settings → Code security & analysis
→ Enable "Dependabot alerts"
→ Enable "Dependabot security updates" (auto-PR fix)
→ Enable "Dependency graph"
```

**What Dependabot does:**
```
1. Scans dependencies daily
2. Finds CVEs in GitHub's vulnerability database
3. Creates pull request with fix
4. Runs tests automatically
5. Auto-merge if tests pass (optional)
```

**Configure Dependabot:**

```yaml
# .github/dependabot.yml
version: 2
updates:
  # NPM dependencies
  - package-ecosystem: npm
    directory: "/"
    schedule:
      interval: daily
      time: "03:00"
    open-pull-requests-limit: 5
    pull-request-branch-name:
      separator: "-"
    commit-message:
      prefix: "deps:"
      include: "scope"
    reviewers:
      - devops-team
    allow:
      - dependency-type: "all"
    ignore:
      - dependency-name: "jquery"  # Exclude specific packages

  # Docker images
  - package-ecosystem: docker
    directory: "/"
    schedule:
      interval: weekly

  # GitHub Actions
  - package-ecosystem: github-actions
    directory: "/"
    schedule:
      interval: weekly
```

**Dependabot PR Example:**
```
Title: Bump lodash from 4.17.20 to 4.17.21

Changes:
├── npm audit: 4 moderate vulnerabilities fixed
├── Tests: ✓ All passing
├── Security: ✓ No breaking changes
├── Changelog: Fixed prototype pollution

Auto-merge enabled: ✓ (tests pass)
```

---

### Method 2: npm audit (Built-in)

```bash
# Check for vulnerable packages
npm audit

# Output:
# found 12 vulnerabilities
# ├── 3 critical
# ├── 5 high
# ├── 4 moderate
# └── 0 low

# Fix automatically (may break things)
npm audit fix

# Fix with caution (review before updating)
npm audit fix --dry-run

# Exclude specific vulnerabilities
npm audit --audit-level=moderate
# Only report moderate+ severity
```

**Add to CI/CD:**

```yaml
# .github/workflows/dependency-check.yml
name: Dependency Check

on: [push, pull_request]

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - run: npm ci
    
    - run: npm audit --audit-level=moderate
      # Fail if moderate+ vulnerabilities found
```

---

### Method 3: OWASP Dependency-Check (More Comprehensive)

```yaml
# .github/workflows/dependency-check.yml
name: Dependency-Check

on: [push]

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Run Dependency-Check
      uses: dependency-check/Dependency-Check_Action@main
      with:
        path: '.'
        format: 'HTML'
        args: >
          --enableExperimental
          --enableRetired
    
    - name: Upload results
      if: always()
      uses: actions/upload-artifact@v3
      with:
        name: dependency-check-report
        path: reports/
```

---

### Method 4: Snyk (Advanced, Free-tier Available)

```yaml
# .github/workflows/snyk.yml
name: Snyk Security Scan

on: [push, pull_request]

jobs:
  snyk:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Run Snyk scan
      uses: snyk/actions/node@master
      env:
        SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
      with:
        args: --severity-threshold=high
```

---

### Dependency Scanning Tools Comparison

```
┌─────────────────────────────────────────────────┐
│ Tool Comparison                                 │
├─────────────────────────────────────────────────┤
│ Tool              │ Cost   │ Speed │ Accuracy  │
├───────────────────┼────────┼───────┼───────────┤
│ npm audit         │ Free   │ Fast  │ Good      │
│ Dependabot        │ Free   │ Fast  │ Very Good │
│ OWASP Dep-Check   │ Free   │ Med   │ Good      │
│ Snyk              │ $$$    │ Fast  │ Excellent │
│ WhiteSource       │ $$$    │ Fast  │ Excellent │
└─────────────────────────────────────────────────┘
```

---

## 5️⃣ VULNERABILITY SCANNING (Container Images)

### Q: What is container vulnerability scanning?

**A:**
```
Container scanning = Find CVEs in Docker images
├── Scans base image (Ubuntu, Alpine, etc.)
├── Scans all installed packages
├── Finds: Unpatched OS packages, vulnerable libraries
├── When: Before pushing to registry, before deployment
└── Tools: Trivy, Grype, Snyk, Aqua, Anchore
```

---

### Trivy (Free, Fast, Accurate)

```yaml
# .github/workflows/trivy.yml
name: Trivy Container Scan

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  trivy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3

    - name: Build Docker image
      run: docker build -t myapp:${{ github.sha }} .

    - name: Run Trivy vulnerability scan
      uses: aquasecurity/trivy-action@master
      with:
        image-ref: myapp:${{ github.sha }}
        format: 'sarif'
        output: 'trivy-results.sarif'
        severity: 'CRITICAL,HIGH'

    - name: Upload Trivy results to GitHub Security
      uses: github/codeql-action/upload-sarif@v2
      if: always()
      with:
        sarif_file: 'trivy-results.sarif'

    - name: Fail if CRITICAL found
      run: |
        docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
          aquasec/trivy image --severity CRITICAL \
          --exit-code 1 myapp:${{ github.sha }}
```

---

## 6️⃣ SOFTWARE BILL OF MATERIALS (SBOM)

### Q: What is SBOM?

**A:**
```
SBOM = List of all software components in your application
├── Every dependency
├── Version numbers
├── License information
├── Known vulnerabilities
└── Required for: Supply chain security, compliance

Use cases:
├── Identify vulnerable dependencies quickly
├── License compliance (GPL, MIT, etc.)
├── Compliance requirements (SLSA, executive orders)
├── Supply chain attacks (know what you depend on)
└── Incident response (what's affected by CVE?)

Formats:
├── SPDX (standard, verbose)
├── CycloneDX (focused on components)
└── SWID (Windows-focused)
```

---

### Generate SBOM with CycloneDX

```bash
# Install CycloneDX npm plugin
npm install -g @cyclonedx/npm

# Generate SBOM
cyclonedx-npm -o sbom.json

# Output example:
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.4",
  "components": [
    {
      "type": "library",
      "name": "express",
      "version": "4.18.2",
      "licenses": [
        {
          "license": {
            "name": "MIT"
          }
        }
      ],
      "purl": "pkg:npm/express@4.18.2",
      "vulnerabilities": [
        {
          "ref": "CVE-2021-12345",
          "severity": "HIGH"
        }
      ]
    }
  ]
}
```

---

### Generate SBOM in GitHub Actions

```yaml
# .github/workflows/sbom.yml
name: Generate SBOM

on:
  push:
    branches: [main]
  schedule:
    - cron: '0 0 * * 0'  # Weekly

jobs:
  sbom:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3

    - uses: actions/setup-node@v3
      with:
        node-version: '18'

    - run: npm ci

    - name: Generate CycloneDX SBOM
      run: |
        npm install -g @cyclonedx/npm
        cyclonedx-npm -o sbom.cyclonedx.json

    - name: Generate SPDX SBOM
      uses: spdx/spdx-sbom-action@v0.0.11
      with:
        output: sbom.spdx.json

    - name: Upload SBOM
      uses: actions/upload-artifact@v3
      with:
        name: sbom
        path: |
          sbom.cyclonedx.json
          sbom.spdx.json

    - name: Commit SBOM to repository
      run: |
        git config user.name "github-actions"
        git config user.email "actions@github.com"
        git add sbom.*.json
        git commit -m "Update SBOM" || true
        git push
```

---

### Analyze SBOM for Vulnerabilities

```bash
# Using Grype to scan SBOM for vulnerabilities
grype sbom:sbom.cyclonedx.json

# Output:
# myapp (directory)
# ├── express 4.18.2 (npm)
# │   ├── CVE-2021-12345 High
# │   └── CVE-2022-54321 Medium
# ├── lodash 4.17.20 (npm)
# │   └── CVE-2018-16487 High
# └── ...
```

---

## 7️⃣ COMPLETE SECURITY SCANNING WORKFLOW

```yaml
# .github/workflows/security-scan.yml
name: Complete Security Scan

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 0 * * 0'  # Weekly

jobs:
  # 1. SAST: Code scanning
  sast:
    name: SAST - CodeQL
    runs-on: ubuntu-latest
    permissions:
      security-events: write
    strategy:
      matrix:
        language: ['javascript']
    steps:
    - uses: actions/checkout@v3

    - name: Initialize CodeQL
      uses: github/codeql-action/init@v2
      with:
        languages: ${{ matrix.language }}

    - name: Autobuild
      uses: github/codeql-action/autobuild@v2

    - name: Perform CodeQL Analysis
      uses: github/codeql-action/analyze@v2

  # 2. SAST: SonarQube
  sonarqube:
    name: SAST - SonarQube
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
      with:
        fetch-depth: 0

    - uses: actions/setup-node@v3
      with:
        node-version: '18'

    - run: npm ci
    - run: npm test -- --coverage
    - uses: SonarSource/sonarcloud-github-action@master
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        SONARQUBE_TOKEN: ${{ secrets.SONARQUBE_TOKEN }}

  # 3. Dependency scanning
  deps:
    name: Dependency Scan
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-node@v3
      with:
        node-version: '18'

    - run: npm ci
    - run: npm audit --audit-level=moderate

    # OWASP Dependency-Check
    - uses: dependency-check/Dependency-Check_Action@main
      with:
        path: '.'
        format: 'SARIF'
    
    - uses: github/codeql-action/upload-sarif@v2
      if: always()
      with:
        sarif_file: reports/dependency-check-report.sarif

  # 4. Secret scanning
  secrets:
    name: Secret Scan
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
      with:
        fetch-depth: 0

    - name: TruffleHog Secret Scan
      uses: trufflesecurity/trufflehog@main
      with:
        path: ./
        base: ${{ github.event.repository.default_branch }}
        head: HEAD

  # 5. Container scanning
  container:
    name: Container Scan
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3

    - name: Build image
      run: docker build -t myapp:${{ github.sha }} .

    - name: Trivy scan
      uses: aquasecurity/trivy-action@master
      with:
        image-ref: myapp:${{ github.sha }}
        format: 'sarif'
        output: 'trivy-results.sarif'

    - uses: github/codeql-action/upload-sarif@v2
      with:
        sarif_file: 'trivy-results.sarif'

  # 6. SBOM generation
  sbom:
    name: Generate SBOM
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-node@v3
      with:
        node-version: '18'

    - run: npm ci
    - run: npm install -g @cyclonedx/npm
    - run: cyclonedx-npm -o sbom.cyclonedx.json

    - uses: actions/upload-artifact@v3
      with:
        name: sbom
        path: sbom.cyclonedx.json

  # 7. Results check
  security-check:
    name: Security Check
    needs: [sast, sonarqube, deps, secrets, container]
    runs-on: ubuntu-latest
    if: always()
    steps:
    - name: Check security results
      run: |
        if [ "${{ needs.sast.result }}" = "failure" ]; then
          echo "❌ SAST failed"
          exit 1
        fi
        if [ "${{ needs.deps.result }}" = "failure" ]; then
          echo "❌ Dependency scan failed"
          exit 1
        fi
        if [ "${{ needs.secrets.result }}" = "failure" ]; then
          echo "❌ Secret scan found secrets"
          exit 1
        fi
        if [ "${{ needs.container.result }}" = "failure" ]; then
          echo "❌ Container scan failed"
          exit 1
        fi
        echo "✅ All security checks passed"
```

---

## 8️⃣ SECURITY SCANNING STRATEGY

### Scanning Checklist

```
┌─────────────────────────────────────────────────┐
│ Security Scanning Checklist                     │
├─────────────────────────────────────────────────┤
│ DEVELOPMENT                                     │
│ ☐ Pre-commit hooks (detect secrets locally)    │
│ ☐ IDE plugins (SonarLint, Semgrep)            │
│ ☐ Git pre-push scan (don't push secrets)      │
│                                                │
│ PULL REQUEST                                   │
│ ☐ SAST (CodeQL, SonarQube)                    │
│ ☐ Dependency scan (Dependabot, npm audit)    │
│ ☐ Secret scanning (GitHub, TruffleHog)       │
│ ☐ Linting (ESLint, Prettier)                 │
│ ☐ Unit tests (Jest, Mocha)                   │
│ ☐ Code review (human eyes)                   │
│                                                │
│ MERGE TO MAIN                                  │
│ ☐ All PR checks pass                          │
│ ☐ Minimum approvals (2 developers)            │
│ ☐ CODEOWNERS approval if available            │
│                                                │
│ BEFORE DEPLOYMENT                              │
│ ☐ Container vulnerability scan (Trivy)        │
│ ☐ SBOM generation                             │
│ ☐ License compliance check                    │
│ ☐ Generate deployment report                  │
│                                                │
│ PRODUCTION (Continuous)                        │
│ ☐ DAST (weekly or before release)            │
│ ☐ Runtime vulnerability monitoring            │
│ ☐ Log analysis                                │
│ ☐ Security alerts                             │
└─────────────────────────────────────────────────┘
```

---

## 9️⃣ REMEDIATION WORKFLOW

```
Vulnerability Found
        ↓
├─ Critical? → Fix immediately → Deploy in hotfix
├─ High?    → Fix in next sprint → Deploy in release
└─ Medium?  → Backlog → Fix when convenient

Example Timeline:
Day 1: CVE-2024-12345 Critical in Express
       ├ Report created
       ├ Team notified
       ├ Hotfix deployed
       └ New version in prod

Day 2: Monitoring for new attacks
       └ No suspicious traffic

Week 1: Post-mortem
        ├ Why didn't we catch it?
        ├ Improve scanning
        └ Update processes
```

---

## 🔟 INTERVIEW ANSWERS

**Q: How do you implement SAST in GitHub?**

> I use GitHub's built-in CodeQL for free, auto-enabled on all repos. For more comprehensive scanning, I integrate SonarQube (code quality + security) in CI/CD. Every PR runs SAST before merge. If critical issues found, PR is blocked. Developers get immediate feedback on vulnerabilities in their code.

**Q: Difference between SAST and DAST?**

> SAST scans source code (static, no execution) - fast, finds logic bugs. DAST scans running application (dynamic, with execution) - slower, finds runtime issues. I use both: SAST in development (quick feedback), DAST in staging weekly (real-world testing). They're complementary.

**Q: How do you handle dependencies?**

> Enable GitHub Dependabot (auto-detects CVEs, creates fix PRs). Run npm audit in CI/CD (blocks if moderate+ vulnerabilities). Generate SBOM weekly for compliance. Review security advisories daily. Keep dependencies updated automatically when safe (tests pass).

**Q: What's SBOM and why important?**

> SBOM = Software Bill of Materials (list of all dependencies + versions). Critical for: identifying affected components when CVE published, license compliance, supply chain security. Generate with CycloneDX, analyze with Grype. Required for federal contracts (executive order).

**Q: Your scanning workflow?**

> On every PR: CodeQL (SAST), npm audit (dependencies), TruffleHog (secrets), ESLint (code quality). Before merge: SonarQube quality gates. Before deploy: Trivy container scan, generate SBOM. Weekly DAST scan in staging. Results all upload to GitHub Security tab for visibility.

