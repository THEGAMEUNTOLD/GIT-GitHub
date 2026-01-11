### 1. Create `.gitignore`

In the root of your project, create a file called `.gitignore`:

```gitignore
# Ignore everything by default
*

# Except the Padding folder
!Padding/
```

 This tells Git: “ignore all files/folders except `Padding`.”

### 2. Re-initialize the repo (optional if you want a clean start)

Since you already added everything, it’s better to remove all cached files so `.gitignore` works properly:

```bash
git rm -r --cached .
```

> `--cached` removes files from Git index but keeps them on your local disk.

### 3. Add only what you want

Now add files according to your `.gitignore` rules:

```bash
git add .
```

> Only the `Padding` folder will be staged because everything else is ignored.

### 4. Commit changes

```bash
git commit -m "Add only Padding folder"
```

### 5. Push to GitHub

#### 5.1. If this is your first push:

```bash
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

> Replace `<your-repo-url>` with your GitHub repo link.

- After this, only `Padding` folder will exist in your GitHub repo.
You can check before pushing with:

```bash
git status
```

It should only show `Padding/` ready to commit.

#### 5.2 If this is not your first push:

```bash
git push -u origin main
```

Here’s what happens:
- git push → Pushes your commits to the remote repository.
- -u origin main → Sets the upstream branch so that in future you can just do git push without specifying origin main.