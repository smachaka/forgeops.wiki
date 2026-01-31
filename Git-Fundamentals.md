## Git Introduction and Git installation

Git is a distributed version control system (VCS) used to track changes in source code during software development. It helps developers collaborate, manage different versions of code, and roll back to previous states if needed.



<img width="702" height="492" alt="image" src="https://github.com/user-attachments/assets/7d8fa5c4-b516-4cef-a85a-bcb22544cfb0" />



**Collaboration:** Multiple developers can work together and merge changes easily.
**History Tracking:** Revert to previous versions whenever needed.
**Branching & Merging:** Develop features separately and merge them safely.
**Distributed Development:** Each developer has a full copy of the repo.
**Incremental Changes:** Stores snapshots of the entire tree and optimizes storage internally using compression and delta encoding.

**Core Concepts of Git**
Before using Git, it is important to understand some of its core concepts. These concepts will help you get started and make it easier to work with Git in real-world scenarios.

**1. Repositories**
A repository (or repo) is a storage space where your project files and their history are kept. There are two types of repositories in Git:

**Local Repository:** A copy of the project on your local machine.
**Remote Repository:** A version of the project hosted on a server, often on platforms like GitHub, GitLab, or Bitbucket.



<img width="650" height="428" alt="image" src="https://github.com/user-attachments/assets/417a8876-5847-43b0-b154-439b6abe7fa7" />



**2. Commits**
A commit is a snapshot of your project at a specific point in time. Each commit has a unique identifier (hash) and includes a message describing the changes made. Commits allow you to track and review the history of your project.



<img width="856" height="561" alt="image" src="https://github.com/user-attachments/assets/25a21590-be8c-4070-846f-8592cda489fa" />



**3. Branches**

Branches allow developers to work on separate tasks without affecting the main codebase. Common branch types include:



<img width="755" height="456" alt="image" src="https://github.com/user-attachments/assets/aca98134-3841-4683-a1d1-a90395925b80" />



**Main (or Master) Branch:** The stable version of the project, usually production-ready.
**Feature Branch:** Used for developing new features or bug fixes.



<img width="806" height="231" alt="image" src="https://github.com/user-attachments/assets/60f82992-8e62-479a-b0c2-b7d15ed969fe" />



**4. Merging**
Merging is the process of integrating changes from one branch into another. It allows you to combine the work done in different branches and resolve any conflicts that arise.



<img width="699" height="452" alt="image" src="https://github.com/user-attachments/assets/bc36a50c-9690-419d-96ea-3eba396077fe" />



**5. Cloning**
Cloning a repository means creating a local copy of a remote repository. This copy includes all files, branches, and commit history.


**6. Pull and Push**
**Pull:** Fetches updates from the remote repository and integrates them into your local repository.
**Push:** Sends your local changes to the remote repository, making them available to others.



<img width="688" height="406" alt="image" src="https://github.com/user-attachments/assets/0c194a9a-4888-42cc-82b7-e7425acb5668" />



**The Three States (The Staging Area)**
In Git, your files can be in one of three main states. Understanding this is key to understanding how Git works:

**Working Directory**: This is your project folder with all the files you are currently working on. Any changes you make here are not yet tracked by Git.
**Staging Area (or Index)**: This is an intermediate area where you list the specific changes you want to include in your next "snapshot" or commit. You use the git add command to move changes from your working directory to the staging area.
**Repository (.git directory)**: This is where Git permanently stores the snapshots (commits) of your project. You use the git commit command to save the staged changes into the repository.

This three-step process (modify -> add -> commit) gives you precise control over what gets saved in your project's history.

**Basic Git Commands**
Git commands are important for navigating and controlling your project repository. These commands help you manage files, track changes, and collaborate with others.

| Command | Description |
|--------|-------------|
| `git status` | Shows the current status of the repository — staged, unstaged, and untracked files. |
| `git add <file-name>` | Stages a specific file for commit. Use `git add .` to stage all changes. |
| `git commit -m "message"` | Commits the staged changes with a descriptive commit message. |
| `git branch <branch-name>` | Creates a new branch with the given name. |
| `git checkout <branch-name>` | Switches to the specified branch. |
| `git merge <branch-name>` | Merges changes from the given branch into the current branch. |
| `git push origin <branch-name>` | Pushes the local branch changes to the remote repository. |
| `git pull origin <branch-name>` | Fetches and merges changes from the remote repository into the local branch. |
| `git log` | Displays the commit history for the current branch. |


