# Workflow Charter

## Validation Gates

All Pull Requests must pass the following validation gates before merging into main.

### Gate 1: Build Validation

**Checks:** Project builds successfully without compilation or dependency errors.

**Failure Meaning:** The code cannot be merged because the application is not in a deployable state.

**Workflow Location:** `.github/workflows/build.yml`

---

### Gate 2: Automated Tests

**Checks:** Unit tests and integration tests execute successfully.

**Failure Meaning:** The change may introduce regressions or broken functionality.

**Workflow Location:** `.github/workflows/test.yml`

---

### Gate 3: Linting and Code Quality

**Checks:** Source code follows project coding standards and linting rules.

**Failure Meaning:** The code does not meet maintainability and quality requirements.

**Workflow Location:** `.github/workflows/lint.yml`

---

### Gate 4: Pull Request Review Approval

**Checks:** At least two reviewers approve the Pull Request.

**Failure Meaning:** The change lacks sufficient peer review and cannot be merged.

**Workflow Location:** Branch protection rules on main.

---

### Gate 5: Security and Dependency Scan

**Checks:** Dependency vulnerabilities and basic security checks.

**Failure Meaning:** The change introduces known security risks.

**Workflow Location:** `.github/workflows/security.yml`

---

### Non-Negotiable Rule

Validation gates may never be bypassed due to release pressure, deadlines, customer requests, or management urgency. Failed gates must be fixed before merge approval is granted.

---

## Release Practices

### Versioning Format

The project follows Semantic Versioning:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
v1.4.2
```

### Creating a Release Tag

Command:

```bash
git tag -a v1.4.2 -m "Release version 1.4.2"
git push origin v1.4.2
```

### Release Checklist

Before creating a release tag:

* All validation gates pass
* No critical bugs remain open
* Required reviews are completed
* Documentation is updated
* Main branch is stable and deployable
* Release notes are prepared

### Hotfix Releases

Critical production issues must be addressed through a dedicated hotfix branch.

Example:

```bash
git checkout -b hotfix/payment-outage
```

After validation and approval, merge the hotfix into main and create a new patch release tag.

---

## Rollback Readiness

### Method 1: Git Revert

**When Used:**

A bad commit exists on a shared branch but the overall release remains healthy.

**First Command:**

```bash
git revert <commit-hash>
```

This creates a new commit that safely reverses the problematic change.

---

### Method 2: Redeploy Previous Release Tag

**When Used:**

A release causes widespread failures in production.

**First Command:**

```bash
git checkout <previous-stable-tag>
```

Example:

```bash
git checkout v1.4.1
```

The previously verified release is redeployed while investigation occurs on the failed release.
