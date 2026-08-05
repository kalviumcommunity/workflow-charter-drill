# Branching Strategy

**Repository:** workflow-charter-drill  
**Adopted:** 2026-08-05  
**Owner:** Engineering team

This document is the authoritative definition of how branches are created, named, protected, maintained, and removed in this repository. All team members are expected to follow this strategy from the date of adoption. Deviations require a documented exception approved by a code owner.

---

## 1. Branch Naming Convention

Every branch name must follow this format:

```
<prefix>/<short-description>
```

The short description must use lowercase letters and hyphens only — no spaces, no camelCase, no personal names. It must describe the work, not the person doing it.

| Prefix | Purpose | Example Branch Name |
|---|---|---|
| `feature/` | New functionality or user-facing improvement | `feature/add-payment-receipt-email` |
| `bugfix/` | Non-critical bug fix that goes through the normal PR flow | `bugfix/fix-auth-token-expiry-loop` |
| `hotfix/` | Critical production fix that cannot wait for the next release cycle | `hotfix/correct-tax-calculation-rounding` |
| `release/` | Staging branch for a specific version being prepared for production | `release/v1.4.0` |
| `chore/` | Maintenance, dependency updates, CI configuration, or tooling changes | `chore/upgrade-node-to-20` |

**Branches that are not allowed:**
- Personal name branches: `johns-stuff`, `marys-branch`
- Status-label branches: `wip-final`, `wip-payments`, `new-ui`
- Ambiguous branches: `test`, `temp`, `fix`, `misc`

---

## 2. Protected Branches

### `main`

`main` is the single source of truth for production-ready code. Every commit that reaches `main` must be deployable.

**Required protection settings:**

| Setting | Value | Reason |
|---|---|---|
| Require a pull request before merging | ✅ Enabled | No direct pushes. All changes require peer review. |
| Required approvals | 1 minimum | At least one team member other than the author must approve. |
| Dismiss stale reviews when new commits are pushed | ✅ Enabled | A new commit invalidates prior approval; reviewer must re-approve. |
| Require status checks to pass before merging | ✅ Enabled | All CI gates (lint, test, build) must be green before merge is allowed. |
| Require branches to be up to date before merging | ✅ Enabled | The branch must be synced with `main` to prevent integration surprises. |
| Restrict who can push to matching branches | ✅ Enabled | Only repository administrators may push directly (emergency only). |
| Allow force pushes | ❌ Disabled | Force pushing rewrites shared history and breaks teammates' local copies. |
| Allow deletions | ❌ Disabled | `main` cannot be deleted. |

**Why these settings:** The audit identified direct pushes to `main` with messages like `fix`, `update`, and `...` that bypassed review entirely. Without required status checks, a CI pipeline that passes with no test step (as documented in the audit) provides false confidence. These protection settings eliminate both problems structurally — not by relying on team discipline.

---

## 3. Branch Lifecycle

Every branch has a defined beginning and a defined end. Branches that have no defined end become liabilities.

### Step-by-step lifecycle

**Step 1 — Create the branch from `main`**  
Always branch from the latest `main`, never from another feature branch.
```bash
git checkout main
git pull origin main
git checkout -b feature/your-feature-name
```

**Step 2 — Work in small, meaningful commits**  
Follow the Conventional Commits format defined in the [Commit Standards](#commit-standards) section. Commit frequently enough that each commit is reversible.

**Step 3 — Sync with `main` before opening a PR**  
Before opening a PR, rebase or merge `main` into your branch to ensure your changes apply cleanly to the latest state.
```bash
git fetch origin
git rebase origin/main
```

**Step 4 — Open a Pull Request**  
Use the PR template located at `.github/PULL_REQUEST_TEMPLATE.md`. Every section of the template is required. A PR opened with placeholder text ("TODO") will not be approved.

**Step 5 — Address review comments**  
Push additional commits to the same branch. Do not force-push to a branch that has already been reviewed unless you have explicitly discussed it with the reviewer.

**Step 6 — Merge after approval and green CI**  
Use **Squash and Merge** for `feature/` and `bugfix/` branches to keep `main`'s history linear and readable. Use **Merge Commit** for `release/` and `hotfix/` branches to preserve the full release history.

**Step 7 — Delete the branch after merge**  
The branch must be deleted from the remote immediately after merge. GitHub will offer this automatically on the PR page. There is no reason to keep a merged branch alive on the remote.

### Maximum branch age

| Branch Type | Maximum Age |
|---|---|
| `feature/` | 2 weeks from creation date |
| `bugfix/` | 1 week from creation date |
| `hotfix/` | 24 hours from creation date |
| `release/` | 3 days from creation date |
| `chore/` | 2 weeks from creation date |

A branch that exceeds its maximum age without being merged must either be closed (with a comment explaining why) or its PR must be escalated to the team for a decision. Abandoned branches are deleted without ceremony after 30 days.

---

## 4. Sync Policy

**Rule:** Every developer must sync their working branch with `main` at least once per day on any day they are actively working on that branch.

**Command to sync (rebase — preferred):**
```bash
git fetch origin
git rebase origin/main
```

Rebase is preferred over merge for day-to-day syncing because it keeps the branch's commit history linear and avoids creating unnecessary merge commits that clutter the log.

**Command to sync (merge — acceptable for complex histories):**
```bash
git fetch origin
git merge origin/main
```

**When a sync reveals conflicts:** Resolve conflicts immediately. Do not leave a branch in a conflicted state. If the conflict is large enough that it cannot be resolved within an hour, open a discussion with the team before proceeding. Conflicts that require significant rework should be escalated before the branch reaches PR stage — not discovered during code review.

**Why this matters:** The audit identified a merge (`8e46283`) that required conflict resolution at merge time because two branches — `wip-payments` and `johns-feature` — had diverged significantly from each other and from `main`. Daily syncing would have surfaced those conflicts incrementally and made them trivial to resolve.

---

## Commit Standards

All commits on all branches must follow [Conventional Commits v1.0.0](https://www.conventionalcommits.org/).

| Type | When to Use | Example |
|---|---|---|
| `feat:` | New feature visible to the user | `feat: add payment receipt email on checkout` |
| `fix:` | Bug fix | `fix: correct tax rounding on international orders` |
| `chore:` | Maintenance, tooling, dependency update | `chore: upgrade eslint to v9` |
| `docs:` | Documentation-only change | `docs: update BRANCHING.md with sync policy` |
| `test:` | Adding or modifying tests | `test: add unit tests for duplicate payment check` |
| `refactor:` | Code restructuring with no behavior change | `refactor: extract payment validation to separate module` |
| `ci:` | CI/CD configuration change | `ci: add lint gate to PR workflow` |

**Commit messages that are not allowed:** `fix`, `update`, `changes`, `stuff`, `misc`, `...`, `wip`, `ok now`, `try this`, `final`, `final final`.

The subject line must complete this sentence: *"If applied, this commit will ___."*