**Git Workflow**



<img width="744" height="497" alt="image" src="https://github.com/user-attachments/assets/c02399a7-c837-457e-9726-d11dac4c0ed5" />



Git workflows define how developers should use Git in a structured and efficient manner.

**1. Clone the Repository**
`git clone git@github.com:username/repository.git`

**2. Create and Switch to a New Branch**
`git checkout -b feature-branch`

**3. Make Changes and Stage Them**
`git add <file-name>`

**4. Commit the Changes**
`git commit -m "Add new feature"`

**5. Push the Changes**
`git push origin feature-branch`

**6. Create a Pull Request:** After pushing your changes, create a pull request on GitHub to merge the feature branch into the main branch.

**7. Update your Local Repository**
`git checkout main`
`git pull origin main`

**8. Delete Feature Branch:**
`git branch -d feature-branch`
`git push origin --delete feature-branch`

Git is a crucial tool for modern software development and DevOps. Mastering Git setting up repos, using branches, and managing code enables efficient collaboration and a streamlined, scalable workflow.

**Git Hosting**
Git Hosting stores your Git repositories on a remote server, enabling collaboration, backup, pull requests, CI/CD, and even website hosting, while Git manages changes locally.

**1. GitHub**

GitHub is a cloud-based Git hosting platform owned by Microsoft, popular for open-source projects and beginner developers. It provides a complete environment for version control, collaboration, and deployment.

Unlimited public and private repositories
Pull requests and code reviews for team collaboration
GitHub Pages for hosting static websites
Automation and CI/CD with GitHub Actions

**2. GitLab:**

GitLab is a complete DevOps platform offering Git repository hosting along with built-in CI/CD, issue tracking, and project management tools. It is ideal for teams and enterprises looking to automate workflows and manage code efficiently.

* a. Public and private repositories
* b. Built-in CI/CD pipelines for automation
* c. Issue tracking and project management
* d. Option for self-hosting for full control and privacy.

**3. Bitbucket:**

Bitbucket is a Git hosting platform by Atlassian, designed for private repositories and team collaboration. It is ideal for small teams or companies seeking a secure environment with tight integration to project management tools.

* Private and public repositories
* Bitbucket Pipelines for CI/CD automation
* Integration with Jira and Trello
* Secure and collaborative environment for teams.

**Download and Installation**
Git is available for all major operating systems.
| Operating System | Installation Method |
|------------------|---------------------|
| Windows | Download the official installer from https://git-scm.com/downloads/win and use the default installation settings. |
| macOS | Install via Homebrew: `brew install git` or install Xcode Command Line Tools using `xcode-select --install`. |
| Linux (Debian/Ubuntu) | Use the package manager: `sudo apt update && sudo apt install git -y`. |
| Linux (Fedora/RHEL) | Use the package manager: `sudo dnf install git`. |

Verify Installation:

`git --version`

<img width="425" height="89" alt="image" src="https://github.com/user-attachments/assets/c392b999-7baa-428a-b08b-9fd075c389f9" />


After Proper installation,

Action: Set your Name and Email
# Set your full name
`git config --global user.name "Your Name"`
 
# Set your email address (use your GitHub email)
`git config --global user.email "your.email@example.com"`

Action: Set Default Branch Name

Modern Git uses main as the default branch name (replacing the older master convention):

`git config --global init.defaultBranch main`

Action: Set Default Editor

# Use your preferred editor (vim, nano, code, etc.)
`git config --global core.editor "code --wait"`  # VS Code
# or
`git config --global core.editor "nano"`  # Nano

Action: Verify your Configuration

`git config --list`

**Setting Up GitHub**

Create Account: Go to github.com and sign up

Set Up SSH (Recommended): This allows you to push/pull without entering passwords

Generate SSH Key:
`ssh-keygen -t ed25519 -C "your.email@example.com"`
# Press Enter to accept default location
# Enter a passphrase (or leave blank)

**Add SSH Key to GitHub:**

