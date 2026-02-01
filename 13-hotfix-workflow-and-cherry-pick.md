# Topic 13: Hotfix Workflow and Cherry-Pick

## Objective

Understand how to apply urgent fixes safely using Git cherry-pick without disrupting ongoing development or introducing unnecessary changes.

---

## Concept

A hotfix is a targeted change applied to resolve a critical issue in a stable branch.  
Cherry-pick allows a specific commit to be applied from one branch to another without merging the entire branch.

This technique is commonly used when a fix is developed in one branch but must be applied selectively elsewhere.

---

## Technical Details

Cherry-pick:
- Copies a single commit (or range of commits)
- Applies it on top of the current branch
- Creates a new commit with a new hash
- Preserves the original commit content

Cherry-pick does not merge branch history and should be used intentionally.

---

## Commands Used

```bash
git cherry-pick <commit-hash>
git cherry-pick --continue
git cherry-pick --abort
```

**Hotfix Workflow**

* Identify the commit that fixes the issue

* Switch to the target branch (typically main)

* Cherry-pick the required commit

* Resolve conflicts if any

* Validate and continue work

**Result**

* Critical fix applied cleanly

* No unrelated changes introduced

* Main branch stabilized quickly


**Cherry-pick enables:**

**Minimal-risk hotfix delivery**

**Precise change control**

**Isolation of urgent fixes**

**Faster recovery from production issues**
