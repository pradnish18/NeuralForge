# NeuralForge Security Guidelines

## Critical: Never Commit Secrets

This document outlines how to prevent secrets from being committed to the repository and how to handle them securely.

---

## 1. What Are Secrets?

Secrets include ANY of the following:
- API Keys (OpenAI, SendGrid, etc.)
- Database passwords
- JWT secrets
- OAuth tokens
- Private encryption keys
- AWS credentials
- Google API keys
- Personal information
- Authentication tokens

**If you can use it to access a service, it's a SECRET.**

---

## 2. Files That MUST NEVER Be Committed

```
❌ .env
❌ .env.local
❌ .env.production
❌ .env.development
❌ docker/.env
❌ docker/.env.prod
❌ server/.env.production
❌ frontend/.env
❌ credentials.json
❌ secrets.json
❌ private.pem
❌ *.key
❌ *.pem
```

**All of these are in `.gitignore` - Git will refuse to commit them.**

---

## 3. Proper Secret Management

### Local Development

```bash
# ✅ CORRECT: Create .env.local (never committed)
cat > server/.env.local << 'EOF'
JWT_SECRET=my-local-dev-secret
SENDGRID_API_KEY=SG.local-test-key
OPENAI_KEY=sk-local-test-key
EOF

# ✅ CORRECT: Load from .env.local in development
npm run dev  # Automatically loads .env.local via dotenv

# ❌ WRONG: Hardcoding secrets in code
const API_KEY = "sk-actual-key-here";  // DON'T DO THIS
```

### Production Deployment

```bash
# ✅ CORRECT: Use Docker secrets or environment variables
docker run -e JWT_SECRET=production-secret-from-vault ...

# ✅ CORRECT: Use Kubernetes secrets
kubectl create secret generic neuralforge-secrets \
  --from-literal=jwt-secret=xxx \
  --from-literal=sendgrid-key=xxx

# ✅ CORRECT: Use GitHub Secrets (for CI/CD)
# In Actions: ${{ secrets.SENDGRID_API_KEY }}

# ❌ WRONG: Storing secrets in .env files in production
# ❌ WRONG: Committing .env.production to repo
```

---

## 4. GitHub Secret Scanning

### What to do if a secret is exposed

#### Step 1: Revoke immediately
```bash
# For SendGrid
# Go to: https://app.sendgrid.com/settings/api_keys
# Delete the exposed key
# Generate a new one

# For OpenAI
# Go to: https://platform.openai.com/api-keys
# Delete the exposed key
# Generate a new one
```

#### Step 2: Remove from git history

```bash
# Option A: Use git filter-repo (RECOMMENDED)
pip install git-filter-repo

git filter-repo --invert-paths --path .env
git filter-repo --invert-paths --path docker/.env.prod

# Force push to remove from remote
git push origin master --force-with-lease --all

# Option B: Use BFG Repo-Cleaner
bfg --delete-files .env
bfg --delete-files "*.pem"

git reflog expire --expire=now --all
git gc --aggressive --prune=now
git push origin master --force

# Option C: Rotate the exposed secret in your vault
# (Best if history cannot be rewritten)
```

#### Step 3: Update all references

```bash
# Update in production vault/secrets manager
# Update in CI/CD pipeline secrets
# Update in Kubernetes secrets
# Notify team to update local .env files
```

---

## 5. Pre-commit Hooks

### Prevent accidental commits

```bash
# Create .git/hooks/pre-commit
#!/bin/bash

# Check for files that should never be committed
FORBIDDEN_FILES=".env .env.local .env.production credentials.json secrets.json"

for file in $FORBIDDEN_FILES; do
    if git diff --cached --name-only | grep -q "^$file$"; then
        echo "❌ ERROR: Attempting to commit $file"
        echo "This file contains secrets and should never be committed!"
        exit 1
    fi
done

# Check for secret patterns
if git diff --cached | grep -iE "(password|api_key|secret|token|credentials)" | head -5; then
    echo "⚠️  WARNING: Possible secrets detected in diff"
    echo "If this is legitimate, force commit with: git commit --no-verify"
    # Uncomment to enforce strictly:
    # exit 1
fi

exit 0
```

### Install pre-commit hook

```bash
chmod +x .git/hooks/pre-commit

# Or use pre-commit framework
pip install pre-commit
pre-commit install
```

### `.pre-commit-config.yaml`

```yaml
repos:
  - repo: https://github.com/Yelp/detect-secrets
    rev: v1.4.0
    hooks:
      - id: detect-secrets
        args: ['--baseline', '.secrets.baseline']

  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.4.0
    hooks:
      - id: detect-private-key
      - id: check-added-large-files
        args: ['--maxkb=1000']
```

---

## 6. Environment Variable Template

### Create `server/.env.example` (SAFE to commit)

