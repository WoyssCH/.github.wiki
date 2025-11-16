## Projekt-Übersicht

**Projekt:** Woyss - Enterprise Next.js Application mit Machine Learning (ML) Features
**Repository:** https://github.com/WoyssCH/Woyss-Website-Site
**Stack:** Next.js 15.5.2, TypeScript, JavaScript, Prisma, PostgreSQL
**Team:** Senior Development Team (2 Entwickler)

---

## 1. Versionskontrolle & Ordnerstruktur

### 1.1 Git Repository Setup

Das Projekt ist unter Git-Versionskontrolle auf GitHub:

- **Remote:** `https://github.com/WoyssCH/Woyss-Website-Site.git`
- **Aktueller Feature Branch:** `feature/knowledge_base`
- **Main Branch:** `main`

### 1.2 Projekt-Ordnerstruktur

```
homepage/
├── .git/                          # Git Versionskontrolle
├── .dvc/                          # DVC Konfiguration (neu)
├── .github/                       # GitHub Actions & Workflows (neu)
│   ├── workflows/
│   │   ├── ci.yml                # Continuous Integration
│   │   ├── lint.yml              # Code Quality Checks
│   │   └── pr-checks.yml         # Pull Request Validierung
│   └── PULL_REQUEST_TEMPLATE.md  # PR Template
│
├── app/                          # Next.js App Router
│   ├── _components/              # Shared Components
│   ├── _lib/                     # Core Libraries
│   ├── api/                      # API Routes
│   └── (dashboard)/              # Dashboard Routes
│
├── components/                   # Reusable UI Components
├── prisma/                       # Database Schema & Migrations
│   ├── schema.prisma
│   ├── migrations/
│   └── seed*.ts
│
├── sql_files/                    # SQL DDL & Migrations (SSOT)
├── public/                       # Static Assets
├── scripts/                      # Build & Deployment Scripts
│
├── data/                         # DVC Tracked Data (neu)
│   ├── datasets/                 # Training Datasets
│   ├── models/                   # ML Models
│   └── embeddings/               # Vector Embeddings
│
├── .gitignore                    # Git Ignore Rules
├── .dvcignore                    # DVC Ignore Rules (neu)
├── dvc.yaml                      # DVC Pipeline Definition (neu)
├── dvc.lock                      # DVC Lock File (neu)
│
└── docs/                         # Dokumentation (neu)
    ├── BRANCHING_STRATEGY.md
    ├── CODE_STANDARDS.md
    └── REVIEW_CHECKLIST.md
```

---

## 2. Branching Workflow - Git Flow

### 2.1 Branch-Strategie

Wir verwenden einen **angepassten Git Flow** für Enterprise-Entwicklung:

```
main (production)
  │
  ├── develop (integration)
  │     │
  │     ├── feature/* (neue Features)
  │     ├── bugfix/* (Bug Fixes)
  │     ├── hotfix/* (kritische Fixes)
  │     └── copilot/* (AI-generierte Fixes)
  │
  └── release/* (Release-Vorbereitung)
```

### 2.2 Branch-Typen und Naming Conventions

| Branch Type | Präfix     | Beispiel                       | Lebensdauer | Merge Target       |
| ----------- | ---------- | ------------------------------ | ----------- | ------------------ |
| **Main**    | `main`     | `main`                         | Permanent   | -                  |
| **Develop** | `develop`  | `develop`                      | Permanent   | `main`             |
| **Feature** | `feature/` | `feature/knowledge-base`       | Temporär    | `develop`          |
| **Bugfix**  | `bugfix/`  | `bugfix/auth-session-timeout`  | Temporär    | `develop`          |
| **Hotfix**  | `hotfix/`  | `hotfix/security-patch-v1.2.1` | Temporär    | `main` + `develop` |
| **Release** | `release/` | `release/v1.3.0`               | Temporär    | `main`             |
| **Copilot** | `copilot/` | `copilot/fix-28`               | Temporär    | `develop`          |

### 2.3 Workflow-Regeln

#### Feature-Entwicklung

```bash
# 1. Feature Branch erstellen
git checkout develop
git pull origin develop
git checkout -b feature/neue-funktion

# 2. Entwicklung & Commits
git add .
git commit -m "feat: Implementiere neue Funktion"

# 3. Branch pushen
git push origin feature/neue-funktion

# 4. Pull Request erstellen (via GitHub)
# 5. Code Review durchführen
# 6. Nach Approval: Merge in develop
```

#### Release-Prozess

```bash
# 1. Release Branch erstellen
git checkout develop
git checkout -b release/v1.3.0

# 2. Version Updates & Testing
npm version 1.3.0
git commit -am "chore: Version bump to 1.3.0"

# 3. Merge in main + tag
git checkout main
git merge release/v1.3.0
git tag -a v1.3.0 -m "Release v1.3.0"
git push origin main --tags

# 4. Merge zurück in develop
git checkout develop
git merge release/v1.3.0
git push origin develop

# 5. Release Branch löschen
git branch -d release/v1.3.0
```

