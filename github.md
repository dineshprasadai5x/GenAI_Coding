# Git Commands & Workflow Guide

## Basic Status & Changes

| Command | Purpose |
|---------|---------|
| `git status` | Check what changed in your working directory |
| `git diff` | See line-by-line changes in unstaged files |
| `git diff --staged` | View changes that are staged for commit |

## Staging & Committing

| Command | Purpose |
|---------|---------|
| `git add .` | Stage all changes for commit |
| `git add <file>` | Stage specific file |
| `git commit -m "Message"` | Commit staged changes with message |
| `git commit -am "Message"` | Stage + commit tracked files in one step |

## Pushing & Pulling

| Command | Purpose |
|---------|---------|
| `git push` | Push commits to remote repository |
| `git pull` | Fetch and merge remote changes |
| `git push origin <branch>` | Push specific branch to remote |

## Branching

| Command | Purpose |
|---------|---------|
| `git branch` | List local branches |
| `git branch <branch-name>` | Create new branch |
| `git checkout <branch-name>` | Switch to branch |
| `git checkout -b <branch-name>` | Create and switch to new branch |
| `git merge <branch-name>` | Merge branch into current branch |

## Viewing History

| Command | Purpose |
|---------|---------|
| `git log` | View commit history |
| `git log --oneline` | Compact commit history |
| `git log --graph --oneline --all` | Visual branch history |
| `git show <commit-id>` | Show specific commit details |

## Undoing Changes

| Command | Purpose |
|---------|---------|
| `git restore <file>` | Discard changes in working directory |
| `git reset HEAD <file>` | Unstage file |
| `git revert <commit-id>` | Create new commit that undoes changes |
| `git reset --hard <commit-id>` | Go back to specific commit (⚠️ dangerous) |

## Remote Management

| Command | Purpose |
|---------|---------|
| `git remote -v` | Show all remote repositories |
| `git remote add origin <url>` | Add remote repository |
| `git clone <url>` | Clone a repository |

---

## 🎮 Useful Keys Inside Git Diff/Log Screen

| Key | Action |
|-----|--------|
| `q` | Quit the viewer |
| `Space` | Scroll down one page |
| `b` | Scroll up one page |
| `g` | Go to top |
| `G` | Go to bottom |
| `/word` | Search for text |
| `n` | Go to next search result |
| `N` | Go to previous search result |

---

## 💡 Pro Tips

- **Commit often**: Small, focused commits are easier to review and revert
- **Use meaningful messages**: Write clear commit messages describing what changed and why
- **Check before push**: Always run `git status` and `git diff` before pushing
- **Branch naming**: Use prefixes like `feature/`, `bugfix/`, `hotfix/` for clarity
- **Pull regularly**: Keep your local branch updated with `git pull`
- **Stash changes**: Use `git stash` to temporarily save changes when switching branches
