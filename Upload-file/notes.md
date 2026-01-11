#  Chapter: Basic Git & GitHub Workflow (Step by Step)

## 1, `git init`

###  Purpose

This command creates a new Git repository in your current folder.

###  Explanation 

When you run `git init`, Git starts tracking your project.
It creates a hidden folder named `.git`, which stores all version history.

###  When to Use

Use this once when starting a new project.

###  Command Structure

```bash
git init
```

---

## 2. `git add .`  /  `git add "filename"`

###  Purpose

This command adds files to the staging area.

###  Explanation

Git works in three stages:

1. Working Directory (your files)
2. Staging Area (selected changes)
3. Repository (saved history)

`git add` moves files from working directory → staging area.

###  Two Ways to Use

####  Add ALL files

```bash
git add .
```

####  Add a specific file

```bash
git add index.html
```

###  Note

Nothing is saved permanently until you commit.

---

## 3. `git commit -m "first commit"`

###  Purpose

This command saves the staged changes permanently in Git history.

###  Explanation

A commit is like taking a snapshot of your project at a specific time.
The message explains what changes you made.

- Best Practice -> Always write clear and meaningful messages.

###  Command Structure

```bash
git commit -m "message"
```

###  Example

```bash
git commit -m "Initial project setup"
```

---

## 4. `git branch -M main`

###  Purpose

This command renames the current branch to `main.

###  Explanation

* Older Git used `master`
* GitHub now uses `main` by default

This command ensures your local branch matches GitHub.

###  Command Structure

```bash
git branch -M main
```

###  Note

`-M` means force rename, even if the branch exists.

---

##  `git remote add origin <URL>`

###  Purpose

This command connects your local repository to GitHub.

###  Explanation

* Remote = GitHub repository
* origin = default name for remote

It tells Git where to push your code online.

###  Command Structure

```bash
git remote add origin https://github.com/USERNAME/REPO-NAME.git
```

###  Example

```bash
git remote add origin https://github.com/THEGAMEUNTOLD/GIT-file-name.git
```

---

## 6. `git push -u origin main`

###  Purpose

This command uploads your code to GitHub.

###  Explanation

* `push` → send code to remote
* `origin` → GitHub repository
* `main` → branch name
* `-u` → sets default upstream

After this, you can simply use `git push`.

###  Command Structure

```bash
git push -u origin main
```
