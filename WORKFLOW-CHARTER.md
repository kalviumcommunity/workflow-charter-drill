# Workflow Charter

This charter defines the minimum review, validation, release, and recovery practices for `workflow-charter-drill`. It applies to every change merged into `main`.

## Validation Gates

Every pull request targeting `main` must pass these gates before merge:

| Gate | What it checks | Failure means |
| --- | --- | --- |
| Dependency installation | `npm install` resolves the declared Node.js dependencies without an install error. | The pull request is not mergeable because the build environment cannot be reproduced. |
| Application smoke check | The application starts with `npm start` and responds successfully to `GET /status`. | The pull request is not mergeable because the service cannot start or its health endpoint is unavailable. |
| Required review | At least one approving review comes from the applicable owner in `.github/CODEOWNERS`, with all conversations resolved. | The pull request is not mergeable because ownership and review accountability are incomplete. |
| Up-to-date branch | The pull request branch is current with `main` after the required checks have run. | The pull request is not mergeable until it is synchronized and the checks are rerun. |

The automated application checks are configured in `.github/workflows/ci.yml` and must run for pull requests targeting `main`. Branch protection on GitHub must mark the workflow status as required, and the repository settings enforce the review and up-to-date-branch gates. The workflow currently provides the installation and `/status` smoke check; adding tests later must extend this required workflow rather than replace the existing gates.

No gate may be bypassed because of a deadline, incident pressure, or convenience. The change waits, or an incident commander documents a separate emergency process and follows the hotfix and rollback rules below; a failing required check is never silently overridden.

## Release Practices

Releases use Semantic Versioning in the form `MAJOR.MINOR.PATCH`, with an annotated Git tag prefixed by `v`, such as `v1.1.0`. Increment `MAJOR` for incompatible changes, `MINOR` for backward-compatible features, and `PATCH` for backward-compatible fixes.

Create a release branch from the synchronized `main` branch when release-specific verification is needed:

```bash
git checkout -b release/1.1.0 main
```

Before tagging, the release checklist must be true:

- All intended changes are merged and the release pull request is approved.
- Required CI gates pass on the exact release commit.
- The application starts and `GET /status` succeeds.
- Release notes describe the user-visible changes, fixes, and known limitations.
- The version in `package.json` matches the intended release version.
- The team has identified the previous known-good tag and a rollback owner.

After the checklist passes, tag the release commit and push the tag:

```bash
git tag -a v1.1.0 -m "Release v1.1.0"
git push origin v1.1.0
```

For a hotfix, branch from the currently deployed `main` commit or release tag using `hotfix/<short-description>`. Make only the smallest production repair, run all required gates plus a focused regression check, and merge it through an expedited pull request with code-owner approval. Tag the resulting commit with the next patch version, for example `v1.1.1`, publish the release notes, and delete the hotfix branch after deployment. The hotfix must also be applied to any active release branch that would otherwise reintroduce the defect.

## Rollback Readiness

### Revert a shared-branch change

Use `git revert` when a bad commit is already shared on `main` and the repository should preserve history while undoing that specific change. The first command an engineer runs is:

```bash
git fetch origin
```

Then create a hotfix branch from `origin/main`, run `git revert <bad-commit>`, validate it, and merge the revert through the protected-branch process.

### Redeploy a previous tag

Redeploy from a previous annotated tag when the failure is widespread, the current release is unsafe to run, or multiple changes make an individual revert unreliable. The first command an engineer runs is:

```bash
git fetch --tags origin
```

The release owner then selects the last known-good tag, deploys that exact revision using the deployment system, records the incident, and later prepares a forward fix through the normal hotfix process.