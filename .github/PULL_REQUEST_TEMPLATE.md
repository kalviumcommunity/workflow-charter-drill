## What Changed

<!-- Summarize the changes in this PR in 2–4 bullet points. List each modified file or module and what was changed in it — not why, just what. -->

-
-
-

## Why This Change

<!-- Explain the motivation for this change. Reference the issue, bug report, or product requirement that necessitated it. If this is a hotfix, state the production symptom it addresses. -->

Closes # <!-- issue number -->

## How It Was Tested

<!-- Describe the specific test actions taken: unit tests written, manual test steps executed, or endpoints hit. State the environment (local, staging) and the outcome observed. Do not leave this blank — "it works" is not a valid test description. -->

- [ ] Unit tests pass locally (`npm test`)
- [ ] Manually tested endpoint: `<method> <path>` → expected: `<response>`
- [ ] Tested on environment: `local` / `staging`

## Screenshot or Log Evidence

<!-- Attach a screenshot, terminal output, or log snippet that proves the expected behavior. For backend changes, paste the relevant curl response or log line. For UI changes, attach a before/after screenshot. -->

```
<!-- paste log output or curl response here -->
```

## Risks and Dependencies

<!-- State any risks introduced by this change (e.g., database migration required, breaking API change, third-party dependency added) and any PRs or deploys this change depends on. If there are no risks, state "No known risks." explicitly. -->

**Risks:**
-

**Dependencies on other PRs/deploys:**
-

---

### Pre-merge Checklist

- [ ] Branch is up to date with `main` (rebased, not merged)
- [ ] All CI status checks are passing
- [ ] CODEOWNERS approval received for affected paths
- [ ] No commented-out code or debug statements left in
- [ ] PR title follows Conventional Commits format (e.g., `feat(scope): description`)
