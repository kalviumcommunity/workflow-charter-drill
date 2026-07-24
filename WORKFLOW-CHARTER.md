\# Workflow Charter



This Workflow Charter defines the team's standards for collaboration, code quality, releases, and recovery. Every developer is expected to follow these guidelines.



\---



\# Validation Gates



Before any Pull Request can be merged into the `main` branch, the following validation gates must pass.



\## 1. Lint Check

\- Checks code style and syntax errors.

\- Configured in `.github/workflows/pr-validation.yml`.

\- If this check fails, the Pull Request cannot be merged.



\## 2. Unit Tests

\- Verifies that individual functions work correctly.

\- Configured in `.github/workflows/pr-validation.yml`.

\- A failing test blocks the merge.



\## 3. Integration Tests

\- Ensures different modules work correctly together.

\- Executed during Pull Request validation.

\- Merge is blocked until the tests pass.



\## 4. Build Verification

\- Confirms that the application builds successfully.

\- Prevents broken builds from reaching production.



\## 5. Security Scan

\- Detects vulnerable dependencies and exposed secrets.

\- Any security issue must be resolved before merging.



\### Non-Negotiable Rule



Validation gates must never be bypassed, regardless of deadlines, urgency, or seniority. A failed validation gate always blocks the Pull Request.



\---



\# Release Practices



The project follows Semantic Versioning.



Format:



```

vMAJOR.MINOR.PATCH

```



Examples:



\- v1.0.0

\- v1.2.0

\- v1.2.4



Release command:



```bash

git tag -a v1.3.0 -m "release: v1.3.0"

git push origin v1.3.0

```



Release Checklist



\- All validation gates pass.

\- Required reviewers approve the Pull Request.

\- Release notes are prepared.

\- Deployment is tested in staging.

\- An on-call engineer is assigned.



\### Hotfix Process



1\. Create a hotfix branch from `main`.

2\. Apply the fix.

3\. Commit the changes.

4\. Open an expedited Pull Request.

5\. Merge into `main`.

6\. Tag the hotfix release.



Example:



```bash

git checkout main

git checkout -b hotfix/payment-fix

git commit -m "fix: resolve payment issue"

git tag -a v1.2.4 -m "hotfix: payment fix"

```



\---



\# Rollback Readiness



The team uses two rollback methods.



\## Method 1 - Git Revert



Use when reverting a specific commit on a shared branch.



```bash

git revert <commit-hash>

git push origin main

```



\## Method 2 - Deploy Previous Release



Use when a deployment causes widespread production failures.



Deploy the previous stable release tag.



Example:



```bash

git checkout v1.2.3

```



\---



\# Team Commitment



Every developer agrees to:



\- Follow the branching strategy.

\- Use Pull Requests for every change.

\- Complete code reviews.

\- Pass all validation gates.

\- Follow semantic versioning.

\- Maintain rollback readiness.



Following this workflow improves collaboration, code quality, deployment safety, and production stability.

