# Repository Audit Findings

## Problem 1: Uninformative Commit Messages
* **Evidence:** Commits like `dc08234 ...`, `40db27d last one`, `cb3a80b actually last one`, and `afdfeeb final final`.
* **Meaning:** Engineers are committing changes without documenting what they actually changed, why, or how. 
* **Risk:** This creates a severe collaboration and release risk. When a bug is introduced, the team cannot use `git bisect` or read the commit history to quickly identify the faulty change. This heavily delays rollback and recovery during an incident.

## Problem 2: Direct Commits to Main Without Review
* **Evidence:** The long, linear chain of commits (e.g., `fab241f duplicate check`, `c655d72 re-duplicate check`, `8d4ad7d misc`) happening directly on the `main` branch.
* **Meaning:** Developers are bypassing the pull request process, pushing unreviewed and untested code straight to the primary branch.
* **Risk:** High risk of breaking the `main` branch and blocking deployments. Releasing untested code directly to production can introduce critical bugs that impact end users.

## Problem 3: Non-Standardized Branch Naming
* **Evidence:** Branches such as `johns-feature`, `new-ui`, and `wip-payments`.
* **Meaning:** The team has no convention for branch naming. Branches contain personal names or vague descriptors instead of categorized prefixes (like `feature/` or `bugfix/`) and issue trackers.
* **Risk:** It becomes impossible to quickly categorize the intent of a branch or automate CI/CD pipelines based on branch types. It also leads to stale branches cluttering the repository because it is unclear whose work is finished.

## Problem 4: Merging "Work In Progress" (WIP) Branches
* **Evidence:** The commit `8e46283 Merge wip-payments` which merged a branch clearly labeled as WIP (`9d727ed wip payment refactor`).
* **Meaning:** Incomplete, potentially unstable features are being merged into the main codebase.
* **Risk:** This introduces unfinished logic into production releases. If a release is cut from `main` after a WIP merge, the application may crash or contain broken functionality.

## Problem 5: Missing Branch Protection Rules
* **Evidence:** The ability to push directly to `main` (as seen in Problem 2) and the absence of a `CODEOWNERS` file or required reviewers.
* **Meaning:** The repository settings allow any engineer to bypass quality and security checks. There is no enforced requirement for passing CI tests or obtaining peer approvals before code reaches `main`.
* **Risk:** It guarantees that human error will eventually result in a broken deployment. Relying purely on trust instead of automated enforcement means the project is constantly at risk of regressions.
