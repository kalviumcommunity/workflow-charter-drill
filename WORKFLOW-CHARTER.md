# Workflow Charter

## Validation Gates

Every pull request targeting `main` must pass all of the gates below. The repository gate configuration is `.github/workflows/ci.yml`; the workflow is required to report each gate distinctly in GitHub Actions so merge rules can require successful status checks.

| Gate | What it checks | Failure meaning for the merge |
| --- | --- | --- |
| Dependency and environment setup | `npm install` completes and the supported Node.js runtime has all declared dependencies | Merge is blocked because the repository cannot be reproduced or the runtime/dependency baseline is unavailable |
| Test suite | The project test command passes for authentication, payment, API, and other existing behavior; this gate must be added to `.github/workflows/ci.yml` with `npm test` once tests and a test script exist | Merge is blocked because unverified behavior may introduce regressions or break a protected domain |
| Application startup and status smoke check | The application starts successfully and `curl http://localhost:3000/status` receives a healthy response | Merge is blocked because the changed artifact may be unstartable or unavailable to callers |

No author or reviewer may bypass, disable, or skip a required gate under deadline pressure. An emergency follows the hotfix process and still requires the same automated checks and code-owner approval before merge; if a gate infrastructure failure is the only blocker, it must be repaired and rerun rather than merged with the gate marked successful.

## Release Practices

The team uses Semantic Versioning: `vMAJOR.MINOR.PATCH`.

- Increment `MAJOR` for incompatible API changes.
- Increment `MINOR` for backward-compatible features.
- Increment `PATCH` for backward-compatible bug fixes.

Create an annotated release tag from the commit to deploy:

```bash
git checkout main
git pull --ff-only origin main
git tag -a v1.2.0 -m "Release v1.2.0"
git push origin v1.2.0
```

Before tagging, all of the following must be true:

- The release candidate commit is on `main` and every required validation gate is green.
- A code owner has reviewed the release and approved the pull request.
- Authentication and payment smoke behavior has been checked against the candidate.
- The changelog or release notes identify features, fixes, migrations, and known limitations.
- The deployment target has been identified and the prior release tag is known.
- Database, configuration, and environment dependencies are documented and deployed in the required order.
- The rollback owner and rollback method are assigned.

For a production hotfix outside the normal release cycle, create `hotfix/<short-description>` from `main`, run the normal pull-request and validation process, merge it into `main`, and then create the next patch tag (for example, `v1.2.1`). Do not open a hotfix directly against `release/*` or push it around the normal review and CI gates.

## Rollback Readiness

- **Shared-branch problem: `git revert`**
  Use this method when a bad commit has already landed on `main`, but repository history must remain auditable and the fix does not require replacing all running infrastructure. The engineer first runs:
  ```bash
  git revert <bad-commit-sha>
  ```
  Then the revert is pushed through a pull request with validation gates and required review.

- **Widespread production failure: redeployment from a previous tag**
  Use this method when the running environment is broadly unhealthy, repeatedly failing health checks, or compromised after a release. The engineer first runs:
  ```bash
  git fetch --tags origin
  ```
  The engineer identifies the last known-good tag, checks out or deploys that immutable tag into the affected environment using the team's deployment process, and verifies health and critical payment/auth flows before declaring recovery.
