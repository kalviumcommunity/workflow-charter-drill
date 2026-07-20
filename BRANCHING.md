# Branching Strategy

**Repository:** `workflow-charter-drill`
**Effective Date:** 2026-07-20
**Owner:** Mahil Mithran

---

## 1. Branch Naming Convention

All branches must follow a `<prefix>/<short-description>` format. The description must use lowercase words separated by hyphens. No spaces, no uppercase, no special characters except hyphens.

| Prefix | Purpose | Example Branch Name |
|--------|---------|---------------------|
| `feature/` | New functionality or enhancement | `feature/add-payment-retry-logic` |
| `bugfix/` | Fixing a non-critical bug reported in staging or development | `bugfix/fix-tax-rounding-error` |
| `hotfix/` | Emergency patch for a defect in production; branched directly from `main` | `hotfix/patch-auth-token-expiry` |
| `release/` | Stabilization branch for a versioned release; branched from `main` | `release/v2.1.0` |
| `chore/` | Non-functional changes: dependency updates, CI config, documentation, tooling | `chore/update-node-to-v20` |

**Rules:**
- Branch names must be lowercase and hyphen-separated.
- The description part must be specific enough to convey intent (e.g., `feature/add-oauth-login`, not `feature/auth`).
- Personal names must not appear in branch names (e.g., `johns-feature` is not acceptable).
- Abbreviations that are not universally understood are prohibited.

---

## 2. Protected Branches

### `main`

`main` is the only permanently protected branch. It must always represent a deployable, stable state of the application.

**Protection settings required:**

| Setting | Value | Reason |
|---------|-------|--------|
| Require pull request before merging | Enabled (minimum 1 approval) | Ensures peer review before any code reaches the stable branch. Prevents the pattern seen with `wip-payments` and `johns-feature` where the author merged their own unreviewed work. |
| Require status checks to pass before merging | Enabled — CI pipeline must pass | Prevents code that breaks the build or tests from entering `main`. The specific checks required are: `build`, `test`, and `lint`. |
| Require branches to be up to date before merging | Enabled | Forces the contributor to sync with `main` before merging, reducing conflict risk. |
| Restrict who can push directly | Enabled — only repository admins | Eliminates the hotfix-on-main pattern seen with commit `6e9a3f2`. All changes must arrive via PR. |
| Do not allow bypassing the above settings | Enabled | Admins and maintainers cannot skip review under deadline pressure. No exceptions. |
| Require conversation resolution before merging | Enabled | All review comments must be addressed and marked resolved before the PR can merge. |

**Why these specific settings:** The audit found that `wip-payments` (a work-in-progress branch) was merged by the same author who created it, with no review and no CI gate. The protection settings above directly close each of those three gaps: peer review, automated validation, and author-cannot-self-merge.

---

## 3. Branch Lifecycle

### Step-by-Step Process

1. **Create the branch** from the latest `main`:
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feature/your-feature-name
   ```

2. **Develop in small, focused commits** using Conventional Commit messages (see commit standards below). Push early and often to the remote to avoid losing work and to enable collaboration:
   ```bash
   git push -u origin feature/your-feature-name
   ```

3. **Sync with `main` regularly** (see Section 4 — Sync Policy) to avoid long-running divergence.

4. **Open a Pull Request (PR)** when the feature is ready for review:
   - Target branch: `main`
   - Fill out the PR template completely (`.github/PULL_REQUEST_TEMPLATE.md`).
   - Assign at least one reviewer.
   - Ensure all CI checks pass before requesting review.

5. **Address review feedback** by pushing additional commits to the same branch. Do not force-push to a branch once a PR is open unless the reviewer explicitly requests a rebase.

6. **Merge** using the **Squash and Merge** strategy for `feature/` and `bugfix/` branches to keep `main` history linear and readable. Use **Merge Commit** only for `release/` branches.

7. **Delete the branch immediately after merge**. GitHub's "Delete branch" button must be clicked after every successful merge. Stale branches create confusion and clutter.

### Maximum Branch Age

| Branch Type | Maximum Age Before Escalation |
|-------------|-------------------------------|
| `feature/` | **14 days** from creation. After 14 days without a merged PR, the author must either open a draft PR to show progress or close the branch. Branches older than 21 days with no open PR will be deleted by the repository maintainer. |
| `bugfix/` | **7 days** — bugs should be fixed and merged quickly. |
| `hotfix/` | **24 hours** — hotfixes must be merged, tagged, and deleted within one day of creation. |
| `release/` | **5 days** — stabilization window only. No new features. |
| `chore/` | **7 days** — maintenance tasks should not linger. |

---

## 4. Sync Policy

### Frequency

Developers must sync their feature branch with `main` **at minimum once every two working days**. For branches older than one week or approaching the maximum age limit, syncing is required **daily**.

### Command

The required method for syncing is **rebase**, not merge. Rebasing keeps the branch history linear and avoids introducing unnecessary merge commits into the feature branch:

```bash
git checkout main
git pull origin main
git checkout feature/your-feature-name
git rebase main
```

If conflicts arise during rebase, resolve them per file, then continue:

```bash
git add <resolved-file>
git rebase --continue
```

After rebasing, force-push the updated branch (this is the only acceptable use of force-push):

```bash
git push --force-with-lease origin feature/your-feature-name
```

> **Note:** `--force-with-lease` is required instead of `--force`. It prevents overwriting remote commits that were pushed by a collaborator since your last fetch, making force-pushes safer in collaborative branches.

### Why Rebase, Not Merge

Merging `main` into a feature branch creates an extra merge commit every time a sync occurs. Over 14 days with multiple syncs, this produces a cluttered, non-linear history that makes `git log` and `git bisect` difficult to use. Rebasing keeps the feature branch appearing as if it was created today from the latest `main`, which is easier to review and reason about.

---

## 5. Commit Message Standards (Conventional Commits)

All commits must follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>(<optional scope>): <short description>

[optional body]

[optional footer]
```

**Allowed types:**

| Type | Use For |
|------|---------|
| `feat` | A new feature |
| `fix` | A bug fix |
| `chore` | Maintenance, dependency updates, tooling |
| `docs` | Documentation-only changes |
| `test` | Adding or updating tests |
| `refactor` | Code restructuring with no behavior change |
| `style` | Formatting, whitespace (no logic change) |
| `ci` | CI/CD configuration changes |

**Good examples:**
- `feat(payments): add retry logic for failed transactions`
- `fix(auth): correct JWT expiry calculation for UTC offset`
- `chore: upgrade express from 4.18.2 to 4.19.0`

**Prohibited commit messages (based on audit findings):**
- Single characters or punctuation only (e.g., `...`, `-`)
- Vague status words (e.g., `done`, `ok now`, `final`, `stuff`, `misc`, `testing`)
- Repeated variants (e.g., `final`, `final final`, `actually last one`)

A pre-commit hook enforcing this convention is configured via `commitlint` and documented in `CONTRIBUTING.md`.
