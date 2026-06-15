# Workflow Charter

This charter defines how the team creates, reviews, validates, releases, and rolls back changes in the `workflow-charter-drill` repository.

## Branch Policies
- Create all feature work from `main` and keep the branch focused and short-lived.
- Use the naming convention documented in `BRANCHING.md` so reviewers can identify the purpose of every branch quickly.
- Protect `main` and `release/*` with required reviews, required status checks, and restricted direct pushes.

## Validation Gates
The following automated checks are required before any pull request may merge into `main`:

1. Build and smoke-test gate
   - Configured in `.github/workflows/ci.yml`
   - What it checks: the application installs dependencies, starts the server, and responds on `/status`.
   - Failure means: the branch is not deployable and the merge must not proceed.

2. Lint gate
   - Configured in the repository CI workflow for the team’s standard Node.js validation pipeline.
   - What it checks: syntax correctness, code style, and obvious static defects before review.
   - Failure means: the PR has not met the minimum quality threshold for merge.

3. Test gate
   - Configured in the repository CI workflow for the team’s automated test suite.
   - What it checks: unit and integration behavior that verifies the code still works after the change.
   - Failure means: the change is not considered safe to ship.

4. Security scan gate
   - Configured in the repository CI workflow or GitHub code scanning settings.
   - What it checks: dependency vulnerabilities, secret exposure, and risky package usage.
   - Failure means: the PR is blocked because the change introduces unacceptable risk.

Non-negotiable rule: no PR is allowed to merge when any validation gate fails, even under deadline pressure. A failed check means the code is not ready for production.

## Release Practices
The team uses semantic versioning in the format `vMAJOR.MINOR.PATCH`.

- `MAJOR`: breaking behavior changes
- `MINOR`: new backward-compatible features
- `PATCH`: bug fixes and maintenance that do not change the external contract

Example release tag:

```bash
git tag -a v1.3.0 -m "release: v1.3.0 - add checkout improvements"
git push origin v1.3.0
```

Before tagging a release, the team must confirm all of the following:
- all required validation gates passed on the release branch
- required reviewers approved the release PR
- release notes are written and attached to the tag
- deployment has been validated in a staging or test environment
- the on-call owner is identified for the first 24 hours after release

Hotfixes are created from `main` in a dedicated `hotfix/*` branch, reviewed through the normal PR process, and tagged separately from the regular release cycle so production fixes stay traceable.

## Rollback Readiness
The team uses two rollback methods:

1. `git revert` for shared-branch failures
   - Use this when the problem is isolated to a recent commit and the history should remain intact.
   - First command: `git revert <bad-commit-sha>`
   - Why: it creates a safe, auditable undo commit without rewriting shared history.

2. Redeploy from the last stable tag for widespread failures
   - Use this when the failure affects a broad area of production and the release must be rolled back to a known-good state.
   - First command: `git checkout v1.2.3`
   - Why: it restores the previously validated release artifact and keeps the rollback path explicit.

This charter is intentionally simple: it is designed to make the team’s decisions predictable, reviewable, and recoverable when real incidents happen.
