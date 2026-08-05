# Workflow Charter

**Repository:** workflow-charter-drill  
**Version:** 1.0.0  
**Adopted:** 2026-08-05  
**Owner:** Engineering team  
**Status:** Active

This document is the authoritative agreement for how this engineering team ships software. It defines the automated quality gates every PR must pass, the release practices the team follows to version and tag software, and the rollback procedures the team uses when something goes wrong in production. All other process documents (`BRANCHING.md`, `CONTRIBUTING.md`, `.github/CODEOWNERS`, `.github/PULL_REQUEST_TEMPLATE.md`) are subordinate to and consistent with this charter.

---

## Validation Gates

All validation gates are automated checks that run on every pull request targeting `main`. **No PR may be merged unless every gate listed here reports a passing status.** Gate status is visible on the PR page in GitHub under "Checks." A merge button that is green does not mean a gate passed — it means the gates that are configured at that moment passed. Removing or disabling a gate is a charter violation.

The non-negotiable rule on bypassing gates: **Gates are never bypassed under deadline pressure.** A deadline is not a reason to ship unvalidated code — it is a reason to scope the release down to what can be validated. An engineer who merges with a bypassed gate owns any production failure that results, regardless of who applied the pressure. The only person with authority to approve a bypass is a repository administrator, and any bypass must be documented as a GitHub issue within one hour of the merge.

---

### Gate 1 — Lint

| Field | Value |
|---|---|
| **Gate name** | Lint |
| **What it checks** | Static analysis of all JavaScript files in `src/` for code style violations, unused variables, unreachable code, and formatting inconsistencies using ESLint |
| **Failure meaning** | The PR introduces code that does not conform to the team's agreed style rules. A lint failure blocks merge because style debt compounds: a codebase where some files follow rules and others do not becomes impossible to read consistently, and diff noise from reformatting hides real logic changes in code review |
| **Configuration location** | `.github/workflows/ci.yml` under the `lint` job; ESLint rules are defined in `.eslintrc.js` at the repository root |

---

### Gate 2 — Unit Tests

| Field | Value |
|---|---|
| **Gate name** | Unit Tests |
| **What it checks** | Runs all test files matching `**/*.test.js` using the project's test runner (Jest). Validates that individual functions and modules behave as specified in isolation. Coverage threshold: minimum 70% line coverage across `src/` |
| **Failure meaning** | Either an existing test has been broken by the PR's changes (regression), or the coverage threshold has dropped below 70% (new code shipped without test coverage). A test failure blocks merge because it means the PR has verifiably broken or left unvalidated behavior. The audit identified that the current CI pipeline has no test step — this gate corrects that gap directly |
| **Configuration location** | `.github/workflows/ci.yml` under the `test` job; Jest configuration in `package.json` under the `"jest"` key |

---

### Gate 3 — Build Check

| Field | Value |
|---|---|
| **Gate name** | Build Check |
| **What it checks** | Verifies that the application can be installed and started without runtime errors. Runs `npm install` followed by `npm start` with a 10-second health check against `GET /status`. Confirms the application module graph resolves (no missing `require()` targets) and the process does not crash on startup |
| **Failure meaning** | The PR has introduced a broken import, a missing dependency, or a startup-time crash. If this gate fails, the current code on the branch cannot be deployed — merging it to `main` would make `main` undeployable. This gate must pass for any merge to guarantee that `main` stays deployable |
| **Configuration location** | `.github/workflows/ci.yml` under the `build` job |

---

### Gate 4 — PR Description Completeness

| Field | Value |
|---|---|
| **Gate name** | PR Description Completeness |
| **What it checks** | Verifies that the PR description contains all five required section headings from the PR template: `What Changed`, `Why This Change`, `How It Was Tested`, `Screenshot or Log Evidence`, and `Risks and Dependencies`. Uses a GitHub Actions script to parse the PR body and confirm no section is empty or contains only the template placeholder text |
| **Failure meaning** | The PR was opened without completing the template. A PR with missing sections cannot be reviewed effectively — reviewers cannot assess risk, understand test coverage, or determine scope. This gate enforces that process discipline is not optional |
| **Configuration location** | `.github/workflows/ci.yml` under the `pr-description-check` job |

---

### Gate 5 — No Merge Conflicts

| Field | Value |
|---|---|
| **Gate name** | No Merge Conflicts |
| **What it checks** | GitHub's built-in merge conflict detection. Confirms the PR branch is up to date with `main` and can be merged without conflict resolution. This is enforced by the branch protection rule "Require branches to be up to date before merging" |
| **Failure meaning** | The PR branch has diverged from `main` and cannot be cleanly applied. The developer must sync their branch (`git rebase origin/main`) and resolve any conflicts before the merge button is unlocked. A conflicted branch merged without resolution produces undefined behavior in the integration |
| **Configuration location** | GitHub repository branch protection settings for `main` (not a workflow file — this is a platform-enforced rule) |

---

## Release Practices

### Versioning Format

This repository uses **Semantic Versioning 2.0.0** (`MAJOR.MINOR.PATCH`).

| Version Component | When to Increment | Example |
|---|---|---|
| `MAJOR` | Breaking change — existing behavior changes in a way that requires consumers to update their usage | `1.0.0` → `2.0.0` |
| `MINOR` | New feature added in a backward-compatible way | `1.2.0` → `1.3.0` |
| `PATCH` | Bug fix that does not change the API or observable behavior | `1.2.3` → `1.2.4` |

