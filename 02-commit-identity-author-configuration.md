# Topic 2: Commit Identity & Author Configuration

## Objective

Configure commit author identity to ensure accountability, traceability, and auditability of all changes made to the ForgeOps repository.

---

## Concept

Every Git commit permanently records metadata about the individual who created the change.  
This metadata becomes part of the immutable project history and is critical for collaboration, debugging, and compliance.

Git requires author identity to be configured before commits are created.

---

## Technical Details

Each commit object stores:

- Author name
- Author email
- Commit timestamp
- Parent commit reference(s)

Once a commit is created, this metadata cannot be changed without rewriting history.  
Incorrect or missing identity configuration leads to unreliable audit trails.

---

## Commands Used

```bash
git config --global user.name "Sachin M Machakanura"
git config --global user.email "sachin@example.com"
