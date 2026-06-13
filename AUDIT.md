# Repository Workflow Audit

## Problem 1: Direct commits to main

Evidence:
- Commit: abc1234 "fix"

Issue:
- Changes are being pushed directly to main without review.

Risk:
- Unreviewed code can break production and bypass quality checks.

---

## Problem 2: Non-descriptive commit messages

Evidence:
- Commit: def5678 "update"

Issue:
- Commit history does not explain what changed.

Risk:
- Difficult debugging and poor traceability during incidents.

---

## Problem 3: Unstructured branch naming

Evidence:
- Branch: johns-stuff

Issue:
- Branch purpose is unclear.

Risk:
- Difficult collaboration and branch management.

---

## Problem 4: Work-in-progress branch committed

Evidence:
- Branch: wip-final

Issue:
- Incomplete work appears to be tracked as production-ready work.

Risk:
- Increases merge confusion and accidental releases.

---

## Problem 5: Missing CODEOWNERS

Evidence:
- .github/CODEOWNERS does not exist.

Issue:
- No defined ownership for critical files.

Risk:
- Important changes may merge without expert review.