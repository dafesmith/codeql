# CodeQL Deployment Checklist

## ✅ Completed Steps

- [x] Created organization-wide CodeQL workflows
- [x] Configured query suites and path filters
- [x] Added monorepo support
- [x] Created optimized PR check workflow
- [x] Set up Dependabot for auto-updates
- [x] Committed changes locally

## 🔄 In Progress

- [ ] **Push changes to GitHub** (requires `workflow` scope)

  **Action Required:** Authenticate with workflow scope

  ```bash
  # Option A: GitHub CLI
  gh auth login --scopes workflow
  cd /Users/dafesmithofoh/codeql && git push

  # Option B: SSH (if configured)
  git remote set-url origin git@github.com:dafesmith/codeql.git
  git push

  # Option C: Personal Access Token
  # Create token at: https://github.com/settings/tokens/new
  # Required scopes: repo, workflow
  git push https://YOUR_TOKEN@github.com/dafesmith/codeql.git main
  ```

## 📋 Remaining Steps

### 1. Enable GitHub Advanced Security

For your organization (dafesmith):

1. Go to: https://github.com/organizations/dafesmith/settings/security_analysis
2. Under "Code security and analysis"
3. Enable **GitHub Advanced Security** for:
   - [ ] All repositories (recommended)
   - [ ] Specific repositories only

### 2. Enable CodeQL Analysis

Option A: **Organization-wide (Recommended)**

1. In organization settings → Code security and analysis
2. Enable **CodeQL analysis**
3. Configure default setup for all repositories

Option B: **Per Repository**

1. Go to each repository → Settings → Code security and analysis
2. Enable **CodeQL analysis**
3. GitHub will automatically use the workflow from this repo

### 3. Test on a Pilot Repository

Before rolling out to all repos, test on a pilot:

```bash
# Clone a pilot repository
git clone https://github.com/dafesmith/YOUR-PILOT-REPO.git
cd YOUR-PILOT-REPO

# Copy CodeQL configuration
mkdir -p .github/workflows .github/codeql
cp /Users/dafesmithofoh/codeql/.github/workflows/codeql-org-security.yml .github/workflows/
cp /Users/dafesmithofoh/codeql/.github/codeql/codeql-org-config.yml .github/codeql/

# Commit and push
git add .github/
git commit -m "Enable CodeQL security scanning"
git push
```

### 4. Create Organization Workflow Template

Make workflows available to all repos:

1. Create `.github` repository in your organization:
   ```bash
   gh repo create dafesmith/.github --public
   ```

2. Structure:
   ```
   .github/
   ├── workflow-templates/
   │   ├── codeql-org-security.yml
   │   ├── codeql-org-security.properties.json
   │   └── codeql-org-security.svg (optional icon)
   └── codeql/
       └── codeql-org-config.yml
   ```

3. Create properties file:
   ```json
   {
     "name": "CodeQL Security Analysis",
     "description": "Organization-wide CodeQL security scanning",
     "iconName": "shield-check",
     "categories": ["security"]
   }
   ```

### 5. Set Up Branch Protection

For each critical repository:

1. Go to: Settings → Branches → Add rule
2. Branch name pattern: `main`
3. Enable:
   - [x] Require status checks to pass before merging
   - [x] Require branches to be up to date before merging
   - [x] Select: **CodeQL** (all language checks)
4. Save changes

### 6. Configure Alert Notifications

Organization level:

1. Go to: https://github.com/organizations/dafesmith/settings/security_analysis
2. Under "Code scanning"
3. Set notification preferences:
   - [ ] Email notifications for new alerts
   - [ ] Slack/Teams integration (if configured)

### 7. Review Initial Scan Results

After first workflow run:

1. Check: https://github.com/dafesmith/codeql/security/code-scanning
2. Review detected issues
3. Triage alerts:
   - Fix critical/high severity issues
   - Dismiss false positives (with justification)
   - Create issues for medium/low severity items

### 8. Document Response Process

Create `SECURITY_RESPONSE.md`:

```markdown
# Security Alert Response Process

## Triage Timeline
- Critical: 24 hours
- High: 7 days
- Medium: 30 days
- Low: 90 days

## Roles
- Security Team: [@security-team]
- Code Owners: [CODEOWNERS file]

## Workflow
1. Alert received → Assigned to code owner
2. Code owner triages → Fix or dismiss with justification
3. Security team reviews dismissals
4. Track metrics monthly
```

### 9. Rollout to All Repositories

Automated approach using GitHub CLI:

```bash
# List all repositories
gh repo list dafesmith --limit 1000 --json name -q '.[].name' > repos.txt

# For each repository, enable CodeQL
while read repo; do
  echo "Enabling CodeQL for $repo"

  # Clone repo
  gh repo clone dafesmith/$repo temp-$repo
  cd temp-$repo

  # Copy workflows
  mkdir -p .github/workflows .github/codeql
  cp /Users/dafesmithofoh/codeql/.github/workflows/codeql-org-security.yml .github/workflows/
  cp /Users/dafesmithofoh/codeql/.github/codeql/codeql-org-config.yml .github/codeql/

  # Commit and push
  git add .github/
  git commit -m "chore: enable CodeQL security scanning"
  git push

  cd ..
  rm -rf temp-$repo
done < repos.txt
```

### 10. Monitor and Optimize

Weekly tasks:
- [ ] Review new alerts
- [ ] Check workflow success rates
- [ ] Tune false positives
- [ ] Update query suites if needed

Monthly tasks:
- [ ] Review security metrics
- [ ] Update CodeQL action versions
- [ ] Audit dismissed alerts
- [ ] Refine path filters

## 📊 Success Metrics

Track these metrics:

- [ ] % repositories with CodeQL enabled
- [ ] Average time to triage alerts
- [ ] Number of vulnerabilities fixed
- [ ] False positive rate
- [ ] Workflow success rate

## 🔗 Quick Links

- CodeQL Docs: https://codeql.github.com/docs/
- Organization Security: https://github.com/organizations/dafesmith/settings/security_analysis
- Query Library: https://github.com/github/codeql
- Support: https://github.com/contact

## 📞 Need Help?

- Questions? Check [ORGANIZATION_SETUP.md](ORGANIZATION_SETUP.md)
- Issues? Open ticket in `.github` repository
- Urgent? Contact GitHub support

---

**Status:** Configuration committed locally. Ready to push to GitHub.

**Next Action:** Authenticate with `workflow` scope and push changes.
