\# Branching Strategy



\## 1. Branch Naming Convention



The team will use the following branch prefixes:



| Prefix | Purpose | Example |

|--------|---------|---------|

| feature/ | New features | feature/42-user-authentication |

| bugfix/ | Non-urgent bug fixes | bugfix/87-cart-total-rounding |

| hotfix/ | Critical production fixes | hotfix/payment-null-error |

| release/ | Release preparation | release/v2.4.0 |

| chore/ | Maintenance tasks | chore/update-dependencies |



\---



\## 2. Protected Branches



The following branches must be protected:



\### main

\- Require Pull Request before merging

\- Minimum 2 approvals

\- Require all status checks to pass

\- Restrict direct pushes

\- Require branch to be up to date before merging



\### develop (if used)

\- Require Pull Request

\- Status checks required

\- No direct pushes



These settings ensure that only reviewed and tested code reaches protected branches.



\---



\## 3. Branch Lifecycle



Every feature branch follows this lifecycle:



1\. Create a branch from `main`

2\. Develop the feature

3\. Commit small, meaningful changes

4\. Open a Pull Request

5\. Complete code review

6\. Pass all validation checks

7\. Merge into `main`

8\. Delete the feature branch



Feature branches should remain open for \*\*no longer than 14 days\*\*.



\---



\## 4. Sync Policy



Developers should synchronize their feature branches with the latest `main` branch \*\*at least every two days\*\*.



Use the following commands:



```bash

git checkout main

git pull origin main

git checkout feature/your-feature

git merge main

```



Keeping branches updated reduces merge conflicts and ensures compatibility with the latest code.

