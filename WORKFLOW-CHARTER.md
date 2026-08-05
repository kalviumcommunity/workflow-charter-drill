# Workflow Charter

## Purpose

This charter defines the engineering workflow required for contributing to, validating, releasing, and recovering the `workflow-charter-drill` application.

The goal is to keep `main` stable, make repository history understandable, prevent unreviewed changes from reaching production, and ensure the team can release and roll back software predictably.

All contributors are expected to follow this charter.

# Validation Gates

Every pull request targeting `main` must pass the required automated validation gates before it can be merged.

The required gates will be configured in:

`.github/workflows/ci.yml`

The repository may initially require additional CI configuration to implement these gates, but the following checks define the required engineering standard.

## Gate 1: Application Validation

**What it checks:** Verifies that the Node.js application can install its dependencies and start or load successfully without immediate application errors.

**Failure meaning:** A failure indicates that the proposed change may prevent the application from running correctly. The pull request must not merge.

## Gate 2: Automated Tests

**What it checks:** Runs the project's automated unit and integration test suite to verify existing and newly introduced behavior.

**Failure meaning:** A failed test indicates that expected application behavior has been broken or the proposed implementation does not satisfy its tests. The pull request must not merge.

The repository must introduce and maintain an appropriate automated test command as the test suite is established.

## Gate 3: Lint and Code Quality

**What it checks:** Runs the project's configured JavaScript linting rules to detect syntax problems, unsafe patterns, and violations of agreed code-quality standards.

**Failure meaning:** A lint failure indicates that the change does not meet the repository's code-quality requirements. The pull request must not merge until the issues are resolved.

## Gate 4: Dependency Security Audit

**What it checks:** Scans installed Node.js dependencies for known security vulnerabilities using the project's approved dependency security tooling.

**Failure meaning:** A failure indicates that the change introduces or retains a vulnerability above the team's accepted severity threshold. The issue must be reviewed and resolved according to the security policy before merge.

## Gate 5: Pull Request Review

**What it checks:** Ensures that the pull request has the required approval and CODEOWNER review when protected paths are modified.

**Failure meaning:** A pull request without the required review is not authorized to merge into `main`.

## Non-Negotiable Gate Policy

Required validation gates must never be bypassed because of deadline pressure.

A deadline, urgent feature request, or production incident does not authorize an engineer to disable required checks or push directly to `main`. If a required gate fails, the pull request remains blocked until the failure is resolved.

Emergency hotfixes may use an accelerated review process, but they must still pass the required validation gates.

# Release Practices

## Semantic Versioning

All production releases use Semantic Versioning in the following format:

`MAJOR.MINOR.PATCH`

Tags use the same version prefixed with `v`.

Example:

`v1.4.2`

Version components have the following meaning:

* **MAJOR** is incremented for incompatible or breaking changes.
* **MINOR** is incremented for backward-compatible new functionality.
* **PATCH** is incremented for backward-compatible bug fixes and hotfixes.

## Creating a Release Tag

After the release commit has been approved, merged into `main`, and validated, create an annotated Git tag.

Example:

```bash
git checkout main
git pull origin main
git tag -a v1.4.2 -m "Release v1.4.2"
git push origin v1.4.2
```

The tag identifies the exact source revision associated with the production release.

## Release Checklist

Before a production version may be tagged:

* All required CI validation gates must pass.
* Required pull request and CODEOWNER approvals must be complete.
* All review conversations must be resolved.
* The release changes must already be merged into `main`.
* `main` must be stable and synchronized with the remote repository.
* No unresolved critical bugs may be included in the release.
* The semantic version number must be confirmed.
* Release notes or a changelog must describe the significant changes.
* Required environment and deployment configuration must be verified.
* The team must identify the previous stable tag that can be used if rollback becomes necessary.

A release must not be tagged while required validation or review remains incomplete.

## Hotfix Release Process

A hotfix is used only for a critical production issue that cannot wait for the normal release cycle.

The process is:

1. Identify and document the production problem.
2. Create a `hotfix/` branch from the current production version of `main`.
3. Implement the smallest safe fix for the issue.
4. Add or update tests covering the failure where practical.
5. Push the hotfix branch and open a pull request.
6. Run all required validation gates.
7. Obtain the required review and CODEOWNER approval.
8. Merge the approved hotfix into `main`.
9. Increment the PATCH version.
10. Create and push a new annotated release tag.
11. Deploy the hotfix release.
12. Verify production health after deployment.

For example, if `v1.4.2` contains a critical production defect, the hotfix release would normally become:

`v1.4.3`

Hotfixes receive priority and faster review, but they do not bypass required validation or review.

# Rollback Readiness

Every production release must have a known rollback path before deployment begins.

The team uses two primary rollback methods.

## Method 1: Revert a Shared Change with `git revert`

### When It Applies

Use `git revert` when a specific commit or merged pull request has caused a problem on a shared branch and the safest response is to undo that particular change.

This method is preferred for shared Git history because it creates a new commit that reverses the unwanted change without rewriting existing history.

### First Command

```bash
git revert <commit-hash>
```

After creating the revert, the engineer must verify the result, push the revert through the required workflow, and deploy the corrected version.

Force-resetting or rewriting `main` history must not be used as a rollback method.

## Method 2: Redeploy a Previous Stable Tag

### When It Applies

Use a previous release tag when a newly deployed release causes widespread production failure and restoring the complete previous production version is safer than reverting an individual commit.

Before redeployment, identify the most recent known-good production tag.

### First Command

```bash
git checkout <previous-stable-tag>
```

For example:

```bash
git checkout v1.4.2
```

The deployment system should then redeploy the build or artifact associated with that exact stable tag.

After service is restored, the team must investigate the failed release, implement the correction through the normal branch and pull request workflow, and create a new version rather than modifying an existing release tag.

# Charter Enforcement

The workflow applies to feature development, bug fixes, maintenance changes, releases, and emergency hotfixes.

No contributor may bypass protected branch rules, required reviews, or validation gates solely because a deadline is approaching.

The team should review this charter periodically and update it when the repository architecture, deployment process, or engineering organization changes.
