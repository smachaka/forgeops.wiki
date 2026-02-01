# Topic 10: Merge Conflicts and Conflict Resolution

## Objective

Understand why merge conflicts occur and learn the correct, deterministic process for resolving them safely in collaborative Git workflows.

---

## Concept

A merge conflict occurs when Git cannot automatically reconcile differences between two branches.  
This typically happens when multiple changes modify the same lines or logic in a file.

Conflicts must be resolved manually before integration can proceed.

---

## Technical Details

Git marks conflicts directly inside affected files using conflict markers:

```text
<<<<<<< HEAD
current branch changes
=======
incoming branch changes
>>>>>>> feature-branch
```


**Until conflicts are resolved:**

*The merge process remains incomplete

*The repository is in a conflicted state

*New commits are blocked*

**Commands Used**
```git merge <branch-name>
git status
git add <file>
git commit
git merge --abort
```
**Conflict Resolution Workflow**

* Identify conflicted files using `git status`

* Open each conflicted file

* Analyze conflicting changes

* Decide the correct final content

* Remove conflict markers

* Stage resolved files

* Complete the merge with a commit

**Result**

* Conflicts resolved deterministically

* Branches successfully merged

* Repository restored to a clean state


* Proper conflict resolution ensures:

* No loss of important changes

* Logical consistency across features

* Stable integration into main branches

* Prevention of subtle production bugs

Conflict resolution is a required skill in any multi-developer environment.