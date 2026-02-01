# Topic 12: Backup and Recovery with Git Reflog

## Objective

Use Git reflog as a safety mechanism to recover lost commits, branches, or accidental history rewrites during development.

---

## Concept

Git reflog records every movement of the `HEAD` pointer, including commits, resets, rebases, checkouts, and merges.

Unlike `git log`, reflog is local-only and tracks actions even if commits are no longer referenced by any branch.

---

## Technical Details

Reflog entries include:
- Commit hash
- Action performed
- Timestamp
- Reference position (HEAD@{n})

Reflog allows recovery from:
- Accidental `git reset --hard`
- Deleted branches
- Failed rebases
- Detached HEAD mistakes

Reflog entries expire over time but are retained long enough for recovery in active repositories.

---

## Commands Used

```bash
git reflog
git reset --hard HEAD@{n}
git checkout -b <branch-name> HEAD@{n}
```

**Recovery Scenarios**
**Recover Lost Commit**
```bash
git reflog
git reset --hard HEAD@{3}
```

**Recover Deleted Branch**
```bash
git reflog
git checkout -b recovered-branch HEAD@{5}
```

**Result**

* Lost work restored

* Repository state recovered

* No data loss despite destructive commands


**Reflog provides:**

* A safety net against human error

* Confidence to use advanced Git commands

* Fast recovery without backups

* Operational resilience in real-world workflows

Rely on reflog as a last-resort recovery tool.