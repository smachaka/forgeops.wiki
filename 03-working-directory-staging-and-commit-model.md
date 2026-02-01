# Topic 3: Working Directory, Staging Area, and Commit Model

## Objective

Understand and apply Git’s three-stage change management model to create controlled, intentional commits in the ForgeOps project.

---

## Concept

Git does not automatically record every file change.  
Instead, it uses a three-stage model that allows engineers to explicitly control what becomes part of project history.

The three stages are:

- Working Directory
- Staging Area (Index)
- Repository (Commit)

This model prevents accidental commits and enforces clean, reviewable history.

---

## Technical Details

### Working Directory
The working directory contains files currently being edited.  
Changes in this state are not yet tracked by Git.

### Staging Area (Index)
The staging area is an intermediate buffer where selected changes are prepared for the next commit.

Only files added to the staging area will be included in a commit.

### Repository (Commit)
A commit records a snapshot of the project state, including:
- File contents
- Author metadata
- Timestamp
- Parent commit reference(s)

---

## Commands Used
```bash
`git status`
`git add <file>`
`git commit -m "<message>"`
```


**ForgeOps Implementation**
```bash
`git status`
`touch README.md`
`git status`
`git add README.md`
`git commit -m "docs: add initial README"`
```

**Result**

* File changes explicitly staged

* First project snapshot recorded

* Commit history initialized with a clean baseline


**Using the staging area ensures:**

* Only intended changes are committed

* Commits remain logically grouped

* History stays clean and auditable

* Review and debugging are simplified

* This discipline is essential in collaborative and regulated environments.
