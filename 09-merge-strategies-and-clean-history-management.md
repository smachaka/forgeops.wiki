# Topic 9: Merge Strategies and Clean History Management

## Objective

Understand different Git merge strategies and apply clean history practices to maintain a readable, auditable, and maintainable repository history.

---

## Concept

Merging is the process of integrating changes from one branch into another.  
Git supports multiple merge strategies, each affecting commit history differently.

Choosing the correct strategy is critical for long-term repository maintainability.

---

## Technical Details

### Merge Strategies

#### Fast-Forward Merge
Occurs when the target branch has no new commits.
The branch pointer simply moves forward.

#### Merge Commit
Creates a new commit that ties two histories together.
Preserves full branch context.

#### Squash Merge
Combines multiple commits from a feature branch into a single commit.
Results in a linear, clean history.

#### Rebase and Merge
Rewrites feature branch commits onto the target branch before merging.
Creates a linear history without merge commits.

---

## Commands Used

```bash
git merge <branch-name>
git rebase <base-branch>
git rebase -i <commit>
```

**Result**

* Feature branch changes integrated

* Commit history reflects chosen merge strategy

* Main branch remains stable and readable


 **Clean history management ensures:**

* Easier debugging and rollback

* Clear understanding of feature-level changes

* Reduced noise in long-lived repositories

* Better auditability for regulated environments

Most enterprise teams prefer squash or rebase-based merges for clarity.