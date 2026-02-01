# Topic 8: Pull Requests and Code Review Workflow

## Objective

Introduce pull requests as the controlled mechanism for integrating changes into the main branch while enforcing review, validation, and quality gates.

---

## Concept

A pull request (PR) is a request to merge changes from one branch into another.  
It serves as the central collaboration and review mechanism in GitHub-based workflows.

Pull requests decouple development from integration, ensuring that code is reviewed and validated before becoming part of the main branch.

---

## Technical Details

A pull request includes:
- Source branch (feature branch)
- Target branch (typically `main`)
- Commit history and file diffs
- Discussion, review comments, and approvals
- Automated checks (CI)

GitHub tracks PR status independently of Git commits.

---

## Commands Used

```bash
git push origin <branch-name>
```

Pull requests are created and managed through the GitHub UI or GitHub API, not directly via Git CLI.

**Result**

* Changes proposed for integration

* Code review enabled

* CI and policy checks triggered

* Merge blocked until conditions are met


**Pull requests enforce:**

* Peer review and shared ownership

* Early defect detection

* Compliance with engineering standards

* Controlled integration into stable branches

This mechanism is mandatory in most enterprise DevOps environments.