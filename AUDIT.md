# 5 Git Workflow Problems

## 1. Feature branch has no unique work

- **Evidence:** `feature/workflow-charter` points to `bca9c81`, the same commit as `main`, `origin/main`, and tag `v1.0.0`.
- **What it means for the team:** The feature branch currently has no changes that are different from `main`. The team cannot see or review any actual workflow-charter work.
- **Release / collaboration risk:** **High.** A pull request from this branch may contain no changes, and the intended feature work could be missed or never released.

## 2. Commit messages are unclear

- **Evidence:** `afdfeeb final final`, `dc08234 ...`, `cb3a80b actually last one`, `40db27d last one`, `8d4ad7d misc`, `ba85772 more stuff`.
- **What it means for the team:** The commit messages do not clearly explain what was changed or why. Developers must inspect the code to understand each change.
- **Release / collaboration risk:** **High.** It becomes harder to review changes, find bugs, revert changes, or understand what was included in a release.

## 3. Work-in-progress changes were committed

- **Evidence:** `9d727ed wip payment refactor` was later merged through `8e46283 Merge wip-payments: resolve conflicts and clean up payment logic`.
- **What it means for the team:** Incomplete or experimental work was added to the shared history before being turned into a clean feature.
- **Release / collaboration risk:** **Medium–High.** Unfinished changes can cause bugs or make the release harder to test and review.

## 4. Payment changes are difficult to track

- **Evidence:** `8db72f8 payment fix urgent`, `fad51c3 update payments`, `6e9a3f2 hotfix payments`, `7753c0d add tax to total`, along with several other payment-related commits.
- **What it means for the team:** Payment changes are spread across many commits with inconsistent descriptions. It is difficult to see which commits belong to one feature or fix.
- **Release / collaboration risk:** **High.** Payment code is important and difficult to safely revert or release when related changes are spread across the history.

## 5. Original feature branches are no longer available

- **Evidence:** `git branch -a` only shows `main`, `feature/workflow-charter`, and `origin/main`, even though the history contains merges from `new-ui`, `wip-payments`, and `johns-feature`.
- **What it means for the team:** The commit history shows that these branches existed, but the branch references are no longer available for the team to inspect or continue working from.
- **Release / collaboration risk:** **Medium.** It becomes harder to review old feature work, recover changes, or understand how a feature was developed and integrated.