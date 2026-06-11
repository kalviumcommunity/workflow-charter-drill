# Branching Strategy

## 1. Branch Naming Convention

All branches must follow a standardized naming convention.

| Prefix   | Purpose                   | Example                     |
| -------- | ------------------------- | --------------------------- |
| feature/ | New functionality         | feature/user-authentication |
| bugfix/  | Non-critical bug fixes    | bugfix/payment-validation   |
| hotfix/  | Critical production fixes | hotfix/login-outage         |
| release/ | Release preparation       | release/v1.2.0              |
| chore/   | Maintenance work          | chore/update-dependencies   |

---

## 2. Protected Branches

### main

Protection Rules:

* Require Pull Request before merge
* Require at least 2 approvals
* Require all validation checks to pass
* Prevent force pushes
* Prevent branch deletion

Reason:

The main branch represents production-ready code and must remain stable.

### release/*

Protection Rules:

* Require Pull Request before merge
* Require all validation checks to pass
* Prevent force pushes

Reason:

Release branches are used for final testing and deployment preparation.

---

## 3. Branch Lifecycle

### Step 1: Create Branch

Create a branch from the latest main branch.

```bash
git checkout main
git pull origin main
git checkout -b feature/feature-name
```

### Step 2: Development

Develop and commit changes with meaningful commit messages.

### Step 3: Sync Regularly

Keep branch updated with main.

### Step 4: Open Pull Request

Submit a Pull Request for review.

### Step 5: Validation

All automated checks and required reviews must pass.

### Step 6: Merge

Use Squash Merge or Merge Commit according to team policy.

### Step 7: Delete Branch

Delete the branch after successful merge.

Maximum feature branch age:

Feature branches must not remain open for more than 14 days.

---

## 4. Sync Policy

Developers must sync their branch with main at least once every two working days.

Recommended commands:

```bash
git fetch origin
git rebase origin/main
```

If rebase is not permitted:

```bash
git fetch origin
git merge origin/main
```

Reason:

Frequent synchronization reduces merge conflicts and ensures developers work against the latest codebase.
