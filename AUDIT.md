# Repository Audit

This audit records the specific workflow problems visible in the current history and repository structure. Each finding below cites real evidence from the repo and explains the operational risk it creates for the team.

## 1. Main contains a long trail of unstructured, low-signal commits
- Evidence: `efa0554 fix`, `143fe29 update`, `c72f9a3 working`, `e6a0ddf changes`, `b31d0fd ok now`, and `1203ccd fix again` appear directly on `main` in `git log --oneline main`.
- What it means: The history does not tell reviewers or on-call engineers what changed, why it changed, or which commit introduced a regression.
- Risk created: During a production incident, the team cannot confidently identify the safe rollback point or the responsible change set, which increases recovery time and customer impact.

## 2. The branch history shows ad-hoc branch naming instead of a governed workflow
- Evidence: Branches such as `new-ui`, `wip-payments`, and `johns-feature` appear in the merge history, and the commit messages inside those merges are generic (`update UI`, `wip payment refactor`, `more auth`).
- What it means: The repository was built without a shared naming or lifecycle convention for work-in-progress changes.
- Risk created: Reviewers cannot tell whether a branch is a feature, a hotfix, or an experiment, which makes prioritization and ownership harder.

## 3. The repository has no documented branch protection policy for `main`
- Evidence: The current history shows direct merges into `main` with no evidence of required PR approval or required status checks in the repository files.
- What it means: Anyone can land code into the deployable branch without a formal review gate.
- Risk created: Broken or unfinished code can reach production as soon as it is pushed, which is exactly how release instability and emergency fixes begin.

## 4. The team has been using emergency fixes directly on the release branch
- Evidence: Commits such as `6e9a3f2 hotfix payments` and `8db72f8 payment fix urgent` are part of the mainline history, showing urgent fixes were added without a documented hotfix process.
- What it means: The team has been treating production recovery as an exception instead of a governed workflow.
- Risk created: A rushed hotfix may bypass the same review and validation steps that would catch syntax, logic, or dependency problems before deployment.

## 5. There is no enforced review ownership for critical paths
- Evidence: The repository currently has no path-based ownership rules in `.github/CODEOWNERS` at the time these commits were made, and the payment/auth logic has been modified repeatedly in the history (`fad51c3 update payments`, `7753c0d add tax to total`, `56ad2fd update auth`).
- What it means: No automated reviewer assignment exists for critical payment or authentication logic.
- Risk created: A small change in high-impact areas can be merged without the right expertise, increasing the chance of security, billing, and authentication regressions.

## 6. The release process is not documented or repeatable
- Evidence: The history contains multiple “fix”, “update”, and “patch” commits on `main`, but there is no release tag or release checklist visible in the repo.
- What it means: The team has no agreed pattern for versioning, tagging, or declaring a release ready.
- Risk created: The team cannot reliably identify which deployment corresponds to which code set, making rollback and customer communication much harder.