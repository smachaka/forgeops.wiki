# Topic 7: Pushing Feature Branches and Branch Visibility

## Objective

Understand how feature branches are published to GitHub and how branch visibility enables collaboration, review, and integration workflows.

---

## Concept

A feature branch exists locally until it is explicitly pushed to a remote repository.  
Pushing feature branches allows other team members and automation systems to access ongoing work.

GitHub does not automatically receive local branches; they must be explicitly published.

---

## Technical Details

When a branch is pushed:
- A remote reference is created on GitHub
- The branch becomes visible in the repository
- Pull requests can be created from the branch

Tracking relationships link local branches to their remote counterparts.

---

## Commands Used

```bash
git push origin <branch-name>
git push -u origin <branch-name>
git branch -a 
```

**Result**

**Feature branch published to GitHub**

**Remote tracking established**

**Branch available for pull request creation**


**Publishing feature branches enables:**

* Early visibility of in-progress work

* Parallel development across teams

* Automated validation via CI pipelines

* Structured code review before integration

This workflow is foundational to modern GitHub-based collaboration.
