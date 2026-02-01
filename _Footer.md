## All Git commands

## Creating Snapshots

| Command | Description |
|--------|-------------|
| `git init` | Initialize a new Git repository |
| `git add file.js` | Stage a single file |
| `git add file1.js file2.js` | Stage multiple files |
| `git add *.js` | Stage files using a pattern |
| `git add .` | Stage all files in current directory |
| `git status` | Show full status |
| `git status -s` | Show short status |
| `git commit -m "message"` | Commit staged files with message |
| `git commit` | Open editor for commit message |
| `git commit -am "message"` | Commit tracked files without staging |
| `git rm file.js` | Remove file from working directory and index |
| `git rm --cached file.js` | Remove file from index only |
| `git mv old new` | Rename or move file |


## Viewing Changes & History

| Command | Description |
|--------|-------------|
| `git diff` | Show unstaged changes |
| `git diff --staged` | Show staged changes |
| `git log` | Show full commit history |
| `git log --oneline` | Show compact history |
| `git log --reverse` | Show commits oldest to newest |
| `git show <commit>` | Show a specific commit |
| `git show HEAD` | Show last commit |
| `git show HEAD~2` | Show commit two steps before HEAD |
| `git show HEAD:file.js` | Show file from last commit |

## Undoing & Restoring


| Command | Description |
|--------|-------------|
| `git restore --staged file.js` | Unstage file |
| `git restore file.js` | Discard local changes |
| `git restore file1.js file2.js` | Restore multiple files |
| `git restore .` | Discard all local changes |
| `git clean -fd` | Remove untracked files |
| `git restore --source=HEAD~2 file.js` | Restore file from earlier commit |

## Browsing & Filtering History


| Command | Description |
|--------|-------------|
| `git log --stat` | Show modified files per commit |
| `git log --patch` | Show code changes |
| `git log -3` | Show last 3 commits |
| `git log --author="Name"` | Filter by author |
| `git log --before="date"` | Commits before date |
| `git log --after="date"` | Commits after date |
| `git log --grep="text"` | Filter by commit message |
| `git log -S"text"` | Filter by code changes |
| `git log hash1..hash2` | Show commit range |
| `git log file.txt` | Commits touching file |
| `git log --pretty=format:"..."` | Custom log format |
| `git config --global alias.lg "log --oneline"` | Create alias |

## Debugging & Inspection


| Command | Description |
|--------|-------------|
| `git checkout <commit>` | Checkout a commit |
| `git checkout master` | Switch to master |
| `git bisect start` | Start bisect |
| `git bisect bad` | Mark bad commit |
| `git bisect good <commit>` | Mark good commit |
| `git bisect reset` | End bisect |
| `git shortlog` | List contributors |
| `git blame file.txt` | Show line authors |

## Tagging


| Command | Description |
|--------|-------------|
| `git tag v1.0` | Tag last commit |
| `git tag v1.0 <commit>` | Tag specific commit |
| `git tag` | List tags |
| `git tag -d v1.0` | Delete tag |

## Branching & Merging


| Command | Description |
|--------|-------------|
| `git branch name` | Create branch |
| `git checkout branch` | Switch branch |
| `git switch branch` | Alternative to checkout |
| `git switch -C branch` | Create and switch |
| `git branch -d branch` | Delete branch |
| `git log master..bugfix` | Commits in bugfix not in master |
| `git diff master..bugfix` | Compare branches |
| `git merge branch` | Merge branch |
| `git merge --no-ff branch` | Force merge commit |
| `git merge --squash branch` | Squash merge |
| `git merge --abort` | Abort merge |
| `git branch --merged` | Show merged branches |
| `git branch --no-merged` | Show unmerged branches |
| `git rebase master` | Rebase branch |
| `git cherry-pick <commit>` | Apply commit |

## Stashing


| Command | Description |
|--------|-------------|
| `git stash push -m "message"` | Create stash |
| `git stash list` | List stashes |
| `git stash show 1` | Show stash |
| `git stash apply 1` | Apply stash |
| `git stash drop 1` | Delete stash |
| `git stash clear` | Delete all stashes |

## Collaboration & Remotes


| Command | Description |
|--------|-------------|
| `git clone url` | Clone repository |
| `git fetch` | Fetch updates |
| `git pull` | Fetch and merge |
| `git push origin master` | Push branch |
| `git push` | Push current branch |
| `git push origin v1.0` | Push tag |
| `git push origin --delete v1.0` | Delete remote tag |
| `git branch -r` | List remote branches |
| `git branch -vv` | Show tracking branches |
| `git push -u origin branch` | Push and track |
| `git push -d origin branch` | Delete remote branch |
| `git remote` | List remotes |
| `git remote add upstream url` | Add remote |
| `git remote rm upstream` | Remove remote |

## Rewriting History


| Command | Description |
|--------|-------------|
| `git reset --soft HEAD^` | Remove commit, keep staged |
| `git reset --mixed HEAD^` | Unstage changes |
| `git reset --hard HEAD^` | Discard changes |
| `git revert <commit>` | Revert commit |
| `git revert HEAD~3..` | Revert multiple commits |
| `git reflog` | Show HEAD history |
| `git commit --amend` | Amend last commit |
| `git rebase -i HEAD~5` | Interactive rebase |