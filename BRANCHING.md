# Branching Strategy

The repository uses a protected `main` branch and short-lived topic branches. All changes reach `main` through a pull request.

## Branch Naming

Use lowercase names with a required prefix and a short hyphenated description:

| Prefix | Use | Example |
| --- | --- | --- |
| `feature/` | New user-facing behavior | `feature/add-order-status` |
| `bugfix/` | A non-urgent defect fix | `bugfix/handle-empty-token` |
| `hotfix/` | A production issue requiring immediate repair | `hotfix/payment-timeout` |
| `release/` | Release preparation and final verification | `release/1.1.0` |
| `chore/` | Maintenance, tooling, or documentation | `chore/update-ci-action` |

Do not use personal, temporary, or ambiguous names such as `johns-stuff` or `wip-final`.

## Protected Branches

`main` is protected. Its settings must require pull requests, at least one approving review from a code owner, passing required CI status checks, an up-to-date branch before merge, and conversation resolution. Force pushes and branch deletion are disabled, and direct pushes are not allowed.

These settings preserve a review record, prevent known-failing code from landing, ensure the review covers the latest commit, and keep the stable branch recoverable. `release/*` branches are also protected from force pushes while a release is being verified; they still merge through a pull request and are deleted after the release is tagged.

## Branch Lifecycle

1. Start from the latest `main` and create a correctly prefixed branch.
2. Make small, focused commits using Conventional Commit prefixes, then push the branch.
3. Open a pull request early, complete the PR template, and request the applicable code owners.
4. Keep the branch current, respond to review, and wait for every required gate to pass.
5. Squash-merge after approval and a clean, up-to-date CI result. The merge commits to `main` must be deployable.
6. Delete the remote and local topic branches after merge. Keep a release branch only until its tag and release notes are published.

Feature, bugfix, and chore branches should be merged or closed within 14 calendar days. A longer-lived branch requires an explicit issue comment explaining the reason and a weekly rebase or update.

## Sync Policy

Developers must sync with `main` at the start of each workday, before opening a pull request, and immediately before requesting final review. From the topic branch, run:

```bash
git fetch origin
git rebase origin/main
```

Resolve conflicts locally, rerun the relevant checks, and push the rebased branch before merging. Never merge stale work into `main`.
