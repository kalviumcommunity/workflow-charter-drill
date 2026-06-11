Problem 1: Temporary/WIP Work Merged into Mainline History

Evidence: Commit 9d727ed with message wip payment refactor

Meaning: Work-in-progress code appears in repository history.

Risk: Incomplete or unstable changes may be merged before validation, increasing the likelihood of production defects.

Problem 2: Repeated Last-Minute Commits

Evidence: Commits 40db27d (last one), cb3a80b (actually last one), and afdfeeb (final final)

Meaning: Developers repeatedly pushed additional changes after claiming work was complete.

Risk: Indicates poor review discipline and weak release readiness practices. Important fixes may bypass proper testing.

Problem 3: Direct Merge Commits from Feature Branches

Evidence: Merge commits 50606a6, 8e46283, cf01783

Meaning: Multiple branches were merged without evidence of a structured review process.

Risk: Code quality and security issues may enter main because merges are occurring without documented approval requirements.

Problem 4: Inconsistent Branch Naming

Evidence: Branch references such as johns-feature, new-ui, and wip-payments

Meaning: Branch names do not follow a consistent convention.

Risk: Makes repository management difficult and reduces visibility into branch purpose, ownership, and release status.

Problem 5: Emergency Fixes Mixed with Regular Development

Evidence: Commits 8db72f8 (payment fix urgent) and 6e9a3f2 (hotfix payments)

Meaning: Hotfixes appear to be committed directly within normal development flow.

Risk: Emergency fixes may bypass testing and review requirements, increasing production risk and making rollback harder.