```bash
# NEVER put actual values here!
# This is a TEMPLATE for developers

# Server Configuration
SERVER_PORT=3001
NODE_ENV=development

# JWT (Generate with: openssl rand -base64 32)
JWT_SECRET=your-jwt-secret-here-min-32-chars
SIG_KEY=your-sig-key-here-min-32-chars
SIG_SALT=your-sig-salt-here-min-32-chars

# Email Configuration
EMAIL_PROVIDER=sendgrid
SENDGRID_API_KEY=SG.your_actual_key_from_sendgrid
EMAIL_FROM=noreply@neuralforge.dev
EMAIL_FROM_NAME=NeuralForge

# LLM Provider
LLM_PROVIDER=openai
OPEN_AI_KEY=sk-your_actual_key_from_openai
OPEN_MODEL_PREF=gpt-4-turbo

# Vector Database
VECTOR_DB=lancedb

# Database (if using PostgreSQL)
DATABASE_URL=postgresql://user:password@localhost:5432/neuralforge
```

**Never commit actual values to .env.example!**

---

## 7. CI/CD Secret Management

### GitHub Actions Safe Secrets

```yaml
# ✅ CORRECT: Use GitHub Secrets
- name: Deploy
  env:
    SENDGRID_KEY: ${{ secrets.SENDGRID_API_KEY }}
    OPENAI_KEY: ${{ secrets.OPENAI_API_KEY }}
  run: npm run deploy

# ❌ WRONG: Logging secrets
- name: Debug (DON'T DO THIS)
  run: echo "API Key: ${{ secrets.SENDGRID_API_KEY }}"
  # GitHub automatically masks secrets in logs, but still unsafe

# ✅ CORRECT: Pass through build args safely
- name: Build Docker image
  run: |
    docker build \
      --build-arg SENDGRID_KEY=${{ secrets.SENDGRID_API_KEY }} \
      -t neuralforge:latest .
```

### Create GitHub Secrets

```bash
# Via GitHub UI:
# Settings > Secrets and variables > Actions > New repository secret

# Via CLI:
gh secret set SENDGRID_API_KEY --body "SG.xxxxx"
gh secret set OPENAI_API_KEY --body "sk-xxxxx"
gh secret set JWT_SECRET --body "xxxxx"

# List secrets
gh secret list
```

---

## 8. Secret Rotation Schedule

### Monthly Rotation

```bash
#!/bin/bash
# monthly-secret-rotation.sh

# Generate new secrets
NEW_JWT=$(openssl rand -base64 32)
NEW_SIG_KEY=$(openssl rand -base64 32)
NEW_SIG_SALT=$(openssl rand -base64 32)

# Update GitHub Secrets
gh secret set JWT_SECRET --body "$NEW_JWT"
gh secret set SIG_KEY --body "$NEW_SIG_KEY"
gh secret set SIG_SALT --body "$NEW_SIG_SALT"

# Trigger redeploy
gh workflow run deploy.yaml

echo "✅ Secrets rotated successfully"
```

---

## 9. Audit Trail

### Monitor exposed secrets

```bash
# Check git log for accidentally committed files
git log --all --full-history -- ".env"
git log --all --full-history -- "*.pem"
git log --all --full-history -- "*.key"

# View git remotes that secrets may have been pushed to
git remote -v

# If exposed:
# 1. Revoke the exposed secret immediately
# 2. Update all references (GitHub, production, etc.)
# 3. Remove from git history (see Section 4)
# 4. Create incident report
```

### GitHub Secret Scanning Alerts

```
GitHub automatically scans for exposed secrets.
If an alert appears:

1. Go to Settings > Security > Secret Scanning
2. Review the exposed secret
3. Click "Alert" to see details
4. Follow Section 4 "Remove from git history"
```

---

## 10. Quick Reference Checklist

### Before every commit

- [ ] Running `git diff` - does it contain any secrets?
- [ ] Running `git status` - are `.env` files showing? (They shouldn't)
- [ ] `.gitignore` contains all secret file patterns
- [ ] `.env.example` has NO actual values

### Before every deployment

- [ ] All secrets are in vault/secrets manager, NOT in code
- [ ] All environment variables are properly set
- [ ] Deployment script doesn't log sensitive values
- [ ] Docker images don't have secrets baked in

### Before every push

- [ ] `git log` doesn't show any .env or .pem files
- [ ] No API keys in commit messages
- [ ] No passwords in comments or strings

---

## 11. Emergency Response

### If you accidentally committed a secret:

```bash
# Step 1: IMMEDIATELY revoke the secret
# (Go to service provider and delete/rotate)

# Step 2: Remove from git history
git filter-repo --invert-paths --path .env

# Step 3: Force push
git push origin master --force-with-lease --all

# Step 4: Notify team
# Post in #security Slack channel

# Step 5: Regenerate all secrets
# Update in vault, GitHub Secrets, production environment

# Step 6: Document incident
# Create GitHub issue with label "security"
```

---

## 12. Resources

- **GitHub Secret Scanning:** https://docs.github.com/en/code-security/secret-scanning
- **git-filter-repo:** https://github.com/newren/git-filter-repo
- **detect-secrets:** https://github.com/Yelp/detect-secrets
- **OWASP Secrets Management:** https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html

---

## Support

**Found a security issue?**

1. **DO NOT** create a public GitHub issue
2. Email: security@neuralforge.dev
3. Use GitHub Security Advisory form
4. For GitHub-related issues: https://github.com/pradnish18/NeuralForge/security/advisories

---

**Last Updated:** 2024  
**Maintained By:** Pradnish Chintada  
**License:** MIT

Remember: **A secret is only secure if it's never exposed.** When in doubt, treat it as a secret.
