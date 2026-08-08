# Branching Strategy

## 1. Branch Naming Convention

All development work must use a standardized branch prefix.

| Prefix     | Purpose                                   | Example                            |
| ---------- | ----------------------------------------- | ---------------------------------- |
| `feature/` | New product functionality                 | `feature/user-authentication`      |
| `bugfix/`  | Fix for a normal defect                   | `bugfix/payment-total-calculation` |
| `hotfix/`  | Emergency production fix                  | `hotfix/payment-crash`             |
| `release/` | Release preparation and stabilization     | `release/v1.4.0`                   |
| `chore/`   | Maintenance, tooling, or non-feature work | `chore/update-dependencies`        |

Branch names should be short, descriptive, lowercase, and use hyphens instead of spaces.

---

## 2. Protected Branches

### `main`

The `main` branch is the production-ready integration branch and must be protected.

Required settings:

* Direct pushes are disabled.
* All changes must enter through a pull request.
* At least two approving reviews are required.
* Required CI/validation checks must pass before merging.
* The branch must be up to date with the target branch before merging.
* Force pushes are disabled.
* Branch deletion is disabled.

These settings prevent unreviewed or unvalidated changes from breaking the shared production branch.

### `release/*`

Release branches must also be protected.

Required settings:

* Pull request required for changes.
* At least one approving review.
* Required validation checks must pass.
* Force pushes are disabled.

Release branches require additional protection because they represent code being prepared for production.

---

## 3. Branch Lifecycle

1. Create a branch from the latest `main`.
2. Select the correct branch prefix based on the type of work.
3. Make small, focused commits with meaningful messages.
4. Regularly synchronize the branch with `main`.
5. Push the branch to the remote repository.
6. Open a pull request into `main`.
7. Complete the PR template and provide testing evidence.
8. Obtain the required code-owner and reviewer approvals.
9. Resolve review comments and ensure all validation gates pass.
10. Merge the pull request into `main`.
11. Delete the feature/bugfix/chore branch after successful merge.

Feature and bugfix branches should normally remain open for no more than **5 working days**. If work will take longer, it should be split into smaller independently reviewable changes.

Hotfix branches should be kept as short-lived as possible and merged immediately after validation and review.

---

## 4. Sync Policy

Developers must synchronize their working branch with `main` at least once per working day and before opening or updating a pull request.

The standard synchronization process is:

```bash
git fetch origin
git rebase origin/main
```

If conflicts occur, the developer must resolve them locally and rerun the validation checks before updating the pull request.

Keeping branches synchronized reduces merge conflicts and prevents developers from discovering integration problems only at the end of a feature.
