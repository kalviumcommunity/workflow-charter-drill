# Workflow Charter

**Repository:** `workflow-charter-drill`
**Effective Date:** 2026-07-20
**Owner:** Mahil Mithran
**Version:** 1.0.0

---

> This charter defines the non-negotiable rules that govern how code moves from a developer's machine to the production branch in this repository. All contributors — regardless of seniority — must follow these rules. The charter exists because the audit of this repository (`AUDIT.md`) found that unreviewed WIP branches, untested hotfixes, missing version tags, and broken CI gates had all entered `main` without detection. This document is the corrective framework.

---

## Validation Gates

A **validation gate** is an automated check that must pass before any pull request is allowed to merge into `main`. Gates are enforced via GitHub's **required status checks** feature. If any gate fails, the "Merge" button is blocked — GitHub will not allow the merge to proceed, regardless of review approvals.

> **Non-negotiable rule on bypassing gates:**
> **No gate may be bypassed under any circumstances, including deadline pressure, emergency releases, or management instruction.** If a gate fails, the fix is to address the failure — not to disable the gate. Repository administrators who bypass a required status check must document the reason in the incident log within 24 hours and restore the gate immediately after the emergency merge. Habitual bypassing is grounds for removal of admin privileges. A failed gate is a signal, not an obstacle.

---

### Gate 1 — Build and Install

| Field | Detail |
|-------|--------|
| **Gate Name** | `build` |
| **What It Checks** | Runs `npm install` and verifies that all declared dependencies in `package.json` install without error. Also verifies that the application starts without a crash (`npm start`). |
| **What a Failure Means** | The codebase cannot be installed or started. This indicates a broken dependency, a missing `package-lock.json` update, or a syntax error in the application entry point. **The PR cannot merge until `npm install` and `npm start` succeed cleanly in a clean Node.js environment.** |
| **Configuration Location** | `.github/workflows/ci.yml` — job `build`, step `npm install` and `npm start` smoke-check |

---

### Gate 2 — Automated Test Suite

| Field | Detail |
|-------|--------|
| **Gate Name** | `test` |
| **What It Checks** | Runs `npm test` and requires all unit and integration tests to pass with zero failures. Tests must cover, at minimum: `calculateTotal()` in `src/payments.js` (correct tax application, discount handling, edge cases), token validation in `src/auth.js`, and route-level response codes for all endpoints in `src/app.js`. |
| **What a Failure Means** | At least one test is failing. This means the proposed change has introduced a regression or a new feature was submitted without corresponding tests. **The PR cannot merge until all tests pass.** Adding a failing test to the suite and ignoring it is not acceptable — commented-out or skipped tests must be justified in the PR description. |
| **Configuration Location** | `.github/workflows/ci.yml` — job `build`, step `npm test` (to be added to the workflow as the test script is implemented in `package.json`) |

---

### Gate 3 — Linting and Code Style

