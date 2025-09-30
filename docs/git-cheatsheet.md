#Git Cheatsheet

##  Git Basics
| Command | Meaning | Why it’s Important |
|---------|----------|---------------------|
| `git init` | Initialize a new Git repository | Start tracking a project with Git |
| `git status` | Show changes in working directory | Check what’s staged/unstaged/untracked |
| `git add <file>` | Stage file(s) for commit | Prepares changes to be saved |
| `git add .` | Stage all changes | Quick way to stage everything |
| `git commit -m "msg"` | Save staged changes to repo | Creates a snapshot of project history |
| `git log` | View commit history | See history of changes and authors |
| `git diff` | Show changes not yet staged/committed | Understand what has changed |

---

##  Branching & Merging
| Command | Meaning | Why it’s Important |
|---------|----------|---------------------|
| `git branch` | List branches | See available branches |
| `git branch <name>` | Create new branch | Work on a new feature without touching main code |
| `git checkout <branch>` | Switch to a branch | Move between versions of your project |
| `git checkout -b <branch>` | Create + switch branch | Faster way to start working on new branch |
| `git merge <branch>` | Merge a branch into current branch | Combine feature branch into main |
| `git branch -d <branch>` | Delete a branch | Clean up after merge |
| `git log --oneline --graph --all` | Visualize branches & commits | Helps in understanding project history |

---

## Remote Repositories (GitHub)
| Command | Meaning | Why it’s Important |
|---------|----------|---------------------|
| `git remote -v` | Show remote repos | Confirm GitHub connection |
| `git remote add origin <URL>` | Connect local repo to GitHub | First step to push code online |
| `git push -u origin main` | Push main branch to GitHub | Upload code for the first time |
| `git push` | Push new commits | Keep GitHub updated |
| `git pull` | Download + merge changes from GitHub | Sync with remote repository |
| `git clone <URL>` | Download repo from GitHub | Start working on someone else’s project |

---

## Collaboration (GitHub Workflow)
| Command | Meaning | Why it’s Important |
|---------|----------|---------------------|
| `git checkout -b feature-x` | Create feature branch | Work independently without breaking main |
| `git push origin feature-x` | Push branch to GitHub | Share branch for collaboration |
| **Pull Request (PR)** | (Done on GitHub UI) | Request to merge your changes into main |
| `git fetch` | Download remote branches | Update local repo with new branches |
| `git pull origin main` | Update local branch | Avoid conflicts before merging |

---

## Conflict Resolution
| Command | Meaning | Why it’s Important |
|---------|----------|---------------------|
| (manual edit) | Fix conflict markers `<<<<<<< >>>>>>>` | Decide which changes to keep |
| `git add <file>` | Mark file as resolved | Required after editing conflicts |
| `git commit -m "Resolved conflict"` | Save resolved version | Completes the merge |

---

## Tags & Releases
| Command | Meaning | Why it’s Important |
|---------|----------|---------------------|
| `git tag v1.0` | Create lightweight tag | Mark a specific commit (versioning) |
| `git tag -a v1.0 -m "Release v1.0"` | Annotated tag | Better documentation for releases |
| `git push origin v1.0` | Push tag to GitHub | Share release with others |
| `git push origin --tags` | Push all tags | Publish multiple versions |

---

## Undoing Changes
| Command | Meaning | Why it’s Important |
|---------|----------|---------------------|
| `git restore <file>` | Undo unstaged changes | Revert file to last commit |
| `git checkout <commit> -- <file>` | Restore file from older commit | Get back an older version |
| `git reset --soft <commit>` | Move HEAD but keep changes staged | Undo commits but keep work |
| `git reset --hard <commit>` | Discard changes completely | Reset project to clean state |

