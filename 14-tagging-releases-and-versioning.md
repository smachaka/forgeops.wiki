# Topic 14: Tagging, Releases, and Versioning

## Objective

Use Git tags to mark stable release points in repository history and apply structured versioning for traceability and release management.

---

## Concept

A Git tag is a reference that points to a specific commit, typically representing a release or milestone.  
Tags provide a permanent, human-readable identifier for important states of the codebase.

Unlike branches, tags do not move.

---

## Technical Details

### Tag Types

#### Lightweight Tags
- Simple reference to a commit
- No metadata
- Suitable for local or temporary markers

#### Annotated Tags
- Stored as full Git objects
- Include tagger name, date, and message
- Cryptographically verifiable
- Preferred for production releases

---

## Commands Used

```bash
git tag
git tag -a v1.0.0 -m "Release v1.0.0"
git show v1.0.0
git push origin v1.0.0
git push origin --tags
```

**Versioning Strategy**

ForgeOps follows semantic versioning:

**MAJOR.MINOR.PATCH**


**MAJOR: Breaking changes**

**MINOR: Backward-compatible features**

**PATCH: Bug fixes and hotfixes**

**Result**

* Stable release points clearly identified

* Versions traceable to exact commits

* Easier rollback and deployment alignment


**Tagging enables:**

**Reliable release tracking**

**Auditable production deployments**

**Consistent CI/CD release triggers**

**Clear communication across teams**

Tags are mandatory in release workflows.