| Field | Detail |
|-------|--------|
| **Gate Name** | `lint` |
| **What It Checks** | Runs `npm run lint` (ESLint with the project's configured ruleset) to check all `.js` files in `src/` for syntax errors, prohibited patterns (e.g., `console.log` in production code without a logger wrapper, use of `eval`, undeclared variables), and style violations. |
| **What a Failure Means** | The submitted code violates the agreed code style or contains a statically detectable error pattern. Lint errors indicate code that may be harder to maintain, may hide bugs, or may behave unexpectedly. **The PR cannot merge until `npm run lint` exits with code 0.** Disabling ESLint rules inline with `// eslint-disable` requires a comment explaining why the exception is justified. |
| **Configuration Location** | `.github/workflows/ci.yml` — job `build`, step `npm run lint` (requires `eslint` added to `devDependencies` and `.eslintrc.json` created at root) |

---

### Gate 4 — Commit Message Format (Conventional Commits)

| Field | Detail |
|-------|--------|
| **Gate Name** | `commitlint` |
| **What It Checks** | Runs `commitlint` against all commit messages in the PR using the `@commitlint/config-conventional` ruleset. Validates that every commit message follows `<type>(<scope>): <description>` format, that the type is one of the allowed values (`feat`, `fix`, `chore`, `docs`, `test`, `refactor`, `style`, `ci`), and that the description is at least 10 characters and does not use prohibited vague terms. |
| **What a Failure Means** | One or more commits in the PR have non-conforming messages (e.g., `misc`, `...`, `final`). Non-conforming messages make automated changelog generation impossible and make the Git log unusable for bisect and incident triage. **The PR cannot merge until all commit messages conform.** The author must rewrite non-conforming commit messages with `git rebase -i` and force-push. |
| **Configuration Location** | `.github/workflows/ci.yml` — job `lint-commits`, using `wagoid/commitlint-github-action@v5` (to be added) |

---

### Gate 5 — CODEOWNERS Review Approval

| Field | Detail |
|-------|--------|
| **Gate Name** | `codeowners-review` |
| **What It Checks** | GitHub's built-in CODEOWNERS enforcement verifies that at least one designated owner for each changed path has approved the PR. This is not a workflow step — it is enforced by the branch protection rule "Require review from Code Owners." For example, a PR touching `src/payments.js` must have an approval from `@mahilmithranks` before the merge button activates. |
| **What a Failure Means** | The PR has not been reviewed by the person with domain accountability for the changed path. Merging without this review reintroduces the pattern from the audit — where the author of a change was also the merger. **The PR cannot merge until the required CODEOWNER has approved.** |
| **Configuration Location** | `.github/CODEOWNERS` — defines ownership per path. Enforcement is via GitHub repository Settings → Branches → Branch protection rules → "Require review from Code Owners." |

---

## Release Practices

### Versioning Format

All releases must use **Semantic Versioning (SemVer)** in the format `MAJOR.MINOR.PATCH`:

| Segment | When to Increment |
|---------|------------------|
| `MAJOR` | Breaking change — existing API contracts or behaviors are removed or changed incompatibly |
| `MINOR` | New feature added in a backward-compatible manner |
| `PATCH` | Backward-compatible bug fix |

Version numbers are prefixed with `v` in Git tags: `v1.0.0`, `v1.1.0`, `v1.1.1`.

The version in `package.json` must always match the most recent Git tag. The tag is the source of truth; `package.json` version is updated as part of the release commit.

---

### Git Tagging Command

Tags must be **annotated tags**, not lightweight tags. Annotated tags store the tagger's name, date, and a message, making them auditable release artifacts.

**Command:**
```bash
git tag -a v1.2.0 -m "release: v1.2.0 — add payment retry logic and fix auth token expiry"
git push origin v1.2.0
```

**Example tag and message:**
- Tag: `v1.2.0`
- Message: `release: v1.2.0 — add payment retry logic and fix auth token expiry`

The tag message must summarize what changed in the release, not just state the version number. `git tag -a v1.2.0 -m "v1.2.0"` is not acceptable.

---

### Release Checklist

The following must all be true before a release tag is applied to any commit on `main`:

- [ ] All CI gates (`build`, `test`, `lint`, `commitlint`, `codeowners-review`) pass on the commit being tagged
- [ ] `package.json` `"version"` field matches the tag being applied (e.g., `"version": "1.2.0"` for tag `v1.2.0`)
- [ ] `CHANGELOG.md` (or GitHub Release notes) is updated with the changes included in this version
- [ ] No open issues tagged `release-blocker` remain unresolved
- [ ] The commit being tagged is the HEAD of `main`, not a historical commit
- [ ] The annotated tag has been pushed to `origin` (verify with `git ls-remote --tags origin`)
- [ ] At least one team member other than the tagger has confirmed the application starts and passes the smoke check in staging

---

### Hotfix Release Process

A hotfix is an emergency patch to a bug discovered in the production version. It must be isolated from the normal release cycle and must not include any unrelated changes.

**Steps:**

1. **Branch from `main`** at the exact commit that is currently deployed in production:
   ```bash
   git checkout main
   git pull origin main
   git checkout -b hotfix/patch-auth-token-expiry
   ```

2. **Apply the minimal fix.** Only the code needed to address the production bug may be committed. No refactoring, no new features, no dependency upgrades.

3. **Commit with a `fix:` type message:**
   ```bash
   git commit -m "fix(auth): correct JWT expiry comparison to use UTC timestamp"
   ```

4. **Open a PR from `hotfix/<name>` to `main`.** All five validation gates must pass. The PR must have the label `hotfix` and reference the production incident report.

5. **After merge, immediately tag the new `main` HEAD** with a PATCH version bump:
   ```bash
   git checkout main
   git pull origin main
   git tag -a v1.1.1 -m "hotfix: v1.1.1 — fix JWT expiry comparison for UTC timestamps"
   git push origin v1.1.1
   ```

6. **Delete the hotfix branch** after tagging.

7. **Cherry-pick the fix** into any active long-running `release/` branches if they exist, to prevent the bug from reappearing in the next planned release.

---

## Rollback Readiness

When a release introduces a defect, the team must be able to restore the system to a known-good state quickly and safely. Two rollback methods are defined below. The choice of method depends on the scope of the problem.

---

### Method 1 — `git revert` (for problems on shared branches)

**When it applies:** Use `git revert` when:
- A specific commit (or small number of commits) on `main` caused a regression.
- The bad commit has already been pushed and potentially pulled by other team members.
- The fix must preserve the full `main` history (i.e., you cannot rewrite history because others may have based work on it).
- The problem affects one service or module, and the surrounding commits are still valid.

**First command the engineer runs:**
```bash
git revert <bad-commit-hash>
```

This creates a new commit that inverts the changes introduced by `<bad-commit-hash>` without removing it from history. The revert commit is then pushed via PR through normal review flow (or, in a declared emergency, merged by an admin with post-incident documentation).

**Example for reverting the problematic `6e9a3f2` hotfix commit:**
```bash
git revert 6e9a3f29e5f218e7992436a1f276278e0e4283b9
git push origin main  # only after PR approval or emergency admin merge
```

---

### Method 2 — Redeploy from Previous Tag (for widespread failures)

**When it applies:** Use redeployment from a known-good tag when:
- Multiple commits on `main` are suspect and identifying the exact bad commit would take longer than rolling back entirely.
- The production failure is widespread (e.g., all payment transactions failing, authentication broken for all users).
- A clean known-good state exists as a tagged release and reverting to it is faster than surgical fixes.
- The deployment system supports deploying by tag (which it must — see Release Practices above).

**First command the engineer runs:**
```bash
git checkout v1.1.0
```

This checks out the codebase at the `v1.1.0` tag, which is the last known-good release. The engineer then triggers the deployment pipeline pointing at this tag. No commits are reverted or deleted from `main`; the rollback is purely a deployment action.

After stabilizing production on the previous tag, the team investigates the root cause on a `hotfix/` branch and follows the Hotfix Release Process defined above to produce a forward-fix release (e.g., `v1.1.1` or `v1.2.1`).

**Full sequence:**
```bash
# 1. Roll back deployment to last known-good tag
git checkout v1.1.0

# 2. Confirm the version
cat package.json | grep '"version"'

# 3. Redeploy this version via CI/CD or manual deploy command
# (deploy command is infrastructure-specific)

# 4. Notify the team that production is on v1.1.0 and v1.1.1 investigation is in progress
```
