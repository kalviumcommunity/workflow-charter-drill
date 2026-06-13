# Branching Strategy

## Naming Convention

| Type | Format | Example |
|--------|--------|---------|
| Feature | feature/ | feature/user-authentication |
| Bug Fix | bugfix/ | bugfix/login-error |
| Hotfix | hotfix/ | hotfix/payment-failure |
| Release | release/ | release/v1.4.0 |
| Chore | chore/ | chore/update-dependencies |

---

## Protected Branches

### main

Requirements:
- No direct pushes
- Pull requests required
- Minimum 1 approval
- All CI checks passing

Reason:
- Prevents unstable code from reaching production.

### release/*

Requirements:
- Pull requests required
- CI checks required

Reason:
- Protects release candidates.

---

## Branch Lifecycle

1. Create branch from main.
2. Implement changes.
3. Sync with main regularly.
4. Open pull request.
5. Pass validation gates.
6. Receive review approval.
7. Merge via squash merge.
8. Delete branch.

Maximum branch lifetime:
- 7 days

---

## Sync Policy

Developers must sync daily.

Command:

git fetch origin
git rebase origin/main