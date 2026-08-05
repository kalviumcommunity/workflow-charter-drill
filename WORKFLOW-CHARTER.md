# Workflow Charter

## Validation Gates
The following automated checks must pass before any Pull Request is allowed to merge into `main`:

* **Linting and Formatting Gate**
  * **Checks:** Ensures all code adheres to the project's styling and syntax rules.
  * **Failure means:** The PR contains messy or inconsistently formatted code and cannot be merged until style issues are resolved.
  * **Configured in:** `.github/workflows/lint.yml`
  * **Rule:** Non-negotiable. Code must be clean regardless of deadlines to prevent technical debt accumulation.

* **Unit Testing Gate**
  * **Checks:** Runs the entire suite of unit tests to verify isolated component behavior.
  * **Failure means:** The new code breaks existing functionality or fails its own tests.
  * **Configured in:** `.github/workflows/test.yml`
  * **Rule:** Non-negotiable. Failing tests indicate regressions. Merging is strictly prohibited until all tests pass.

* **Security Scanning Gate**
  * **Checks:** Scans dependencies for known vulnerabilities and analyzes code for security flaws (e.g., secrets in code).
  * **Failure means:** The PR introduces a vulnerability or exposed secret that could compromise the system.
  * **Configured in:** `.github/workflows/security.yml`
  * **Rule:** Non-negotiable. No code can be merged if it creates an active security threat, even for critical hotfixes.

## Release Practices
* **Versioning Format:** We use Semantic Versioning (SemVer) format: `vMAJOR.MINOR.PATCH` (e.g., `v1.2.0`).
* **Git Tagging Command:** `git tag -a v1.2.0 -m "Release version 1.2.0: Adds user authentication and UI overhaul"` followed by `git push origin v1.2.0`.
* **Release Checklist:** Before tagging, the following must be true:
  1. All feature PRs for the release are merged into `main`.
  2. The `main` branch is passing all CI validation gates.
  3. QA has signed off on the staging environment.
  4. The `CHANGELOG.md` is updated.
* **Hotfix Release Process:** A `hotfix/` branch is created from the specific failing release tag (not `main`), the fix is applied, tested, and a new PATCH version tag is cut (e.g., `v1.2.1`). The hotfix is then deployed and back-merged into `main`.

## Rollback Readiness
The team relies on two primary rollback methods depending on the severity of the failure:

* **Method 1: Git Revert**
  * **Applies when:** A specific, recent PR merged into a shared branch introduces a localized bug, but the rest of the deployment is stable.
  * **First Command:** `git revert <commit-hash>` (followed by pushing the revert commit via a new PR).

* **Method 2: Redeployment from a Previous Tag**
  * **Applies when:** A widespread failure occurs in production after a major release, and the fastest mitigation is returning to the last known good state.
  * **First Command:** Trigger the deployment pipeline specifying the previous stable tag, e.g., `kubectl set image deployment/app app=app:v1.1.9` (or the equivalent CI rollback trigger).
