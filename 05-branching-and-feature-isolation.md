# Topic 5: Branching and Feature Isolation

## Objective

Introduce Git branching to isolate development work, protect the stability of the main branch, and enable parallel feature development in the ForgeOps project.

---

## Concept

A Git branch represents an independent line of development.  
Branches allow engineers to work on new features or fixes without affecting stable code.

The `main` branch represents the production-ready state of the repository.  
All new development must occur on separate feature branches.

---

## Technical Details

Branches are lightweight references that point to specific commits.  
Each branch maintains its own commit history while sharing a common ancestry.

The `HEAD` reference identifies the currently checked-out branch or commit.

Branching enables:
- Parallel development
- Safe experimentation
- Controlled integration via pull requests

---

## Commands Used
```bash
``git branch``
``git switch -c <branch-name>``
``git switch <branch-name>``
```


**ForgeOps Implementation**
```bash
``git branch``
``git switch -c feature/initial-setup``
```

**Result**

* New feature branch created

* HEAD moved to the feature branch

* Main branch remains unchanged and stable


**Branch-based development ensures:**

* Isolation of incomplete or experimental changes

* Reduced risk of breaking stable code

* Easier collaboration across teams

* Clean integration workflows via pull requests

This approach is standard across modern DevOps and platform engineering teams.
