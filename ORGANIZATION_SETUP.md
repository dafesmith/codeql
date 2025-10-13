# CodeQL Organization Setup Guide

This guide will help you set up CodeQL for your organization to perform automated security scanning across all repositories.

## Overview

CodeQL is GitHub's semantic code analysis engine that helps identify security vulnerabilities and code quality issues. This setup provides:

- Automated scanning on push, pull requests, and scheduled runs
- Multi-language support (JavaScript, Python, Java, C#, C++, Go, Ruby, Swift)
- Security and quality query suites
- Customizable configuration

## Quick Start

### 1. Enable GitHub Advanced Security

For GitHub Enterprise:
1. Go to your organization settings
2. Navigate to **Code security and analysis**
3. Enable **GitHub Advanced Security** for all repositories (or specific ones)
4. Enable **CodeQL analysis**

### 2. Apply CodeQL Workflow to Repositories

#### Option A: Individual Repository Setup

Copy the workflow file to each repository:

```bash
# In your target repository
mkdir -p .github/workflows
cp .github/workflows/codeql-org-security.yml .github/workflows/
cp -r .github/codeql .github/
git add .github/
git commit -m "Add CodeQL security analysis"
git push
```

#### Option B: Organization-Wide Default Workflow

1. Create a `.github` repository in your organization
2. Add the workflow files:
   ```
   .github/
   ├── workflow-templates/
   │   ├── codeql-org-security.yml
   │   └── codeql-org-security.properties.json
   └── codeql/
       └── codeql-org-config.yml
   ```

3. Create the properties file:
   ```json
   {
     "name": "CodeQL Security Analysis",
     "description": "Organization-wide CodeQL security scanning",
     "iconName": "shield-check",
     "categories": ["security"]
   }
   ```

### 3. Configure CodeQL Settings

Edit [.github/codeql/codeql-org-config.yml](.github/codeql/codeql-org-config.yml) to customize:

- **Query suites**: `security-and-quality`, `security-extended`, or custom queries
- **Paths to scan**: Include/exclude specific directories
- **Query filters**: Adjust severity thresholds

### 4. Language-Specific Setup

#### Compiled Languages (Java, C#, C++, Go, Swift)

For complex build processes, replace the autobuild step:

```yaml
# Example for Java with Maven
- name: Build Java project
  run: |
    mvn clean install -DskipTests

# Example for C# with dotnet
- name: Build C# project
  run: |
    dotnet restore
    dotnet build --no-restore
```

#### Interpreted Languages (JavaScript, Python, Ruby)

No build steps required. CodeQL will analyze source code directly.

## Workflow Configuration

### Basic Workflow Structure

```yaml
name: "CodeQL Security Analysis"

on:
  push:
    branches: [ "main", "master", "develop" ]
  pull_request:
    branches: [ "main", "master", "develop" ]
  schedule:
    - cron: '0 2 * * 1'  # Weekly scan

jobs:
  analyze:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
      contents: read

    strategy:
      matrix:
        language: [ 'javascript', 'python', 'java' ]

    steps:
    - uses: actions/checkout@v4
    - uses: github/codeql-action/init@v3
      with:
        languages: ${{ matrix.language }}
        queries: security-and-quality
    - uses: github/codeql-action/autobuild@v3
    - uses: github/codeql-action/analyze@v3
```

## Customization Options

### 1. Custom Queries

Create custom CodeQL queries for organization-specific issues:

```yaml
queries:
  - uses: security-and-quality
  - uses: ./custom-queries/*.ql
```

### 2. Multiple Query Suites

```yaml
queries:
  - uses: security-and-quality
  - uses: security-extended
  - uses: codeql/javascript-queries:experimental
```

### 3. Path Filtering

```yaml
paths:
  - 'src/**'
  - 'lib/**'

paths-ignore:
  - '**/test/**'
  - '**/vendor/**'
```

### 4. Query Filters

```yaml
query-filters:
  - exclude:
      problem.severity: recommendation
  - include:
      tags contain: security
```

## Repository Protection Rules

### Require CodeQL to Pass

1. Go to repository **Settings** → **Branches**
2. Add branch protection rule for `main`
3. Enable **Require status checks to pass**
4. Select **CodeQL** checks

## Monitoring and Results

### View Security Alerts

1. Go to repository **Security** tab
2. Click **Code scanning alerts**
3. Review, dismiss, or fix issues

### API Access

Query alerts programmatically:

```bash
gh api /repos/{owner}/{repo}/code-scanning/alerts
```

## Best Practices

1. **Run on Pull Requests**: Catch issues before merging
2. **Schedule Regular Scans**: Weekly scans for drift detection
3. **Review Alerts Promptly**: Triage and address findings quickly
4. **Customize for Your Stack**: Only enable languages you use
5. **Tune False Positives**: Use path filters and query suppressions
6. **Document Suppressions**: Add comments explaining dismissals

## Troubleshooting

### Build Failures

If autobuild fails, replace with manual build steps:

```yaml
- name: Manual build
  run: |
    npm install
    npm run build
```

### Out of Memory

Increase resources or split analysis:

```yaml
timeout-minutes: 360
runs-on: ubuntu-latest-8-cores
```

### Language Detection Issues

Explicitly specify languages:

```yaml
- uses: github/codeql-action/init@v3
  with:
    languages: javascript,python
```

## Advanced Features

### Database Upload

Upload CodeQL database for offline analysis:

```yaml
- uses: github/codeql-action/analyze@v3
  with:
    upload: true
    upload-database: true
```

### Custom Steps Between Init and Analyze

```yaml
- uses: github/codeql-action/init@v3
- name: Custom dependency installation
  run: ./setup-dependencies.sh
- uses: github/codeql-action/analyze@v3
```

## Resources

- [CodeQL Documentation](https://codeql.github.com/docs/)
- [CodeQL Query Library](https://github.com/github/codeql)
- [GitHub Advanced Security](https://docs.github.com/en/code-security)
- [CodeQL CLI](https://docs.github.com/en/code-security/codeql-cli)

## Support

For organization-specific questions:
- Contact your GitHub account manager
- Open an issue in your `.github` repository
- Review [GitHub Community Discussions](https://github.com/orgs/community/discussions/categories/code-security)

---

**Next Steps:**
1. Review and customize [.github/workflows/codeql-org-security.yml](.github/workflows/codeql-org-security.yml)
2. Update [.github/codeql/codeql-org-config.yml](.github/codeql/codeql-org-config.yml) for your needs
3. Test on a pilot repository first
4. Roll out to all repositories
5. Set up alert monitoring and response process
