## Validation Gates

The following automated validation gates must pass before any pull request can be merged into `main`. These gates protect the stability of the main branch and provide a consistent minimum standard for every change.

| Gate | What It Checks | Failure Means for the Merge | Workflow File |
|---|---|---|---|
| **Build Check** | Confirms that the application builds successfully without compilation or build errors. | The PR cannot be merged until the build passes. | `.github/workflows/build.yml` |
| **Test Check** | Runs the automated test suite and verifies that all required tests pass. | The PR cannot be merged while any required test is failing. | `.github/workflows/test.yml` |
| **Lint Check** | Checks the code for formatting problems, style violations, and common code-quality issues. | The PR cannot be merged until the reported issues are fixed. | `.github/workflows/lint.yml` |
| **Security Check** | Checks dependencies and source code for known security vulnerabilities or unsafe changes. | The PR cannot be merged if a required security check fails. | `.github/workflows/security.yml` |

### Why These Gates Are Required

- **Build Check:** Prevents broken code from reaching `main`.
- **Test Check:** Helps confirm that existing functionality still works after the change.
- **Lint Check:** Keeps the codebase consistent and makes the code easier to review and maintain.
- **Security Check:** Reduces the risk of introducing known vulnerabilities into the project.

### Non-Negotiable Bypass Rule

**Validation gates must never be bypassed because of deadline pressure.** If a required gate fails, the PR must remain unmerged until the failure is resolved or the gate is formally corrected through the repository's normal governance process. A release deadline does not override the validation requirements.


## Release Practices

The team uses **Semantic Versioning (SemVer)** for releases:

`MAJOR.MINOR.PATCH`

- **MAJOR:** Breaking changes.
- **MINOR:** New features that are backward compatible.
- **PATCH:** Bug fixes and small backward-compatible changes.

### Creating a Release

Before creating a release tag, the following checklist must be true:

- [ ] All required pull requests have been reviewed and merged.
- [ ] All required validation gates have passed.
- [ ] `main` is in a stable and releasable state.
- [ ] The release version follows the SemVer format.
- [ ] Required tests have passed.
- [ ] No known blocking bugs remain.
- [ ] Release notes or relevant documentation have been updated.

After the checklist is complete, create an annotated Git tag:

```bash
git tag -a v1.1.0 -m "Release v1.1.0"

## Rollback Readiness

The team relies on two rollback methods, chosen based on the scope and nature of the failure.

### 1. `git revert` — for shared branch problems

**When it applies:**
Use this method when a bad commit has landed on a shared branch (e.g., `main` or a release branch) but has **not yet caused a widespread production failure** — for example, a broken commit merged into `main` that other engineers are now building on top of, or a change that needs to be undone without rewriting shared history.

**First command:**
```
git revert <commit-hash>
```
This creates a new commit that undoes the changes from the specified commit, preserving history and avoiding disruption to collaborators who have already pulled the branch.

---

### 2. Redeployment from a previous tag — for widespread failures

**When it applies:**
Use this method when a deployed release is causing **widespread, production-impacting failures** (e.g., an outage, broad error spikes, or a critical regression affecting users) and the priority is to restore service immediately rather than to fix forward.

**First command:**
```
git checkout <previous-stable-tag>
```
This checks out the last known-good release so it can be redeployed immediately, restoring service while the root cause is investigated separately.