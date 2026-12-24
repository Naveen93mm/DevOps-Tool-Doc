# Git & GitHub — Practical Training Guide

> Run the commands **one by one, in order**. Replace values inside `< >` with your own.

## Choose Your Practice Mode
- **Mode 1: Amazon Linux 2023.** Follow this guide as written.
- **Mode 2: Your own computer (Windows).** Download Git Bash from https://git-scm.com, install it and open **Git Bash**. Skip the two `sudo dnf` commands. All other commands are the same, and `nano` is included.


---

# Day 1 — Setup & First Commit

## 1. Install Git

Git is a tool that records every change in your project. We install it first and check that it works.

```bash
sudo dnf update -y
```
Updates the system packages (Amazon Linux only).

```bash
sudo dnf install git -y
```
Installs Git (Amazon Linux only).

```bash
git --version
```
Confirms Git is installed and shows its version.


## 2. Global Configuration

Git saves a name and email with every commit, so everyone knows who made the change. Global settings apply to all repositories of your OS user.

```bash
git config --global user.name "<username>"
```
Sets your name.

```bash
git config --global user.email "<usermail>"
```
Sets your email.

```bash
git config --global --list
```
Shows the global settings to verify them.


## 3. Create a Project and Initialize Git

We create a new project folder and tell Git to start tracking it.

```bash
mkdir ~/demo
```
Used to create a directory named `demo`.

```bash
cd ~/demo
```
Used to change into that directory.

```bash
git init .
```
Turns this folder into a Git repository.

```bash
git branch -M main
```
Names the current branch `main`.


## 4. Local Configuration

If one project needs a different name or email, set it locally. It applies only to this repository and overrides the global value.

```bash
git config --local user.name "<project-username>"
```
Sets the name for this project only.

```bash
git config --local user.email "<project-usermail>"
```
Sets the email for this project only.

```bash
git config user.name
```
Shows which name this project will use.


## 5. Create a File and Check Status

We create our first file. Git sees it but is not tracking it yet, so it is called *untracked*.

```bash
nano app.txt
```
Opens a new file in the nano editor.

Type this inside nano:
```text
line 1
```
Save and exit: press **Ctrl+X**, then **Y**, then **Enter**.

```bash
git status
```
Shows the current state of the repository.


## 6. Add and Commit

A change is saved in two steps: first add it to the **staging area**, then commit it to the **local repository**.

```bash
git add .
```
Adds the changes in this folder to the staging area.

```bash
git status
```
Shows that `app.txt` is ready to commit.

```bash
git commit -m "first commit"
```
Saves the staged changes with a message.


## 7. View History

The log is the list of all commits. Each commit has an ID, which we use later for reset and revert.

```bash
git log
```
Shows commit ID, author, date and message. Press `q` to exit.

```bash
git log --oneline
```
Shows each commit in one short line.


## 8. Restore a Deleted File

If you delete a tracked file by mistake, Git can bring it back.

```bash
rm app.txt
```
Deletes the file.

```bash
ls
```
Lists files; `app.txt` is gone.

```bash
git restore app.txt
```
Restores the deleted file.

```bash
ls
```
Confirms the file is back.


---

# Day 2 — Reset, Revert & GitHub

## 9. Edit Lines and Create More Commits

Reset and revert work on history, so we first create some. We add one line to the file and commit, then repeat.

```bash
nano app.txt
```
Opens the file. Add `line 2` below `line 1`.

Type this inside nano:
```text
line 1
line 2
```
Save and exit: press **Ctrl+X**, then **Y**, then **Enter**.

```bash
git add app.txt
```
Stages the edited file.

```bash
git commit -m "second commit"
```
Saves the second version.

```bash
nano app.txt
```
Opens the file again. Add `line 3`.

Type this inside nano:
```text
line 1
line 2
line 3
```
Save and exit: press **Ctrl+X**, then **Y**, then **Enter**.

```bash
git add app.txt
```
Stages the edited file.

```bash
git commit -m "third commit"
```
Saves the third version.

```bash
git log --oneline
```
Shows all three commits.


## 10. Soft Reset

**Situation:** you committed too early or wrote a wrong message. Soft reset removes the last commit but **keeps your changes** staged.

```bash
git reset --soft HEAD~1
```
Goes back one commit. You can use a log ID instead of `HEAD~1`.

```bash
git status
```
Shows the change is still staged.

```bash
git commit -m "third commit again"
```
Commits it again.


## 11. Hard Reset

**Situation:** the last change is not needed at all. Hard reset removes the commit **and the changes**. Use it carefully.

```bash
git reset --hard HEAD~1
```
Goes back one commit and discards the change.

