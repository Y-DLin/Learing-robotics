# 🖥️Git Learning
## 📗Learning Resources

- GitHub for beginners(https://www.youtube.com/playlist?list=PL0lo9MOBetEFcp4SCWinBdpml9B2U25-f)
## 📚Summary
1.Basic knowledge about Git\
2.Initial setup and commands\
3.Branches and Remote Repositories\
4.The GitHub workflow\
5.Creating Repository and uploading files\
6.Resolving Merge Conflicts\
7.Markdown and My GitHub Self-Introduction
## 💭Reflection
This was my first time learning a new subject **entirely in English**, so it took me a lot of time to overcome the language barrier. Many technical terms, such as repository, staging area and merge conflict, were new to me, and I often had to look them up before I could understand the commands.

I chose Git and GitHub because they are useful tools for **recording my learning path toward robotics**, so I wanted to learn them at the very beginning. Throughout the course, I wrote down my test results and the problems I met, such as the different output of git config and the merge conflicts I had to resolve manually. Making my own analogies, like treating the staging area as a “draft” and commits as “history,” helped me understand the concepts much better.

However, I still `don’t feel proficient enough to solve real-world problems` with Git and GitHub`. Knowing he commands is different from using them naturally in a project. Therefore, I plan to move on to other projects and practice Git and GitHub at the same time. In the future, I hope to use them to document my robotics projects, and to learn more advanced topics such as rebase and GitHub Actions.

`**My Git and GitHub learning notes**`
<img width="1250" height="1766" alt="Github_260905_000109" src="https://github.com/user-attachments/assets/30770a8a-7c65-4043-8137-85ced97b2fbf" />
<img width="1250" height="1766" alt="Github_260905_000109-2" src="https://github.com/user-attachments/assets/27c5da79-4c65-4ff3-aa88-2f9afc6c039f" />
<img width="1250" height="1766" alt="Github_260905_000109-3" src="https://github.com/user-attachments/assets/2f3efdc7-00a5-414b-ab76-530020bc7289" />


----------------------------------------------------------`The note below was made my Claude`----------------------------------------------------------


<h1 align="center">🛠️ Useful Git Commands</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/Markdown-000000?logo=markdown&logoColor=white" />
</p>

> A quick-reference cheat sheet built from my own Git and GitHub learning notes.

---

## 📖 Table of Contents

1. [Core Concepts](#-core-concepts)
2. [Setup](#-setup)
3. [Everyday Workflow](#-everyday-workflow)
4. [Branches](#-branches)
5. [Remote Repositories](#-remote-repositories)
6. [Pull Request and GitHub Flow](#-pull-request-and-github-flow)
7. [Resolving Merge Conflicts](#-resolving-merge-conflicts)
8. [Undo and Fix Mistakes](#-undo-and-fix-mistakes)
9. [Troubleshooting](#-troubleshooting)

---

## 💡 Core Concepts

| Git term | My analogy | Meaning |
|---|---|---|
| Working directory | Workspace | The folder where I edit files |
| Staging area | Draft | Changes I have prepared with `git add` |
| Local repository | History | Versions saved with `git commit` |
| Remote repository | Cloud (GitHub) | The online copy of my project |
| Branch | Parallel version | A separate line of work |
| Pull request | A request to merge | Ask to merge one branch into another |
| Merge | Combine | Integrate changes from different branches |

```
Workspace  ──add──▶  Draft  ──commit──▶  History  ──push──▶  GitHub
```

---

## ⚙️ Setup

| Command | Purpose |
|---|---|
| `git config --global user.name "Your Name"` | Set my name |
| `git config --global user.email "you@example.com"` | Set my email |
| `git config --list` | Check current settings |
| `git config -h` | Show available options |

> 📝 The output of `git config` can be different on each computer.

---

## 🔁 Everyday Workflow

| Command | Purpose |
|---|---|
| `git init` | Create a new repository in the current folder |
| `git status` | Check which files changed |
| `git add <file>` | Save one file to the staging area |
| `git add .` | Save all changes to the staging area |
| `git commit -m "message"` | Create a version with a message |
| `git log` | View the commit history |
| `git log --oneline` | View history in a short format |
| `git diff` | See what changed before staging |
| `git show <commit>` | See the details of one commit |

```bash
git status
git add .
git commit -m "Add my first note"
```

---

## 🌿 Branches

| Command | Purpose |
|---|---|
| `git branch` | List branches and show the current one |
| `git checkout -b <branch>` | Create a new branch and switch to it |
| `git switch <branch>` | Switch to another branch |
| `git switch -c <branch>` | Create and switch (newer alternative) |
| `git merge <branch>` | Merge a branch into the current branch |
| `git branch -d <branch>` | Delete a local branch |
| `git push origin --delete <branch>` | Delete a remote branch |

---

## ☁️ Remote Repositories

| Command | Purpose |
|---|---|
| `git clone <url>` | Copy a remote repository to my computer |
| `git remote -v` | Show the remote addresses |
| `git push origin <branch>` | Upload a branch to GitHub |
| `git pull origin main` | Download and merge the latest changes |
| `git fetch` | Download changes without merging |

---

## 🔀 Pull Request and GitHub Flow

```
Branch → Code → Commit → Pull Request → Review → Merge
```

```bash
git checkout -b add-notes        # 1. create a branch
# ...edit files...
git add .                        # 2. stage changes
git commit -m "Add notes"        # 3. commit
git push origin add-notes        # 4. upload the branch
```

Then go to GitHub, click **Compare & pull request**, review it, and click **Merge pull request**.

---

## ⚔️ Resolving Merge Conflicts

A conflict happens when the **same part of a file** is changed in different branches.

```bash
git pull origin main             # 1. bring in the latest changes
# 2. open the conflicting file and edit it by hand
git add <file>                   # 3. mark it as resolved
git commit -m "Resolve merge conflict"
```

What a conflict looks like inside a file:

```
<<<<<<< HEAD
my version
=======
their version
>>>>>>> main
```

Keep the lines I want, then delete the three marker lines (`<<<<<<<`, `=======`, `>>>>>>>`).

---

## ↩️ Undo and Fix Mistakes

| Command | Purpose |
|---|---|
| `git restore <file>` | Discard changes in the working directory |
| `git restore --staged <file>` | Remove a file from the staging area |
| `git commit --amend -m "new message"` | Fix the last commit message |
| `git revert <commit>` | Undo a commit by creating a new one (safe) |

> ⚠️ Be careful with `git reset --hard`. It permanently deletes uncommitted changes.

---

## 🧯 Troubleshooting

| Problem | Likely cause | What to do |
|---|---|---|
| `git add` does nothing | Wrong folder, or no changes | Run `pwd` and `git status` to check |
| `not a git repository` | No `git init` or wrong folder | Run `git init` or `cd` into the project |
| Push is rejected | Remote has newer commits | Run `git pull origin main` first |
| Merge conflict | Same lines edited in two branches | See the conflict section above |

> 💬 **Tip:** When something goes wrong, run `git status` first. It usually tells me what to do next.

---

