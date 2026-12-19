# Git & GitHub Guide

A quick reference for version control with Git and collaboration on GitHub.

## What is Git?
Git is a distributed version control system. It tracks changes to your files, lets you go back to earlier versions, and lets many people work on the same project without overwriting each other.

## What is GitHub?
GitHub is a cloud platform that hosts Git repositories. It adds collaboration features like pull requests, issues, code review, and CI/CD (GitHub Actions).

> **Git** is the tool. **GitHub** is the service built around it.

## Key Concepts
| Term | Meaning |
|------|---------|
| Repository | A project folder tracked by Git |
| Commit | A saved snapshot of your changes |
| Branch | An independent line of development |
| Merge | Combining one branch into another |
| Remote | A copy of the repo hosted elsewhere (e.g. GitHub) |
| Fork | Your personal copy of someone else's repo |
| Pull Request | A request to merge your changes into a project |

## Setup
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## Everyday Commands
```bash
git init                      # start a new repo
git clone <url>               # copy a remote repo
git status                    # see what changed
git add .                     # stage all changes
git commit -m "message"       # save a snapshot
git push origin main          # upload commits
git pull                      # download and merge updates
```

## Branching
```bash
git branch                    # list branches
git switch -c feature-name    # create and switch to a branch
git merge feature-name        # merge into current branch
git branch -d feature-name    # delete a branch
```

## Undoing Things
```bash
git restore <file>            # discard unstaged changes
git restore --staged <file>   # unstage a file
git revert <commit>           # undo a commit safely
git log --oneline             # view history
```

## Contributing Workflow
1. Fork the repository
2. Clone your fork
3. Create a branch: `git switch -c my-change`
4. Make changes and commit
5. Push to your fork
6. Open a Pull Request

## Good Commit Messages
- Use the present tense: "Add login form", not "Added login form"
- Keep the first line under 50 characters
- Make small, focused commits
