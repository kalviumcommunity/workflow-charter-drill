# Repository Workflow Audit

## Findings

### 1. Vague commit messages on `main`
- **Evidence:** `dc08234` is `...`, `afdfeeb` is `final final`, `40db27d` is `last one`, and `bca9c81` is the first recent commit with a descriptive Conventional Commit prefix.
- **Team impact:** A maintainer cannot reliably determine what a change changed, why it changed, or whether it is safe to revert from the history alone.
- **Release/collaboration risk:** Release investigation and incident rollback take longer, and automated changelog generation or targeted backports cannot be trusted.

### 2. Direct integration into `main` without a consistent feature workflow
- **Evidence:** `git branch -a` shows only `main` and its remote tracking branch, while the history contains many direct-looking commits such as `48ca038` (`final`) and `1203ccd` (`fix again`) on the main line.
- **Team impact:** There is no durable review boundary between development and the stable branch.
- **Release/collaboration risk:** A broken change can reach production without a review record, required checks, or a clean rollback point.

### 3. Uncontrolled and ambiguous branch names
- **Evidence:** Merge commits `50606a6`, `8e46283`, and `cf01783` name source branches `johns-feature`, `wip-payments`, and `new-ui`; these names do not communicate work type, ownership, or tracking context.
- **Team impact:** Developers cannot quickly identify whether a branch is a feature, bug fix, release, or emergency change.
- **Release/collaboration risk:** Stale work is harder to find and clean up, and the wrong branch can be reviewed or merged during an incident.

### 4. No documented branch lifecycle or synchronization rule
- **Evidence:** The repository had no policy specifying branch age, when to update from `main`, or who deletes merged branches; the existing `BRANCHING.md` only gives broad branch labels and says nothing about lifecycle or sync frequency.
- **Team impact:** Each developer chooses a different merge and update routine, allowing branches to drift silently.
- **Release/collaboration risk:** Long-lived branches accumulate conflicts and integration surprises, increasing the chance that `main` is broken by a change that worked in isolation.

### 5. Pull request evidence and ownership controls were incomplete
- **Evidence:** The existing `.github/PULL_REQUEST_TEMPLATE.md` had generic description and checklist fields but no dedicated sections for why the change was made, test evidence, screenshots/logs, or risks and dependencies. The existing `.github/CODEOWNERS` covered `/src/auth.js` and `/src/payments.js` but not `/src/app.js`, `docs/`, or governance files.
- **Team impact:** Reviewers receive inconsistent context and important application and documentation changes may have no designated owner.
- **Release/collaboration risk:** Review quality depends on personal memory, increasing the chance of unnoticed regressions, missing operational evidence, and unreviewed changes to shared workflow rules.

### 6. No explicit release versioning or rollback practice
- **Evidence:** The repository had no release charter, versioning policy, or release/rollback checklist; `package.json` has version `1.0.0`, but the history and branches show no release tags in the visible log.
- **Team impact:** The team lacks a common way to identify what is running and how to return to a known-good state.
- **Release/collaboration risk:** Production incidents become improvised recovery exercises, and the team cannot confidently correlate a deployment with a source revision.

### 7. Validation is not defined as a merge contract
- **Evidence:** `.github/workflows/ci.yml` installs dependencies, starts the server, and curls `/status`, but there is no documented list of required gates, no test script in `package.json`, and no stated rule for bypassing a failed check.
- **Team impact:** Developers and reviewers cannot tell whether a green workflow is sufficient or what a failure means.
- **Release/collaboration risk:** A superficial smoke check can be mistaken for full validation, allowing regressions into `main`, especially under deadline pressure.

## Priority

The team should adopt the branch protection, review ownership, validation gates, release, and rollback rules in `BRANCHING.md` and `WORKFLOW-CHARTER.md` before the next production change.