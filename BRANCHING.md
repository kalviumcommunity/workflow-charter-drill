# Branching Strategy

## Branch Naming Convention

- `feature/`: a user-facing or product capability, for example `feature/payment-retry`.
- `bugfix/`: a reproducible correction that is not currently blocking production, for example `bugfix/token-validation`.
- `hotfix/`: an urgent production correction, for example `hotfix/payment-double-charge`.
- `release/`: a stabilization branch for a release candidate, for example `release/1.2.0`.
- `chore/`: repository, tooling, or dependency maintenance, for example `chore/update-node-version`.

## Protected Branches

| Branch | Required settings | Why |
| --- | --- | --- |
| `main` | Require a pull request; require at least one approving review, including code-owner approval where applicable; require all configured status checks; require branches to be up to date; dismiss stale approvals; prohibit force pushes and direct pushes; prohibit branch deletion | `main` is the deployable source of truth, so these settings prevent unreviewed and failing changes while preserving a history that can be released or reverted safely |
| `release/*` | Require a pull request; require code-owner approval; require all configured status checks; prohibit force pushes and direct pushes; prohibit branch deletion | Release candidates contain deployable stabilization work, so immutable history and passing checks protect the exact code that may receive a tag |

## Branch Lifecycle

1. Create the branch from the latest `main`, using the required prefix.
2. Make small commits with Conventional Commit subjects, and push early so work is visible.
3. Open a pull request as soon as the change is ready for feedback; keep it synchronized with `main`.
4. Complete all validation gates, resolve comments and conflicts, and obtain the required approvals.
5. Merge through GitHub only after the branch is current, green, and approved.
6. Delete the source branch after merge. A feature branch must not remain open longer than five business days; split larger work into smaller reviewable PRs or merge feature flags rather than keeping stale branches open.

## Sync Policy

Developers must sync their working branch with `main` at least once per business day and again immediately before opening or updating a PR:

```bash
git fetch origin
git rebase origin/main
git push --force-with-lease
```
