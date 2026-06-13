# Workflow Charter: Branching & Release Strategy

This document defines the governance for the `workflow-charter-drill` repository.

## 1. Branching Model: GitHub Flow
- **main**: The only stable branch. Always deployable. Direct pushes are strictly forbidden.
- **feature/**: For new features or non-critical improvements.
- **bugfix/**: For resolving identified bugs.
- **hotfix/**: For critical production issues (branched from `main` and merged back immediately).

## 2. Commit Standards
We follow **Conventional Commits**:
- `feat:` for new features
- `fix:` for bug fixes
- `chore:` for maintenance
- `docs:` for documentation changes

## 3. Pull Request Requirements
- Must use the PR template.
- Requires successful CI/CD pipeline execution.
- Requires at least 1 approval from a member of the `@CODEOWNERS`.
- No merge conflicts allowed.

## 4. Release Process
- Every merge to `main` must be tagged with a semantic version (e.g., `v1.0.0`).
- Releases are automatically generated via GitHub Actions upon tagging.

# Branching Strategy

## Naming Convention

| Prefix | Usage | Example |
|--------|-------|---------|
| `feature/` | New functionality | `feature/42-user-authentication` |
| `bugfix/` | Non-urgent bug repair | `bugfix/87-cart-total-rounding` |
| `hotfix/` | Urgent production fix | `hotfix/critical-payment-null` |
| `release/` | Preparing a version for shipping | `release/v2.4.0` |
| `chore/` | Maintenance with no user impact | `chore/update-node-dependencies` |

## Protected Branches

**Branch: `main`**
- Require pull request before merging: ON
- Required approvals: 2
- Dismiss stale reviews on new commits: ON
- Require status checks to pass: ON
- Restrict direct pushes: ON

**Why these settings:** `main` must always be deployable. Two approvals ensure knowledge transfer; status checks catch automation failures.

## Branch Lifecycle

1. Create branch from `main`
2. Commit work in small, logical chunks
3. Open Pull Request (convert from draft when ready)
4. Pass all validation gates
5. Receive required approvals
6. Merge and **delete the branch immediately**

**Maximum branch age:** 14 days. Branches older than this must sync with `main` every 2 days.

## Sync Policy

Developers must sync their feature branches with `main` at least every 2 days:

```bash
git checkout main
git pull origin main
git checkout feature/your-branch
git merge main