All releases are prefixed with `v`: `v1.0.0`, `v1.3.0`, `v2.0.0`.

There are no pre-release suffixes in the main release cycle. Release candidates are tagged on `release/` branches as `v1.4.0-rc.1` and deleted after the release is confirmed.

---

### Git Tagging Command

After completing the release checklist below, create an annotated tag:

```bash
git tag -a v1.4.0 -m "release: v1.4.0 — add payment receipt email and fix auth token expiry"
git push origin v1.4.0
```

The `-a` flag creates an annotated tag (not a lightweight tag). Annotated tags store the tagger's identity, the date, and the message — making them auditable. Lightweight tags have none of that information and must not be used for releases.

The tag message must follow this format:
```
release: v<version> — <one-line summary of what is in this release>
```

---

### Release Checklist

The following conditions must all be true before a release tag is created. This checklist is the responsibility of the engineer creating the release.

- [ ] All PRs intended for this release have been merged to `main`
- [ ] All CI gates are green on `main` at the commit being tagged
- [ ] `CHANGELOG.md` has been updated with all changes in this release grouped by type (`feat`, `fix`, `chore`)
- [ ] The version number in `package.json` has been updated to match the release tag
- [ ] The release has been smoke-tested in the staging environment (at minimum: create payment, login/logout, check `/status`)
- [ ] No open issues are tagged as release blockers for this version
- [ ] At least one code owner has confirmed the release is ready to tag

Do not create the release tag until all items are checked. A tag is permanent in shared history. An incorrect tag must be handled with a new patch release — deleting and recreating a tag on a shared remote breaks anyone who has already fetched it.

---

### Hotfix Release Process

A hotfix release is used when a critical defect in production cannot wait for the next regular release cycle. The hotfix branch is created from the latest release tag — not from `main` — to ensure no unreleased changes are included in the fix.

**Step 1 — Create a hotfix branch from the affected release tag:**
```bash
git checkout v1.3.0
git checkout -b hotfix/correct-tax-calculation-rounding
```

**Step 2 — Apply the fix with a `fix:` commit:**
```bash
git commit -m "fix: correct rounding error in tax calculation for international orders"
```

**Step 3 — Open a PR from the hotfix branch to `main`:**  
The PR must pass all validation gates. There are no gate exceptions for hotfixes — a hotfix that breaks tests is not a fix.

**Step 4 — After merge, tag the hotfix release:**
```bash
git checkout main
git pull origin main
git tag -a v1.3.1 -m "release: v1.3.1 — hotfix correct tax rounding on international orders"
git push origin v1.3.1
```

**Step 5 — Deploy the tag, not the branch:**  
Production deployments are always from a tag. Deploy `v1.3.1`, confirm the fix is live, and delete the `hotfix/` branch.

---

## Rollback Readiness

A rollback is the recovery action taken when a deployment makes production worse than it was before. The team uses two rollback methods depending on the nature and scope of the failure. The decision of which method to use must be made within five minutes of declaring an incident.

---

### Method 1 — `git revert` (for shared-branch logic problems)

**When it applies:**  
Use `git revert` when a specific commit or merge commit on `main` introduced a defect that needs to be removed from history without disturbing any other changes that came after it. This is appropriate when:
- The defect is isolated to one or two identifiable commits
- Other commits have been pushed to `main` after the bad commit (so you cannot simply reset)
- The problem does not require taking production off the defective tag immediately (the fix can go through a PR)

**First command the engineer runs:**
```bash
git revert <commit-hash> --no-commit
```

The `--no-commit` flag stages the revert without creating a commit immediately, giving the engineer a chance to review what will be reverted before committing. After reviewing:
```bash
git commit -m "revert: revert <original-commit-message> due to <reason>"
git push origin main
```

For reverting a merge commit:
```bash
git revert -m 1 <merge-commit-hash>
```

The `-m 1` flag specifies that the first parent (the `main` branch side) is the mainline to revert to.

---

### Method 2 — Redeploy from a Previous Tag (for widespread failures)

**When it applies:**  
Use redeployment from a previous known-good tag when:
- The current production deployment is causing widespread failures (errors affecting all users or all transactions)
- The defect cannot be quickly isolated to a specific commit (multiple commits are suspect)
- Every minute the bad deployment runs causes measurable harm (data corruption, failed payments, security exposure)
- Speed of recovery is more important than surgical precision

This method takes production back to the exact state of a previous release immediately, without waiting for a PR to be reviewed and merged.

**First command the engineer runs:**
```bash
git checkout v1.3.0
```

This puts the local repository in a detached HEAD state at the last known-good tag. From here, the deployment pipeline is triggered targeting `v1.3.0` — the specifics depend on the deployment system (container registry tag, deployment script parameter, etc.).

After stabilizing production on `v1.3.0`, the root cause investigation and proper fix proceeds as a hotfix release (see [Hotfix Release Process](#hotfix-release-process) above), resulting in `v1.3.1` being deployed once validated.

**Important:** Redeployment from a tag does not remove the bad commits from `main`. After the incident is resolved, follow up with a `git revert` (Method 1) to remove the defective code from `main`'s history so it does not accidentally reach production again in the next release.