#### Hotfix-Prozess

```bash
# 1. Hotfix Branch von main
git checkout main
git checkout -b hotfix/critical-bug

# 2. Fix implementieren
git commit -am "fix: Kritischen Bug beheben"

# 3. Merge in main + tag
git checkout main
git merge hotfix/critical-bug
git tag -a v1.2.1 -m "Hotfix v1.2.1"

# 4. Merge in develop
git checkout develop
git merge hotfix/critical-bug

# 5. Push + cleanup
git push origin main develop --tags
git branch -d hotfix/critical-bug
```

### 2.4 Branch Protection Rules

Konfiguration für GitHub Branch Protection:

**`main` Branch:**

- ✅ Require pull request reviews (min. 1 approval)
- ✅ Require status checks to pass (CI/CD)
- ✅ Require branches to be up to date
- ✅ Require signed commits (optional)
- ✅ Include administrators
- ❌ Allow force pushes
- ❌ Allow deletions

**`develop` Branch:**

- ✅ Require pull request reviews (min. 1 approval)
- ✅ Require status checks to pass
- ✅ Require branches to be up to date
- ❌ Allow force pushes
- ❌ Allow deletions

---

## 3. Entwicklungsstandards & Code Quality

### 3.1 Code Standards

#### TypeScript Standards

- **Strict Mode:** Aktiviert in `tsconfig.json`
- **ESLint:** Konfiguriert in `eslint.config.mjs`
- **Prettier:** Format on save (`.prettierrc` hinzufügen)
- **Import Ordering:** Automatisch sortieren

#### Naming Conventions

```typescript
// Files: kebab-case
user - profile.tsx;
api - client.ts;

// Components: PascalCase
export const UserProfile = () => {};

// Functions: camelCase
export function calculateTotal() {}

// Constants: UPPER_SNAKE_CASE
export const API_BASE_URL = "...";

// Types/Interfaces: PascalCase
interface UserData {}
type ApiResponse = {};
```

#### Commit Message Convention (Conventional Commits)

```
<type>(<scope>): <subject>

Types:
- feat: Neue Feature
- fix: Bug Fix
- docs: Dokumentation
- style: Formatierung
- refactor: Code Refactoring
- test: Tests
- chore: Build/Dependencies
- perf: Performance Verbesserung
- ci: CI/CD Änderungen

Beispiele:
feat(auth): Implementiere OAuth2 Login
fix(api): Behebe Timeout bei /api/appointments
docs(readme): Update Installation Guide
refactor(components): Extrahiere Calendar Logic
```

### 3.2 Automatisierte Code-Analyse

#### ESLint Konfiguration (erweitert)

Erstelle `.eslintrc.extended.json`:

```json
{
  "extends": ["next/core-web-vitals", "next/typescript"],
  "plugins": ["@typescript-eslint", "import"],
  "rules": {
    "@typescript-eslint/no-explicit-any": "error",
    "@typescript-eslint/no-unused-vars": [
      "error",
      {
        "argsIgnorePattern": "^_",
        "varsIgnorePattern": "^_"
      }
    ],
    "react/no-unescaped-entities": "error",
    "react-hooks/exhaustive-deps": "error",
    "@next/next/no-img-element": "error",
    "import/order": [
      "error",
      {
        "groups": ["builtin", "external", "internal", "parent", "sibling", "index"],
        "newlines-between": "always",
        "alphabetize": { "order": "asc" }
      }
    ],
    "no-console": ["warn", { "allow": ["warn", "error"] }],
    "prefer-const": "error",
    "no-var": "error"
  }
}
```

#### Prettier Konfiguration

Erstelle `.prettierrc`:

```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": false,
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false,
  "arrowParens": "always",
  "endOfLine": "lf"
}
```

#### TypeScript Strict Checks

Update `tsconfig.json`:

```json
{
  "compilerOptions": {
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

#### Husky Pre-commit Hooks

Installation:

```bash
npm install --save-dev husky lint-staged
npx husky init
```

`.husky/pre-commit`:

```bash
#!/usr/bin/env sh
npx lint-staged
```

`package.json`:

```json
{
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{json,md}": ["prettier --write"]
  }
}
```

### 3.3 GitHub Actions CI/CD

#### `.github/workflows/ci.yml`

```yaml
name: CI

on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main, develop]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check

  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
      - run: npm ci
      - run: npm run build

  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm audit --production
