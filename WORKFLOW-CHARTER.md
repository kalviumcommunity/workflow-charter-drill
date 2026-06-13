# Workflow Charter — Git Governance and Release Policy

This document defines engineering team policies for pull requests, validation gates, releases, and rollback readiness. It is intended to be used as an operational reference and a submission for Git workflow governance.

## 1. Validation Gates

Required CI/CD checks for every pull request:

- Linting: static analysis and style checks (ESLint, flake8, etc.).
- Unit tests: fast, deterministic tests covering the changed surface area.
- Build check: compilation or packaging step to verify artifacts can be produced.

Where configured:

.github/workflows/pr-validation.yml

Policy statement:

No PR can be merged if any validation gate fails. This is non-negotiable.

Rationale:

- Linting prevents style and simple correctness regressions from entering `main`.
- Unit tests catch logical regressions and protect against behavioral changes.
- Build checks ensure the repository produces deployable artifacts and that CI accurately reflects local builds.

Enforcement:

- The `main` branch must require PR-based merges with required status checks tied to the jobs defined in `.github/workflows/pr-validation.yml`.

## 2. Release Practices

Versioning:

- Use semantic versioning with the `vMAJOR.MINOR.PATCH` format.
- Example tag command:

```sh
git tag -a v1.0.0 -m "release v1.0.0"
git push origin v1.0.0
```

Release checklist (all items required before creating a release tag):

- Tests pass: all CI validation gates green.
- Approvals done: PR has required reviewer approvals.
- Staging verified: release candidate deployed and smoke-tested in staging.
- Release notes added: changelog or release notes entry documenting user-facing changes and migration notes.

Hotfixes:

- For urgent fixes to production, create a `hotfix/` branch from the `main` tag that represents production (or from the `main` branch if appropriate).
- Implement the fix, open a PR back to `main` (and to the relevant release branch if needed), ensure validation gates run, obtain approvals, merge, and tag a new patch release (e.g., `v1.0.1`).
- Hotfixes must follow the same validation gates; exceptions require explicit lead approval and are documented in the PR.

## 3. Rollback Readiness

Prepare to rollback regressions quickly using one of two supported methods depending on the situation.

Method 1 — git revert (single commit or small-change rollback):

- Use when a single merge or commit introduced the regression and you want to produce a forward-moving fix that undoes that change.
- Commands:

```sh
# Revert a single merge commit (use the merge commit hash)
git revert -m 1 <merge-commit-hash>
git push origin HEAD
# Open a PR for the revert so it runs validation gates and is reviewed
```

When to use: quick, audit-friendly reversal that preserves history and makes the rollback explicit.

Method 2 — redeploy previous tag (full rollback to a known-good release):

- Use when multiple commits or complex changes must be backed out, or when the safest course is to restore a previously validated artifact.
- Commands (example):

```sh
# Fetch tags and check out the previous release
git fetch --tags origin
git checkout v1.0.0
# Trigger deployment of this commit via your deployment tooling/CI, e.g. call the deploy script or CI pipeline
./deploy.sh --tag v1.0.0
```

When to use: rollback of entire release or when a revert would be error-prone; appropriate for production emergencies where stability must be restored quickly.

Notes on choosing a method:

- Prefer `git revert` for narrow fixes that can be reviewed and re-applied safely.
- Prefer redeploying a previous tag when multiple recent commits are suspect or when you need a known-good artifact immediately.

## Governance and Compliance

- All releases and rollbacks must be documented in issue trackers and release notes.
- Exceptions to validation gates or release procedures require documented approval from a designated team lead and an audit trail in the PR comments.

---

This charter is intended to align day-to-day engineering practices with reliable delivery and rapid recovery. Follow these policies to maintain a stable, auditable, and reviewable delivery pipeline.
