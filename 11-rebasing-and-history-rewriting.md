# Topic 11: Rebasing and History Rewriting

## Objective

Understand Git rebase as a mechanism to restructure commit history for clarity, linearity, and professional-quality integration.

---

## Concept

Rebasing is the process of moving or replaying commits from one branch onto another base commit.  
Unlike merge, rebase rewrites commit history to produce a linear sequence of commits.

Rebasing is commonly used on feature branches before merging into the main branch.

---

## Technical Details

During a rebase:
- Git temporarily removes commits from the current branch
- Reapplies them one by one onto the new base
- Generates new commit hashes
- Preserves content but rewrites history

Rebase should never be performed on shared or already-pushed main branches.

---

## Commands Used

```bash
git rebase main
git rebase -i HEAD~<n>
git rebase --continue
git rebase --abort
```

**Interactive Rebase Use Cases**

**Interactive rebase allows:**

* Squashing multiple commits into one

* Rewording commit messages

* Reordering commits

* Dropping unnecessary commits

This is commonly used to clean feature branch history before pull requests.

**Result**

* Linear, readable commit history

* Reduced commit noise

* Professional-quality change tracking


**Rebasing improves:**

* Commit history readability

* Feature-level traceability

* Review efficiency

* Long-term repository maintainability

Most enterprise teams mandate rebasing feature branches before integration.