```

---

## 4. Sicherheit & GitHub Security Features

### 4.1 Automatisierte Sicherheitschecks

#### GitHub Security Features aktivieren

**Dependabot:**

- ✅ Dependabot alerts - Automatische Benachrichtigungen bei verwundbaren Dependencies
- ✅ Dependabot security updates - Automatische PRs für Security Patches
- ✅ Dependabot version updates - Automatische Dependency Updates

**Code Scanning:**

- ✅ ESlint Scanning - Erkennung von Sicherheits- bzw. Funktionsrelevanten ESlint Errors
- ✅ Secret Scanning - Erkennung von API Keys, Tokens, Passwörtern
- ✅ Secret Scanning Push Protection - Verhindert das Pushen von Secrets

**Repository Security:**

- ✅ Security Policy (`SECURITY.md`)
- ✅ Security Advisories - Private Kommunikation über Schwachstellen
- ✅ Vulnerability Reporting

#### `.github/workflows/security.yml`

```yaml
name: Security Checks

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]
  schedule:
    # Run every Monday at 06:00 UTC
    - cron: '0 6 * * 1'

jobs:
  dependency-review:
    runs-on: ubuntu-latest
    name: Dependency Review
    if: github.event_name == 'pull_request'
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Dependency Review
        uses: actions/dependency-review-action@v4
        with:
          fail-on-severity: moderate
          allow-licenses: MIT, Apache-2.0, BSD-3-Clause, ISC, BSD-2-Clause, CC0-1.0, Unlicense

  npm-audit:
    runs-on: ubuntu-latest
    name: NPM Security Audit
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'yarn'

      - name: Install Dependencies
        run: yarn install --frozen-lockfile

      - name: Run yarn audit
        run: yarn audit --audit-level=moderate
        continue-on-error: true

      - name: Check for outdated packages
        run: npm outdated || true

  owasp-dependency-check:
    runs-on: ubuntu-latest
    name: OWASP Dependency Check
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'yarn'

      - name: Install Dependencies
        run: yarn install --frozen-lockfile

      - name: Generate package-lock.json for OWASP
        run: |
          # OWASP Dependency-Check requires package-lock.json
          # Generate it from package.json for compatibility
          npm install --package-lock-only --legacy-peer-deps
          ls -la package-lock.json || echo "Warning: package-lock.json not generated"

      - name: Run OWASP Dependency-Check
        uses: dependency-check/Dependency-Check_Action@main
        with:
          project: 'homepage'
          path: '.'
          format: 'HTML'
          args: >
            --failOnCVSS 7
            --enableRetired
            --disableYarnAudit
            --nodeAuditSkipDevDependencies
            --nodePackageSkipDevDependencies
        continue-on-error: true

      - name: Upload Dependency-Check Report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: dependency-check-report
          path: reports/
          
      - name: Check for Critical Vulnerabilities
        if: always()
        run: |
          if [ -f reports/dependency-check-report.html ]; then
            echo "✅ OWASP Dependency-Check completed"
            echo "📊 Report available in artifacts"
          else
            echo "⚠️ Report generation failed, but continuing..."
          fi

  eslint-security:
    runs-on: ubuntu-latest
    name: ESLint Security Scan
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'yarn'

      - name: Install Dependencies
        run: yarn install --frozen-lockfile

      - name: Install ESLint Security Plugins
        run: |
          npm install --save-dev eslint-plugin-security eslint-plugin-no-secrets

      - name: Run ESLint Security Scan
        run: npx eslint . --ext .ts,.tsx,.js,.jsx --format json --output-file eslint-security-report.json || true

      - name: Display Security Issues
        run: |
          echo "🔍 ESLint Security Scan Results:"
          if [ -f eslint-security-report.json ]; then
            node -e "
            const fs = require('fs');
            const report = JSON.parse(fs.readFileSync('eslint-security-report.json', 'utf8'));
            
            // Filter only ERROR level security issues
            const criticalIssues = report.filter(r => r.errorCount > 0).map(file => ({
              ...file,
              messages: file.messages.filter(msg => 
                msg.severity === 2 && 
                (msg.ruleId?.includes('security/') || msg.ruleId?.includes('no-secrets/'))
              )
            })).filter(f => f.messages.length > 0);
            
            if (criticalIssues.length === 0) {
              console.log('✅ No critical security issues found');
            } else {
              console.log('❌ Critical security issues found:');
              criticalIssues.forEach(file => {
                console.log('\nFile:', file.filePath);
                file.messages.forEach(msg => {
                  console.log(\`  Line \${msg.line}: \${msg.message} (\${msg.ruleId})\`);
                });
              });
              process.exit(1);
            }
            "
          fi

      - name: Upload ESLint Report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: eslint-security-report
          path: eslint-security-report.json

  secret-scanning:
    runs-on: ubuntu-latest
    name: Secret Scanning
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: TruffleHog Secret Scan (PR)
        if: github.event_name == 'pull_request'
        uses: trufflesecurity/trufflehog@main
        with:
          path: ./
          base: ${{ github.event.pull_request.base.sha }}
          head: ${{ github.event.pull_request.head.sha }}
          extra_args: --only-verified

      - name: TruffleHog Secret Scan (Push)
        if: github.event_name == 'push'
        uses: trufflesecurity/trufflehog@main
        with:
          path: ./
          base: ${{ github.event.before }}
          head: ${{ github.event.after }}
          extra_args: --only-verified

      - name: TruffleHog Full Repository Scan (Schedule)
        if: github.event_name == 'schedule'
        uses: trufflesecurity/trufflehog@main
        with:
          path: ./
          extra_args: --only-verified

  prisma-security:
    runs-on: ubuntu-latest
    name: Prisma Schema Validation
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'yarn'

      - name: Install Dependencies
        run: yarn install --frozen-lockfile

      - name: Prisma Schema Validation
        run: npx prisma validate
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}

      - name: Check Prisma Migrations
        run: npx prisma migrate diff --from-empty --to-schema-datamodel prisma/schema.prisma --script || true
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}

  env-security-check:
    runs-on: ubuntu-latest
    name: Environment Security Check
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Check for exposed secrets in code
        run: |
          echo "🔍 Scanning for potential hardcoded secrets..."
          
          # Check for common secret patterns (excluding test files and configs)
          FOUND=0
          
          # Search for potential API keys (excluding comments and env examples)
          if grep -rn "api[_-]key\s*=\s*['\"][a-zA-Z0-9]" --include="*.{ts,tsx,js,jsx}" --exclude-dir={node_modules,.next,build} . 2>/dev/null | grep -v "//\|/\*\|\.example"; then
            echo "⚠️ Potential API keys found in code"
            FOUND=1
          fi
          
          # Search for potential passwords
          if grep -rn "password\s*=\s*['\"][^'\"]" --include="*.{ts,tsx,js,jsx}" --exclude-dir={node_modules,.next,build} . 2>/dev/null | grep -v "//\|/\*\|placeholder\|example"; then
            echo "⚠️ Potential hardcoded passwords found"
            FOUND=1
          fi
          
          # Search for AWS keys
          if grep -rn "AKIA[0-9A-Z]{16}" --include="*.{ts,tsx,js,jsx,json}" --exclude-dir={node_modules,.next,build} . 2>/dev/null; then
            echo "⚠️ Potential AWS access keys found"
            FOUND=1
          fi
          
          if [ $FOUND -eq 0 ]; then
            echo "✅ No obvious hardcoded secrets detected"
          else
            echo "❌ Please review the findings above and remove any hardcoded secrets"
            echo "Use environment variables instead"
            exit 1
          fi
```

### 4.2 Dependabot Konfiguration

#### `.github/dependabot.yml`

```yaml
version: 2
updates:
  # npm dependencies
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
      day: "monday"
      time: "06:00"
    open-pull-requests-limit: 10
    reviewers:
      - "WoyssCH"
    assignees:
      - "WoyssCH"
    commit-message:
      prefix: "chore(deps)"
      include: "scope"
    labels:
      - "dependencies"
      - "automated"
    ignore:
      # Major updates require manual review
      - dependency-name: "*"
        update-types: ["version-update:semver-major"]
    groups:
      # Group dev dependencies
      dev-dependencies:
        applies-to: version-updates
        dependency-type: "development"
        update-types:
          - "minor"
          - "patch"
      # Group production dependencies
      production-dependencies:
        applies-to: version-updates
        dependency-type: "production"
        update-types:
          - "patch"

  # GitHub Actions
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
    commit-message:
      prefix: "ci"
    labels:
      - "ci"
      - "automated"

  # Docker
  - package-ecosystem: "docker"
    directory: "/"
    schedule:
      interval: "weekly"
    commit-message:
      prefix: "chore(docker)"
    labels:
      - "docker"
      - "automated"
```

### 4.3 Security Policy

#### `SECURITY.md`

```markdown
# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

**DO NOT** create a public GitHub issue for security vulnerabilities.

### How to Report

1. **GitHub Security Advisories** (Preferred)
   - Navigate to: Security → Advisories → New draft security advisory
   - Provide detailed information about the vulnerability

2. **Email**
   - Send details to: security@woyss.ch
   - Include: Description, Impact, Steps to Reproduce, Potential Fix

### What to Expect

- **Initial Response:** Within 48 hours
- **Status Update:** Every 72 hours
- **Resolution Target:** Critical issues within 7 days

### Disclosure Policy

- Coordinated disclosure after fix is deployed
- Credit given to reporter (if desired)
- CVE assignment for significant vulnerabilities

## Security Best Practices

### For Developers

1. **Never commit secrets**
   - Use `.env.local` for local development
   - Use environment variables in production
   - Leverage GitHub Secrets for CI/CD

2. **Dependencies**
   - Review Dependabot alerts within 24h
   - Update vulnerable dependencies immediately
   - Run `npm audit` before each PR

3. **Code Review**
   - Check for SQL injection vulnerabilities
   - Validate all user inputs
   - Review authentication/authorization logic
   - Check for XSS vulnerabilities

4. **Database Security**
   - Use Prisma parameterized queries (default)
   - Never build SQL with string concatenation
   - Implement rate limiting on APIs
   - Use row-level security where applicable

### For Production

1. **Environment Variables**
   - Rotate secrets regularly (every 90 days)
   - Use strong random values (min. 32 characters)
   - Implement secret scanning in CI/CD

2. **Access Control**
   - Principle of least privilege
   - Multi-factor authentication required
   - Regular access reviews

3. **Monitoring**
   - Real-time alerting for suspicious activities
   - Log all authentication attempts
   - Track API rate limits

## Security Checklist

- [x] GitHub Secret Scanning enabled
- [x] Dependabot alerts enabled
- [x] CodeQL analysis configured
- [x] Branch protection rules active
- [x] Required reviews for PRs
- [x] npm audit in CI/CD
- [ ] Security training completed
- [ ] Incident response plan documented
```

### 4.4 Sicherheitsrichtlinien für Entwicklung

#### Environment Variables Management

**`.env.example`** (committed):

```bash
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/woyss"

# Authentication
NEXT_AUTH_SECRET="generate-with-openssl-rand-base64-32"
NEXT_AUTH_URL="http://localhost:3000"

# APIs
OPENAI_API_KEY="sk-..."
TWILIO_ACCOUNT_SID="AC..."
TWILIO_AUTH_TOKEN="..."

# Google Calendar
GOOGLE_CLIENT_ID="..."
GOOGLE_CLIENT_SECRET="..."

# Monitoring
SENTRY_DSN="https://..."
```

**`.env.local`** (gitignored):

```bash
# Actual secrets - NEVER COMMIT
DATABASE_URL="postgresql://real_user:real_pass@prod.db:5432/woyss_prod"
NEXT_AUTH_SECRET="actual_secret_here"
# ... real values
```

#### Secrets Rotation Schedule

```typescript
// scripts/security/rotate-secrets.ts
/**
 * Automated Secret Rotation
 * Run monthly via GitHub Actions
 */
export const SECRET_ROTATION_SCHEDULE = {
  DATABASE_CREDENTIALS: "90 days",
  API_KEYS: "90 days",
  JWT_SECRETS: "30 days",
  SESSION_SECRETS: "30 days",
  OAUTH_SECRETS: "180 days",
};
```

### 4.5 Security Monitoring & Alerts

#### GitHub Security Alerts Configuration

**Severity Levels:**

- 🔴 **Critical:** Immediate action required (< 4 hours)
- 🟠 **High:** Action within 24 hours
- 🟡 **Moderate:** Action within 1 week
- 🟢 **Low:** Review in next sprint

**Alert Channels:**

```yaml
# .github/workflows/security-alerts.yml
name: Security Alert Notifications

on:
  repository_vulnerability_alert:
    types: [create]

jobs:
  notify:
    runs-on: ubuntu-latest
    steps:
      - name: Send Slack Notification
        uses: slackapi/slack-github-action@v1
        with:
          webhook-url: ${{ secrets.SLACK_WEBHOOK_URL }}
          payload: |
            {
              "text": "🔒 Security Alert: ${{ github.event.alert.severity }}",
              "blocks": [
                {
                  "type": "section",
                  "text": {
                    "type": "mrkdwn",
                    "text": "*New Security Vulnerability Detected*\n\n*Package:* ${{ github.event.alert.package.name }}\n*Severity:* ${{ github.event.alert.severity }}\n*CVE:* ${{ github.event.alert.external_id }}"
                  }
                }
              ]
            }
```

### 4.6 Security Testing Integration

#### `.github/workflows/security-testing.yml`

```yaml
name: Security Testing

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]
  schedule:
    - cron: "0 3 * * 0" # Sonntags um 03:00

jobs:
  owasp-zap:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: ZAP Baseline Scan
        uses: zaproxy/action-baseline@v0.10.0
        with:
          target: "http://localhost:3000"
          rules_file_name: ".zap/rules.tsv"
          cmd_options: "-a"

  snyk-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run Snyk to check for vulnerabilities
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high

  license-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Check licenses
        uses: fossas/fossa-action@v1
        with:
          api-key: ${{ secrets.FOSSA_API_KEY }}
```

### 4.7 Compliance & Audit Trail

#### Git Commit Signing (GPG)

```bash
# GPG Key Setup
gpg --full-generate-key
gpg --list-secret-keys --keyid-format LONG
git config --global user.signingkey <KEY_ID>
git config --global commit.gpgsign true

# Verify Signed Commits
git log --show-signature
```

#### Audit Logging

```typescript
// app/_lib/audit/logger.ts
/**
 * Security Audit Logger
 * Logs all security-relevant actions
 */
export interface AuditLog {
  timestamp: Date;
  action: string;
  userId: string;
  resource: string;
  outcome: "success" | "failure";
  ipAddress: string;
  userAgent: string;
}

export const securityEvents = [
  "USER_LOGIN",
  "USER_LOGOUT",
  "PASSWORD_CHANGE",
  "PERMISSION_CHANGE",
  "DATA_ACCESS",
  "API_KEY_CREATED",
  "API_KEY_REVOKED",
  "FAILED_AUTH_ATTEMPT",
];
```

---

## 5. Code Review Prozess### 4.1 Pull Request Template

Erstelle `.github/PULL_REQUEST_TEMPLATE.md`:

```markdown
## Beschreibung

<!-- Kurze Beschreibung der Änderungen -->

## Typ der Änderung

- [ ] 🐛 Bug Fix
- [ ] ✨ Neue Feature
- [ ] 💥 Breaking Change
- [ ] 📝 Dokumentation
- [ ] ♻️ Refactoring
- [ ] ⚡ Performance

## Änderungen

-
-

## Testing

<!-- Wie wurden die Änderungen getestet? -->

- [ ] Lokal getestet
- [ ] Unit Tests hinzugefügt/aktualisiert
- [ ] E2E Tests durchgeführt

## Screenshots (falls UI-Änderungen)

## Checklist

- [ ] Code folgt Projekt-Standards
- [ ] Selbst-Review durchgeführt
- [ ] Kommentare für komplexen Code
- [ ] Dokumentation aktualisiert
- [ ] Keine Linter-Warnungen
- [ ] TypeScript Errors behoben
- [ ] Tests bestehen
- [ ] DVC tracked (falls Daten/Modelle)

## Related Issues

Closes #
```

### 4.2 Review Checklist

**Code Quality:**

- ✅ Code ist selbsterklärend und gut strukturiert
- ✅ Keine Code-Duplikation
- ✅ Error Handling implementiert
- ✅ TypeScript Types korrekt verwendet
- ✅ Keine `any` Types ohne Begründung

**Funktionalität:**

- ✅ Feature erfüllt Anforderungen
- ✅ Edge Cases behandelt
- ✅ Keine Regression in bestehenden Features

**Performance:**

- ✅ Keine unnötigen Re-renders (React)
- ✅ Datenbank-Queries optimiert
- ✅ Bundle Size nicht unnötig erhöht

**Sicherheit:**

- ✅ Keine sensiblen Daten im Code
- ✅ Input Validation implementiert
- ✅ SQL Injection Prevention (Prisma)
- ✅ XSS Prevention

**Testing:**

- ✅ Kritische Funktionen getestet
- ✅ Manuelles Testing durchgeführt

### 4.3 Review-Rollen

**Reviewer Verantwortlichkeiten:**

1. Code innerhalb 24h reviewen
2. Konstruktives Feedback geben
3. Fragen stellen statt Anweisungen
4. Approve nur wenn alle Checks bestanden

**Author Verantwortlichkeiten:**

1. Self-Review vor PR
2. Feedback zeitnah umsetzen
3. Diskussionen auflösen
4. Tests durchführen

---

## 5. Data Version Control (DVC)

### 5.1 DVC Setup

#### Installation

```bash
# DVC installieren
pip install dvc

# DVC mit Remote Storage initialisieren (S3/GCS/Azure)
dvc init
dvc remote add -d storage s3://woyss-ml-data/dvc-store
dvc remote modify storage region eu-central-1

# Oder lokaler Remote für Entwicklung
dvc remote add -d local /path/to/dvc-storage
```

#### `.dvc/config`

```ini
[core]
    remote = storage
    autostage = true

['remote "storage"']
    url = s3://woyss-ml-data/dvc-store
    region = eu-central-1

['remote "local"']
    url = ../dvc-storage
```

### 5.2 Datenstruktur für ML Features

```
data/
├── datasets/
│   ├── knowledge-base/
│   │   ├── raw/              # Rohe Eingabedaten
│   │   │   └── documents.jsonl.dvc
│   │   ├── processed/        # Verarbeitete Daten
│   │   │   └── embeddings.npz.dvc
│   │   └── metadata/
│   │       └── stats.json
│   │
│   ├── voice-ai/
│   │   ├── training/         # Training Datasets
│   │   │   └── voice_samples.tar.gz.dvc
│   │   └── validation/
│   │       └── test_set.tar.gz.dvc
│   │
│   └── analytics/
│       └── user_interactions.parquet.dvc
│
├── models/
│   ├── knowledge-base/
│   │   ├── embeddings_v1.0.0.pkl.dvc
│   │   ├── embeddings_v1.1.0.pkl.dvc
│   │   └── current -> embeddings_v1.1.0.pkl
│   │
│   ├── voice-ai/
│   │   └── custom_voice_model.bin.dvc
│   │
│   └── classifiers/
│       └── intent_classifier_v2.joblib.dvc
│
└── experiments/
    ├── exp-001-embeddings/
    │   ├── params.yaml
    │   ├── metrics.json
    │   └── model.pkl.dvc
    └── exp-002-finetuning/
        └── ...
```

### 5.3 DVC Workflow

#### Daten hinzufügen

```bash
# Neue Datasets tracken
dvc add data/datasets/knowledge-base/raw/documents.jsonl
git add data/datasets/knowledge-base/raw/documents.jsonl.dvc .gitignore
git commit -m "data: Add knowledge base documents dataset v1"

# Zu Remote pushen
dvc push
```

#### Modelle versionieren

```bash
# Trainiertes Modell tracken
dvc add data/models/knowledge-base/embeddings_v1.1.0.pkl
git add data/models/knowledge-base/embeddings_v1.1.0.pkl.dvc
git commit -m "model: Update embeddings model to v1.1.0"
git tag -a model-embeddings-v1.1.0 -m "Embeddings Model v1.1.0"
dvc push
git push origin --tags
```

#### Daten abrufen

```bash
# Alle Daten pullen
dvc pull

# Spezifische Datei pullen
dvc pull data/models/knowledge-base/embeddings_v1.1.0.pkl.dvc

# Checkout einer älteren Version
git checkout model-embeddings-v1.0.0
dvc checkout
```

### 5.4 DVC Pipeline Definition

#### `dvc.yaml`

```yaml
stages:
  preprocess:
    cmd: python scripts/ml/preprocess.py
    deps:
      - data/datasets/knowledge-base/raw/documents.jsonl
      - scripts/ml/preprocess.py
    params:
      - preprocess.chunk_size
      - preprocess.overlap
    outs:
      - data/datasets/knowledge-base/processed/chunks.jsonl

  generate_embeddings:
    cmd: python scripts/ml/generate_embeddings.py
    deps:
      - data/datasets/knowledge-base/processed/chunks.jsonl
      - scripts/ml/generate_embeddings.py
    params:
      - embeddings.model_name
      - embeddings.batch_size
    outs:
      - data/models/knowledge-base/embeddings_current.pkl
    metrics:
      - data/models/knowledge-base/metrics.json:
          cache: false

  evaluate:
    cmd: python scripts/ml/evaluate.py
    deps:
      - data/models/knowledge-base/embeddings_current.pkl
      - data/datasets/knowledge-base/validation/test_set.jsonl
      - scripts/ml/evaluate.py
    metrics:
      - data/experiments/current/evaluation.json:
          cache: false
```

#### Pipeline ausführen

```bash
# Komplette Pipeline
dvc repro

# Einzelne Stage
dvc repro generate_embeddings

# Experiments vergleichen
dvc exp show
dvc exp diff exp-001 exp-002
```

### 5.5 Git LFS vs DVC

**Verwende Git LFS für:**

- Statische Assets (Bilder, Icons, Logos)
- Kleine Binary Files (<100 MB)
- Files die selten ändern

**Verwende DVC für:**

- ML Models (>100 MB)
- Training Datasets
- Embeddings & Vectors
- Experimentelle Daten
- Files die oft versioniert werden

#### Git LFS Setup (optional)

```bash
git lfs install
git lfs track "*.png"
git lfs track "*.jpg"
git lfs track "*.mp4"
git add .gitattributes
git commit -m "chore: Configure Git LFS"
```

### 5.6 DVC Best Practices

1. **Versionierung:**
   - Models mit semantischer Versionierung: `v1.0.0`, `v1.1.0`
   - Git Tags für Model-Releases
   - Commit Messages mit Data/Model Änderungen

2. **Remote Storage:**
   - Produktions-Remote: S3/GCS/Azure Blob
   - Entwicklungs-Remote: Shared Network Drive
   - Backup-Strategie für kritische Models

3. **Daten-Hygiene:**
   - Rohdaten niemals überschreiben
   - Preprocessing-Scripts unter Git
   - Metadata & Stats dokumentieren

4. **Team-Kollaboration:**
   - `dvc pull` vor neuen Experiments
   - `dvc push` nach erfolgreichen Trainings
   - Experiments in separaten Branches

---

## 7. Implementation Roadmap

### Phase 1: Git Workflow Etablierung (Woche 1)

- [ ] Branch Protection Rules konfigurieren
- [ ] PR Template erstellen
- [ ] GitHub Actions CI/CD aufsetzen
- [ ] ESLint/Prettier Strict Mode
- [ ] Husky Pre-commit Hooks
- [ ] Team Onboarding & Documentation

### Phase 2: Code Standards Automatisierung (Woche 2)

- [ ] Erweiterte ESLint Rules
- [ ] TypeScript Strict Mode aktivieren
- [ ] Prettier Code Formatter
- [ ] Import Ordering
- [ ] Security Checks (npm audit)
- [ ] Erste Code Reviews nach neuen Standards

### Phase 3: Sicherheit & Compliance (Woche 2-3)

- [ ] Dependabot aktivieren und konfigurieren
- [ ] CodeQL Analysis einrichten
- [ ] Secret Scanning aktivieren
- [ ] Security.md erstellen
- [ ] Automated Security Testing (Snyk/OWASP ZAP)
- [ ] GPG Commit Signing (optional)
- [ ] Security Audit Logging implementieren

### Phase 4: DVC Integration (Woche 3-4)

- [ ] DVC Remote Storage Setup (S3/Local)
- [ ] Bestehende Models/Datasets tracken
- [ ] DVC Pipeline für Knowledge Base
- [ ] DVC Pipeline für Voice AI
- [ ] Team Training: DVC Workflows
- [ ] Documentation: DVC Best Practices

### Phase 5: Continuous Improvement (Woche 4+)

- [ ] Performance Monitoring
- [ ] Code Coverage Tracking
- [ ] Automated Testing Integration
- [ ] Release Automation
- [ ] Model Performance Tracking
- [ ] Retrospektive & Optimierung

---

## 7. Team Verantwortlichkeiten

### Git Workflow Maintainer

- Branch-Strategie überwachen
- Merge Conflicts auflösen
- Release-Prozess koordinieren
- Git-Best-Practices dokumentieren

### Code Quality Lead

- ESLint/Prettier Regeln warten
- Code Review Standards definieren
- CI/CD Pipelines optimieren
- Performance Monitoring

### ML/Data Engineer

- DVC Pipelines entwickeln
- Model Versionierung
- Dataset Management
- Experiment Tracking

### DevOps Engineer

- GitHub Actions Workflows
- Remote Storage Management
- Backup-Strategien
- Deployment Automation

---

## 8. Dokumentation & Ressourcen

### Interne Dokumentation

- `BRANCHING_STRATEGY.md` - Detaillierter Branching Guide
- `CODE_STANDARDS.md` - TypeScript/React Best Practices
- `REVIEW_CHECKLIST.md` - Ausführliche Review Guidelines
- `DVC_GUIDE.md` - DVC Workflows & Troubleshooting

### Externe Ressourcen

- [Conventional Commits](https://www.conventionalcommits.org/)
- [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/)
- [DVC Documentation](https://dvc.org/doc)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Next.js Best Practices](https://nextjs.org/docs)

---

## 10. Monitoring & Metriken

### Git Metriken

- Pull Request Turnaround Time (Ziel: <24h)
- Code Review Coverage (Ziel: 100%)
- Merge Conflicts Rate (Ziel: <5%)
- Branch Lifetime (Ziel: <1 Woche)

### Code Quality Metriken

- ESLint Violations (Ziel: 0)
- TypeScript Errors (Ziel: 0)
- Code Coverage (Ziel: >80%)
- Bundle Size Trends

### Security Metriken

- Open Security Vulnerabilities (Ziel: 0 Critical/High)
- Mean Time to Remediate (MTTR) (Ziel: <48h für Critical)
- Dependabot PR Response Time (Ziel: <24h)
- Secret Scanning Alerts (Ziel: 0)
- Failed Authentication Attempts
- API Rate Limit Violations

### DVC Metriken

- Model Version Tracking
- Dataset Size Trends
- Pipeline Execution Time
- Storage Usage

---

## 10. Notfallprozeduren

### Git Emergencies

```bash
# Versehentlicher Commit auf main
git reset --soft HEAD^
git stash
git checkout -b feature/my-fix
git stash pop

# Merge Conflict Resolution
git checkout --ours path/to/file  # Unsere Version
git checkout --theirs path/to/file  # Ihre Version

# Verloren gegangener Branch
git reflog
git checkout -b recovered-branch <commit-hash>
```

### DVC Emergencies

```bash
# Korrupte .dvc Files
dvc checkout --relink

# Remote Storage Probleme
dvc remote list
dvc remote modify storage url <new-url>

# Versehentlich gepushte große Files
dvc remove data/large-file.pkl.dvc
git rm data/large-file.pkl.dvc
git commit -m "fix: Remove accidentally tracked large file"
```