# Team Git Branching Strategy

## 1. Branch Naming Convention

Use clear, consistent prefixes to indicate purpose. Keep names short and hyphen-separated.

- `feature/`: New functionality or user-facing features.
  - Example: `feature/login-oauth`
- `bugfix/`: Fixes for non-urgent bugs found during development or testing.
  - Example: `bugfix/null-pointer-in-checkout`
- `hotfix/`: Emergency fixes that must be applied to production immediately.
  - Example: `hotfix/urgent-payment-fix`
- `release/`: Prepare a release branch for final testing and tagging.
  - Example: `release/v1.2.0`
- `chore/`: Non-functional changes such as dependency updates or refactors.
  - Example: `chore/update-deps-2026-06`

## 2. Protected Branches

Protect the `main` branch with the following rules:

- Require pull request: All changes must go through a PR to `main`.
  - Why: Ensures changes are visible, auditable, and linked to discussion or issue tracking.
- 2 approvals: At least two reviewers must approve the PR before merging.
  - Why: Provides peer review, catches logic and design issues, and spreads knowledge.
- CI checks must pass: Automated tests and linters must succeed before merge.
  - Why: Prevents regressions, maintains code quality, and ensures the build remains green.
- No direct pushes: Disable direct pushes to `main` for all contributors.
  - Why: Enforces the PR-based workflow and prevents accidental or unreviewed changes.

These protections increase stability, traceability, and team collaboration.

## 3. Branch Lifecycle

Standard lifecycle for topic branches:

1. create → 2. work → 3. commit → 4. PR → 5. review → 6. merge → 7. delete

Guidelines:
- Create a branch from `main` for each task or issue.
- Keep commits focused and well-described; use conventional commit messages where possible.
- Open a PR when the work is functionally complete and tests pass locally.
- After merging, delete the branch to avoid clutter.

Max branch age: 14 days.

Why short branches: Long-lived branches diverge from `main`, increasing merge conflict risk, making reviews harder, and delaying integration of other teams' work. Short-lived branches keep feedback loops fast and reduce integration pain.

## 4. Sync Policy

Developers must sync their feature branches with `main` every 1–2 days to minimize drift.

Common commands:

```sh
git fetch origin
git merge origin/main

# or, to keep a linear history:
git fetch origin
git rebase origin/main
```

Why this helps: Frequent syncing keeps branches up-to-date with the latest changes on `main`, exposes integration issues early, and reduces the scope and frequency of merge conflicts at merge time.

---

This document defines the team's branching strategy for GitHub assignments and production workflows. Follow these rules to keep the repository stable, reviewable, and easy to collaborate on.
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