# Copy your public key
`cat ~/.ssh/id_ed25519.pub`

Go to GitHub → Settings → SSH and GPG keys → New SSH key → Paste the key

**Test Connection:**

`ssh -T git@github.com`
# Should say: "Hi username! You've successfully authenticated"


## Github introduction and installation 
GitHub is a web-based platform built around Git that enables version control, collaboration, and project management for software development teams.

* Git performs version control by tracking and managing code changes.
* GitHub hosts Git repositories and provides collaboration tools.
* Supports team collaboration, code reviews, and remote contributions.
* Offers free and paid plans for individuals and organizations.
* Features of GitHub

**The below are key features of GitHub:**

**1. Version Control**
GitHub is a web-based platform that hosts Git repositories and supports collaborative software development.

* Git handles version control by tracking code changes.
* GitHub hosts repositories and enables team collaboration.
* Branches allow parallel development without affecting the main branch.
* Pull requests support code review and merging.

**2. Repositories**
In GitHub, a repository is a central place where a project’s code and related files are stored and managed.

* Hosts project files and folders on GitHub.
* Maintains the complete change history using Git.
* 1. Can be public or private.

**3. Branches**
Branches in GitHub allow developers to work on changes independently without affecting the main branch.

* Support parallel work on features or fixes.
* Keep the main branch stable.
* Changes are merged after completion.

**4. Pull Requests**
Pull requests allow developers to propose and review changes before merging them into the main branch.

**Used to propose changes to a repository.**
**Enable code review before merging.**
**Allow discussion and feedback on changes.**
**Help maintain code quality.**

**5. Issues and Project Management**
GitHub Issues and project boards help manage tasks and track project progress.

* Track bugs, features, and tasks using Issues.
* Organize and monitor work with project boards.

**6. Actions and Automation**
GitHub Actions automate development workflows directly from a repository.

* Automate tasks like testing, building, and deployment.
* Improve productivity and workflow consistency.

**Getting Started with GitHub**

**Step 1: Creating a GitHub Account**
Go to github.com and enter the required user credentials asked on the site and then click on the SignUp for GitHub button.

**Step 2: Creating a Repository**
To create a new repository on GitHub, follow these steps:

* Go to GitHub and log in.
* Click the "+" icon in the upper right corner and select "New repository."
* Enter a repository name and description.
* Choose whether the repository will be public or private.
* Click "Create repository."

<img width="694" height="471" alt="image" src="https://github.com/user-attachments/assets/30b8770a-42d6-4e39-9b06-1a14fc340e82" />


**Upload Existing Repository to GitHub**
Upload a local Git repository to GitHub by connecting it to a remote repository and pushing the code.

Install Git and select “Run Git from Windows Command Prompt” (or use Git Bash)

* Open Terminal (macOS) or Command Prompt (Windows/Linux)
* Navigate to the project directory
* Initialize the directory as a Git repository
`git init `
* A new .git folder is created in the directory which is by default hidden.
* Add the files in your new local repository. This stages them for the first commit.
`git add .`

**Commit the files that you've staged in your local repository.**
`git commit -m "First commit"`
At the top of the GitHub repository's Quick Setup page, click on the icon shown and copy the remote repository URL.



<img width="1886" height="811" alt="image" src="https://github.com/user-attachments/assets/7642fe0d-0e86-468c-b522-3c4c064436d3" />


**Add the remote repository URL to link your local repository with GitHub:**
`git remote add origin <remote-repository-URL>`

**Verify the configured remote URL:**
`git remote -v`

**Push the local repository to GitHub:**
`git branch -M main`
`git push -u origin main`

**Download changes from a remote repository to your local repository using:**
`git pull`


**Difference between Git and GitHub**
The below table helps understand the difference between Git and GitHub:

| Git | GitHub |
|----|--------|
| Git is a distributed version control system (DVCS). | GitHub is a web-based platform that hosts Git repositories. |
| Tracks changes made to the code by developers. | Provides tools for issues, pull requests, and code reviews. |
| Works on the command-line interface (CLI). | Provides a web-based graphical interface. |
| Runs on a developer’s local machine. | Acts as a remote hosting service. |
| Allows committing changes, creating branches, and merging code locally. | Enables collaboration by allowing developers to pull and push code remotely. |

