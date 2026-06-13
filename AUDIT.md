
1. Direct commits to main branch

Evidence: commits like a3f891c "fix" and c992a11 "working now" appear directly on main

Meaning: Developers are pushing code without pull requests or review.

Risk: Broken or unreviewed code can reach production instantly, causing outages and revenue loss.

2. Unreadable commit messages

Evidence: commit history includes messages like "fix", "update", "changes", "working now"

Meaning: No standard commit message convention (like Conventional Commits).

Risk: Debugging becomes impossible because history does not explain what changed or why.

3. No branch naming convention

Evidence: branches like johns-stuff, testing, final-FINAL

Meaning: No structured branch strategy (no feature/bugfix/hotfix prefixes).

Risk: Team cannot understand branch purpose or lifecycle → messy merges and confusion.

4. No pull request workflow

Evidence: no indication of PR usage or review process in history

Meaning: Code is merged without structured review or discussion.

Risk: Bugs, security issues, and design flaws are not caught before production.

5. No validation or CI gates

Evidence: no .github/workflows/ or CI checks in repository

Meaning: No automated testing, linting, or build verification before merging.

Risk: Broken builds and runtime errors can reach production without detection.