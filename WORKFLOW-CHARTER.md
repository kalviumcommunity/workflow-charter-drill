# Workflow Charter

## Purpose

This charter defines the engineering workflow for developing, reviewing, validating, releasing, and recovering the product.

The goal is to make changes predictable, reviewable, testable, and recoverable while preventing direct or unvalidated changes from breaking `main`.

---

# Development Workflow

All production-bound changes must be developed on a dedicated branch and submitted through a pull request.

Direct commits to `main` are not permitted.

Every pull request must provide:

* A clear description of what changed.
* The reason for the change.
* Testing evidence.
* Relevant screenshots or logs.
* Known risks and dependencies.
* Required code-owner reviews.

---

# Validation Gates

Every pull request targeting `main` must pass all required automated validation gates before it can be merged.

## 1. Build Check

**What it checks:** The application can be installed and built successfully using the repository's configured build process.

**Configuration:** `.github/workflows/ci.yml`

**Failure meaning:** A failed build indicates that the proposed change cannot produce a valid application artifact. The pull request must not be merged until the failure is resolved.

---

## 2. Automated Test Check

**What it checks:** The project's automated tests execute successfully and existing functionality continues to behave as expected.

**Configuration:** `.github/workflows/ci.yml`

**Failure meaning:** A failing test indicates that the change may have introduced a regression or that the expected behavior is no longer satisfied. The pull request must not be merged until the tests pass or the affected test is corrected through an approved change.

---

## 3. Lint and Static Analysis Check

**What it checks:** Source code follows the project's formatting and static-analysis rules and does not contain known code-quality violations.

**Configuration:** `.github/workflows/ci.yml`

**Failure meaning:** A failure indicates that the proposed code does not meet the repository's defined quality standards. The pull request cannot be merged until the issue is resolved.

---

## 4. Dependency and Security Check

**What it checks:** Dependencies and source changes are checked for known security vulnerabilities or unsafe dependency versions.

**Configuration:** `.github/workflows/ci.yml`

**Failure meaning:** A security failure indicates that the change may introduce or retain a known vulnerability. The pull request must remain blocked until the issue is resolved, accepted through the team's documented security process, or the dependency is safely updated.

---

## Non-Negotiable Gate Rule

Validation gates must never be bypassed simply because a deadline is approaching.

If a gate fails near a release deadline, the team must fix the failure, postpone the release, or use the documented emergency hotfix process. Deadline pressure is not a reason to merge unvalidated code.

---

# Release Practices

## Versioning

The project uses **Semantic Versioning**:

```text
MAJOR.MINOR.PATCH
```

Examples:

```text
1.0.0
1.1.0
1.1.1
2.0.0
```

* **MAJOR** is incremented for incompatible changes.
* **MINOR** is incremented for backward-compatible functionality.
* **PATCH** is incremented for backward-compatible bug fixes.

---

## Creating a Release

A release is created from a stable `main` branch after all required validation gates have passed.

The release process is:

1. Confirm that all intended changes have been merged into `main`.
2. Confirm that CI is passing.
3. Confirm that required reviews have been completed.
4. Confirm that known blocking bugs are resolved.
5. Confirm that documentation and release notes are updated.
6. Confirm that database/configuration migrations, if any, have been reviewed.
7. Confirm that the release has been tested in the appropriate environment.
8. Create the version tag.
9. Publish the release using the tagged commit.
10. Verify the deployed version after release.

The Git tag should identify the exact source revision deployed to production.

Example:

```bash
git tag -a v1.2.0 -m "Release v1.2.0"
git push origin v1.2.0
```

---

## Hotfix Releases

A hotfix is used when a production issue requires an urgent correction outside the normal release cycle.

The process is:

1. Create a `hotfix/` branch from the currently deployed production version.
2. Implement the smallest safe correction.
3. Run the required validation checks.
4. Obtain the required emergency review.
5. Merge the hotfix into `main`.
6. Create a new patch version.
7. Tag and deploy the hotfix.
8. Verify the production behavior.
9. Ensure the hotfix is included in the normal development history.

Example:

```bash
git checkout -b hotfix/payment-crash
```

After validation:

```bash
git tag -a v1.2.1 -m "Release v1.2.1 - payment crash hotfix"
git push origin v1.2.1
```

Hotfixes must remain narrowly scoped. Emergency urgency does not remove the requirement for testing and review.

---

# Rollback Readiness

The team uses two rollback methods depending on the scope and nature of the incident.

## 1. `git revert` for Shared Branch Problems

### When it applies

Use `git revert` when a specific change has been merged into a shared branch such as `main` and needs to be safely undone without rewriting shared Git history.

This is appropriate when the problematic commit is identifiable and the repository should preserve the historical record.

### First command

The engineer should first inspect the relevant history:

```bash
git log --oneline
```

After identifying the problematic commit:

```bash
git revert <commit-hash>
```

The resulting revert commit should go through the normal review and validation process before being merged or deployed.

---

## 2. Redeployment from a Previous Tag for Widespread Failures

### When it applies

Use redeployment from a previous release tag when the current production version is broadly broken and reverting individual commits would be too slow or would not reliably restore a known-good state.

The previous production tag provides a known version that has already been released.

### First command

The engineer should first identify the available release tags:

```bash
git tag --sort=-version:refname
```

After identifying the last known-good release, the deployment system should redeploy that tagged version.

For example:

```text
v1.2.0
```

The deployment should use the exact tagged commit rather than rebuilding an uncertain combination of individual commits.

After rollback, the incident must be documented and the failed release investigated before normal development resumes.

---

# Charter Summary

The team will use protected branches, standardized branch names, mandatory pull requests, code ownership, automated validation gates, semantic versioning, controlled releases, and documented rollback procedures.

The most important rule is that `main` must always represent code that has passed the team's required review and validation process.
