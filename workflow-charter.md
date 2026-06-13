# Workflow Charter

## Validation Gates

The following automated checks MUST pass before any PR can merge into `main`:

| Gate | What It Checks | Failure Means | Location |
|------|---------------|---------------|----------|
| Linting | Code style, syntax errors, unused variables | PR blocked until fixed | `.github/workflows/pr-validation.yml` |
| Unit Tests | Individual functions behave correctly | PR blocked until tests pass | `.github/workflows/pr-validation.yml` |
| Build Check | Application compiles successfully | PR blocked until build succeeds | `.github/workflows/pr-validation.yml` |
| Security Scan | Known vulnerabilities, secrets leakage | PR blocked; security review required | `.github/workflows/security-scan.yml` |

**The Non-Negotiable Rule:** If ANY validation gate fails, the PR does NOT merge. No exceptions for urgency, seniority, or deadline pressure. Bypassing gates on Friday = production incidents on Monday.

## Required Status Checks Configuration

In GitHub repository settings → Branches → Branch protection rules:
- Mark each gate as a "required status check"
- Enable "Require branches to be up to date before merging"

The gate exists ONLY if the merge button is greyed out when the check fails.

## Release Practices

### Versioning Format
Semantic Versioning: `vMAJOR.MINOR.PATCH`

- **MAJOR:** Breaking change (v1.0.0 → v2.0.0)
- **MINOR:** New feature, backward-compatible (v1.2.0 → v1.3.0)
- **PATCH:** Bug fix, no interface change (v1.2.3 → v1.2.4)

### Tagging Command
```bash
git tag -a v1.3.0 -m "release: v1.3.0 - add bulk discount to checkout"
git push origin v1.3.0