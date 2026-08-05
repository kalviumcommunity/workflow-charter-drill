# Branching Strategy

## Branch Naming Convention
All branches must adhere to the following prefixes to clearly indicate their purpose:
* `feature/`: For new functionality (e.g., `feature/user-authentication`)
* `bugfix/`: For non-critical bug fixes (e.g., `bugfix/login-crash`)
* `hotfix/`: For critical fixes directly to production (e.g., `hotfix/payment-gateway-timeout`)
* `release/`: For preparing a new release (e.g., `release/v1.2.0`)
* `chore/`: For maintenance, dependency updates, or tooling (e.g., `chore/update-dependencies`)

## Protected Branches
The `main` branch and all `release/*` branches are strictly protected. 
**Required Protection Settings:**
* **Require pull request reviews before merging:** Ensures code is peer-reviewed for quality, readability, and security before integration.
* **Require status checks to pass before merging:** Ensures automated tests, builds, and linters run and pass, preventing broken code from entering the branch.
* **Require branches to be up to date before merging:** Prevents logical conflicts that might arise from testing a PR against an older version of the protected branch.
* **Restrict who can push to matching branches:** Enforces the PR workflow by preventing anyone from force-pushing or committing directly.

## Branch Lifecycle
1. **Creation:** Created from the latest `main` (or the respective `release` branch for hotfixes).
2. **Development:** Commits are added with clear, descriptive messages.
3. **Review:** A Pull Request is opened against `main`. Required reviewers are assigned.
4. **Merge:** Upon approval and passing CI gates, the PR is merged (using squash and merge).
5. **Deletion:** The branch is deleted immediately after merging.
* **Maximum Age:** A feature branch must not be kept open for more than **14 days** to prevent large, unmanageable merge conflicts and scope creep.

## Sync Policy
Developers must frequently sync their active branches with `main`.
* **Frequency:** At least once daily.
* **Command:** `git fetch origin && git rebase origin/main` (this ensures a clean, linear history without unnecessary merge commits in the feature branch).
