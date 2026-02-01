# Topic 6: Remote Repositories and GitHub Integration

## Objective

Understand the concept of remote repositories and integrate a local Git repository with GitHub to enable collaboration, backup, and centralized visibility.

---

## Concept

A remote repository is a version of a Git repository hosted on a network-accessible server.  
GitHub acts as a centralized collaboration platform while Git remains fully distributed.

Local repositories interact with remotes to:
- Share changes
- Synchronize work
- Enable collaboration through pull requests

---

## Technical Details

Each remote repository is identified by:
- A remote name (commonly `origin`)
- A fetch URL (used to download changes)
- A push URL (used to upload changes)

Git does not automatically synchronize with remotes; all interactions are explicit.

---

## Commands Used
```bash
git remote add origin <repository-url>
git remote -v
git push -u origin main
```


**Result**

* Local repository linked to a remote GitHub repository

* Main branch published to GitHub

* Upstream tracking established for future synchronization


**Using remote repositories enables:**

**Centralized visibility of code and history**

**Team collaboration without shared file systems**

**Backup and disaster recovery**

**Integration with automation systems such as CI pipelines**

This model scales from small teams to large distributed organizations.