```bash
cat app.txt
```
Displays the file; `line 3` is gone.


## 12. Revert

**Situation:** a wrong commit is already shared with your team. Revert makes a **new commit that undoes it**, so history is not removed.

```bash
nano bug.txt
```
Creates a file that we will treat as a mistake.

Type this inside nano:
```text
this is a bug
```
Save and exit: press **Ctrl+X**, then **Y**, then **Enter**.

```bash
git add bug.txt
```
Stages the file.

```bash
git commit -m "add bug"
```
Commits the mistake.

```bash
git revert HEAD --no-edit
```
Undoes the latest commit. Use a log ID to undo a specific commit.

```bash
git log --oneline
```
Shows both the bug commit and the revert commit.


## 13. Revert Without Auto-Commit

With `-n`, Git prepares the undo but does not commit. You can check it first.

```bash
nano temp.txt
```
Creates a temporary file.

Type this inside nano:
```text
temporary data
```
Save and exit: press **Ctrl+X**, then **Y**, then **Enter**.

```bash
git add temp.txt
```
Stages the file.

```bash
git commit -m "add temp"
```
Commits the file.

```bash
git revert -n HEAD
```
Undoes the commit in the staging area only.

```bash
git status
```
Shows `temp.txt` as deleted, ready to commit.

```bash
git commit -m "remove temp"
```
Commits the undo yourself.


## 14. Connect to GitHub and Push

GitHub stores your repository online. First create an **empty** repository on https://github.com (without a README). When asked for a password over HTTPS, use a **Personal Access Token**.

```bash
git remote add origin https://github.com/<user>/<repo>.git
```
Links your local repository to GitHub as `origin`.

```bash
git remote -v
```
Shows the remote URLs.

```bash
git push -u origin main
```
Uploads your commits; `-u` remembers this branch.


## 15. Pull

Pull brings the latest changes from GitHub to your computer.

```bash
git pull -r
```
Downloads changes and places your commits on top (rebase).


## 16. Change Remote URL

Use this when the repository is renamed or moved.

```bash
git remote set-url origin https://github.com/<user>/<repo>.git
```
Changes the remote URL.

```bash
git remote set-url --push origin https://github.com/<user>/<repo>.git
```
Changes only the push URL.

```bash
git remote -v
```
Verifies the URLs.


## 17. Clone

Clone downloads a full copy of a GitHub repository, including its history.

```bash
cd ~
```
Goes to the home directory.

```bash
git clone https://github.com/<user>/<repo>.git demo-clone
```
Copies the repository into `demo-clone`.

```bash
cd ~/demo
```
Returns to our project.


## 18. GitLab

GitLab works with the same Git commands. Create an empty project there first.

Profile: https://gitlab.com/Vidyaperamaiyan

```bash
git remote add gitlab https://gitlab.com/Vidyaperamaiyan/<repo>.git
```
Adds GitLab as a second remote.

```bash
git push -u gitlab main
```
Uploads your commits to GitLab.


---

# Day 3 — Branching & Merging

## 19. Create a Branch

A branch is a separate line of work. You can try a new feature in it without disturbing `main`.

```bash
git branch
```
Lists branches; `*` marks the current one.

```bash
git branch feature1
```
Creates a branch named `feature1`.

```bash
git branch
```
Confirms the new branch is listed.


## 20. Work in the Branch

We switch to the new branch, create a file and commit it there.

```bash
git checkout feature1
```
Switches to `feature1`.

```bash
nano feature.txt
```
Creates the feature file.

Type this inside nano:
```text
new feature
```
Save and exit: press **Ctrl+X**, then **Y**, then **Enter**.

```bash
git add feature.txt
```
Stages the file.

```bash
git commit -m "add feature"
```
Commits it in `feature1`.


## 21. Merge

When the feature is ready, we bring it into `main`. Merge always brings the named branch **into your current branch**.

```bash
git checkout main
```
Switches back to `main`.

```bash
ls
```
`feature.txt` is not here yet.

```bash
git merge feature1
```
Merges `feature1` into `main`.

```bash
ls
```
`feature.txt` is now in `main`.


## 22. Delete a Branch

After merging, the branch is no longer needed. You cannot delete the branch you are currently on.

```bash
git branch -d feature1
```
Deletes the merged branch (`-D` forces deletion of an unmerged one).


## 23. Create and Switch in One Step

This is a shortcut for creating a branch and moving into it.

```bash
git checkout -b feature2
```
Creates `feature2` and switches to it.

```bash
git branch
```
Shows that you are on `feature2`.

---

### End of Lab Document
