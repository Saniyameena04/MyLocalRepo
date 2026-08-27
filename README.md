# This is my new LocalRepo 
# 📘 My Git Learning Notes

*A personal reference doc — compiled while learning Git for the first time.*
*Sources: my own Q&A practice + [GitHub's official Git Guides](https://github.com/git-guides)*

---

## 1. What is Git?

Git is a **version control system** — it tracks changes to your files over time, so you can save snapshots of your work (commits), go back to older versions, and collaborate with others without overwriting each other's work.

---

## 2. Installing Git

You likely already have Git if `git version` works in your terminal. If not:

| OS | How to install |
|---|---|
| **Windows** | Download from [git-scm.com](https://git-scm.com/download/win) or [gitforwindows.org](https://gitforwindows.org/). Run the installer → follow the wizard → confirm with `git version` in Command Prompt or Git Bash. |
| **Mac** | Usually pre-installed. If not: `brew install git` (via Homebrew) or download from [git-scm.com](https://git-scm.com/download/mac). |
| **Linux (Debian/Ubuntu)** | `sudo apt-get update` then `sudo apt-get install git-all` |
| **Linux (Fedora)** | `sudo dnf install git-all` |
| **GitHub Desktop** | Installing it also installs Git + gives you a GUI. |

Verify anytime with:
```bash
git version
```

---

## 3. The Basic Git Workflow

This is the mental model to keep in mind — three "zones" your files move through:

```mermaid
flowchart LR
    A[Working Directory<br/>edit files] -->|git add| B[Staging Area<br/>ready to commit]
    B -->|git commit| C[Local Repository<br/>.git history]
    C -->|git push| D[Remote Repository<br/>e.g. GitHub]
    D -->|git pull / fetch| A
```

**In plain words:**
1. You edit files → they sit in your **working directory**.
2. `git add` moves changes to the **staging area** (a holding zone for what you want to commit).
3. `git commit` saves a permanent snapshot into your **local repo** (`.git` folder).
4. `git push` uploads your local commits to the **remote repo** (GitHub).
5. `git pull` / `git fetch` bring down changes made by others.

---

## 4. Core Commands (the ones I use daily)

| Command | What it does |
|---|---|
| `git init` | Turns the current folder into a new Git repository (creates a hidden `.git` folder). |
| `git clone <url>` | Downloads a copy of an existing remote repo to your machine. |
| `git status` | Shows what's changed — modified / staged / untracked files. |
| `git add <file>` | Stages a file (or `git add .` for everything) so it's ready to commit. |
| `git commit -m "message"` | Saves the staged changes as a snapshot with a description. |
| `git push` | Uploads local commits to the remote repo. |
| `git pull` | Downloads + merges remote changes into your local branch. |
| `git branch` | Lists / creates / deletes branches. |
| `git checkout <branch>` | Switches branches or restores files. |
| `git merge <branch>` | Combines another branch's changes into your current branch. |

---

## 5. Useful / Advanced Commands

| Command | What it does |
|---|---|
| `git log` | Shows commit history. |
| `git diff` | Shows exact line-by-line differences between commits/branches/working directory. |
| `git reset` | Undoes commits or unstages files. |
| `git stash` | Temporarily shelves uncommitted changes without committing them. |
| `git rebase` | Reapplies your commits on top of another base — used for a cleaner, linear history. |

---

## 6. `git commit` — what actually happens

Example from my own terminal:
```bash
git commit -m "Add new file and a paragraph in existing file"
```
Output:
```
[main 618ee9c] Add new file and a paragraph in existing file
 2 files changed, 1 insertion(+)
 create mode 100644 demo1.html
```

**Reading the output:**
- `2 files changed` → one new file (`demo1.html`) + edits in an existing file.
- `1 insertion(+)` → one line/paragraph was added.
- `create mode 100644 demo1.html` → a brand-new file was added with standard read/write permissions.

Then `git status` confirms:
```
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)
```
This means: the commit exists **locally only** — it hasn't reached GitHub yet. Running `git push` sends it there.

---

## 7. `git push origin main` — breaking it down

```bash
git push origin main
```

| Part | Meaning |
|---|---|
| `git push` | Send local commits to a remote repo. |
| `origin` | The nickname Git uses for "the remote repo I cloned from / connected to" (usually GitHub). |
| `main` | The branch being pushed (the modern default branch name, replacing the old `master`). |

**Meaning as a sentence:** *"Take my local `main` branch and upload it to the remote called `origin`."*

**Useful variations:**
- `git push -u origin main` → sets `origin/main` as the default upstream, so afterwards you can just type `git push`.
- `git push --force origin main` → ⚠️ overwrites remote history — dangerous, use with caution.
- `git push --all origin` → pushes *all* local branches.

**Common errors:**
- *Non-fast-forward error* — someone else pushed changes before you. Fix: `git pull origin main`, resolve any conflicts, then push again.
- *Blocked push* — GitHub can block a push if it detects secrets (API keys etc.) in the commit.

**Safe workflow:**
```
git commit -m "message"   →   git pull origin main   →   git push origin main
```

---

## 8. Understanding `origin` (fetch vs push)

Running `git remote -v` often shows:
```
origin  https://github.com/user/repo.git (fetch)
origin  https://github.com/user/repo.git (push)
```

This is **not a duplicate** — Git separates the two directions of communication with a remote:
- **(fetch)** → the URL used when you `git fetch` / `git pull` (downloading updates).
- **(push)** → the URL used when you `git push` (uploading your commits).

They usually point to the same URL, but *can* be set differently (e.g., fetch from a read-only mirror, push to a write-access repo).

To change them:
```bash
git remote set-url origin <new-url>          # changes fetch URL
git remote set-url --push origin <new-url>   # changes push URL only
```

---

## 9. Hidden Files on Windows (my troubleshooting notes)

Since `.git`, `.gitignore`, and `.gitattributes` are all "dot files," Windows treats them as hidden. Notes from my own trial-and-error:

| Command | What it shows |
|---|---|
| `dir /a` | **All** files and folders, including hidden/system ones — this is the one that actually reveals `.git`. |
| `dir /a:h` | Only hidden files. |
| `dir /a:s` | Only system files. |
| `attrib *` | Attributes of files **in the current folder only** (won't show folders like `.git`, and shows nothing if the folder has no regular files yet). |
| `attrib *.* /s /d` | Attributes of files **and folders**, including subdirectories (`/s`) and directories (`/d`). |
| File Explorer | View tab → check **Hidden items**. |

**Key lesson I learned:** `attrib *` and `attrib *.*` only match *files*, not folders — so right after `git init` (when the repo has no tracked files yet, just the hidden `.git` folder), both commands correctly report `File not found`, because there's nothing file-shaped to match yet. `dir /a` is the reliable way to actually see the `.git` folder.

---

## 10. Quick Reference: Typical Session

```bash
# one-time setup
git init                        # or: git clone <url>

# every time you make changes
git status                      # see what changed
git add .                       # stage everything
git commit -m "describe change" # save a snapshot
git pull origin main            # get latest remote changes first
git push origin main            # upload your commits
```

---

## 11. Handy Official Resources

- Git Guides home: https://github.com/git-guides
- Install Git: https://github.com/git-guides/install-git
- `git init`: https://github.com/git-guides/git-init
- `git clone`: https://github.com/git-guides/git-clone
- `git add`: https://github.com/git-guides/git-add
- `git commit`: https://github.com/git-guides/git-commit
- `git remote`: https://github.com/git-guides/git-remote
- `git status`: https://github.com/git-guides/git-status
- `git pull`: https://github.com/git-guides/git-pull
- `git push`: https://github.com/git-guides/git-push

---

*Last updated: this file is meant to be added to as I keep learning — feel free to append new sections (branching, merging, conflict resolution, rebasing, `.gitignore` rules, etc.) as I go.*