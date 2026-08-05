# Branching Strategy

This document defines the branching strategy for the `workflow-charter-drill` repository. The team follows a GitHub Flow-based workflow in which `main` remains stable and changes reach it only through reviewed pull requests.

## 1. Branch Naming Convention

All branches must use a type prefix followed by a short, descriptive, lowercase name separated with hyphens.

### `feature/`

Used for new functionality or significant non-critical improvements.

Example:

`feature/user-authentication`

### `bugfix/`

Used to fix defects discovered during normal development or testing.

Example:

`bugfix/login-validation`

### `hotfix/`

Used only for urgent production issues that require an immediate patch.

Example:

`hotfix/payment-failure`

### `release/`

Used when preparing and validating a planned production release.

Example:

`release/v1.2.0`

### `chore/`

Used for maintenance work that does not directly add a feature or fix application behavior.

Example:

`chore/update-dependencies`

Branch names must describe the work rather than the developer performing it. Personal names and vague names such as `johns-stuff`, `wip-final`, or `new-work` must not be used.

## 2. Protected Branches

### `main`

`main` is the stable and deployable branch and must be protected.

The following protections are required:

* Direct pushes to `main` are prohibited.
* Changes must enter through a pull request.
* At least one approving review is required.
* CODEOWNER review is required when an owned path is modified.
* All required automated validation gates must pass.
* All review conversations must be resolved before merge.
* The branch must be up to date with `main` before merge.
* Force pushes are prohibited.
* Deletion of `main` is prohibited.

These settings prevent unreviewed, conflicting, or failing code from entering the production branch and ensure that repository history remains reliable.

### `release/*`

Active release branches should also be protected while a release is being prepared.

Required protections are:

* Changes must be made through pull requests.
* Required validation gates must pass.
* At least one approving review is required.
* Force pushes are prohibited.

Release branches receive additional protection because changes made during release preparation can directly affect the production version.

## 3. Branch Lifecycle

Every development branch follows this lifecycle:

1. Synchronize the local `main` branch with `origin/main`.
2. Create a correctly named branch from the latest `main`.
3. Make focused changes and create meaningful commits using Conventional Commits.
4. Push the branch to the remote repository.
5. Synchronize the branch with `main` regularly during development.
6. Open a pull request into `main`.
7. Complete every section of the pull request template.
8. Wait for all required automated validation gates to pass.
9. Obtain the required reviewer and CODEOWNER approvals.
10. Resolve all review comments and conflicts.
11. Synchronize with `main` again if `main` has changed.
12. Merge only after every required condition has passed.
13. Delete the remote and local development branch after the merge.

Feature branches should normally remain open for no more than **5 working days**. If a feature requires longer development, it should be divided into smaller independently reviewable changes where practical.

Long-lived branches are discouraged because they increase merge conflicts, delay feedback, and make pull requests harder to review.

## 4. Sync Policy

Developers must synchronize active branches with `main` at least once every working day and immediately before opening or merging a pull request.

The standard synchronization commands are:

```bash
git fetch origin
git rebase origin/main
```

Any rebase conflicts must be resolved locally and the affected functionality must be tested again before the branch is pushed.

After rebasing a branch that has already been pushed, developers must use:

```bash
git push --force-with-lease
```

`--force-with-lease` must be used instead of a normal force push because it prevents accidentally overwriting remote changes made by another developer.

Developers must never force push directly to `main`.
