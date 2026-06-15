# Workflow Charter: Branching & Release Strategy

This document defines the branch governance the team will use for the `workflow-charter-drill` repository.

## 1. Branch Naming Convention
The team will use these prefixes consistently:
- `feature/` for new user-visible functionality, for example `feature/42-user-authentication`
- `bugfix/` for non-urgent bug repair, for example `bugfix/87-cart-total-rounding`
- `hotfix/` for urgent production fixes, for example `hotfix/critical-payment-null`
- `release/` for release preparation, for example `release/v2.4.0`
- `chore/` for maintenance tasks with no user-facing behavior change, for example `chore/update-node-dependencies`

## 2. Protected Branches
Protected branches must be:
- `main`: protected at all times because it is the deployable release branch.
- `release/*`: protected during release preparation so that tagging and deployment changes are reviewed before they ship.

Required settings:
- Require pull request before merging
- Require at least two approvals
- Dismiss stale reviews on new commits
- Require status checks to pass before merging
- Require branches to be up to date before merging
- Restrict direct pushes to the branch

These settings were chosen because a production branch must be reviewable, auditable, and release-ready at all times.

## 3. Branch Lifecycle
1. Create the branch from `main`.
2. Keep the branch small and focused; do not leave it open for more than 14 days.
3. Commit frequently with clear messages and open a PR as soon as the first working change exists.
4. Resolve review comments, confirm validation gates pass, and merge only after the branch is up to date.
5. Delete the branch immediately after merge to prevent stale work from accumulating.

## 4. Sync Policy
Developers must sync their branch with `main` at least every two days using:

```bash
git fetch origin
git rebase origin/main
```

If a branch has already diverged significantly, the team may use `git pull --rebase origin main` as the equivalent update command before opening or updating the PR.

## 5. Commit Standards
Use conventional commit prefixes such as `feat:`, `fix:`, `docs:`, `chore:`, and `refactor:` so the history remains understandable during incidents and release reviews.
