## 1. Create a File

> “To create a new file, you tell the system: ‘Make me a file with this name at this location.’”

Command Structure (PowerShell / Terminal style):

```powershell
New-Item <path-to-file> -ItemType File -Force
```

Replace:

* `<path-to-file>` → path and name of your file, e.g., `part-2\.gitignore`
* `-Force` → creates it even if a file exists

Example:

```powershell
New-Item C:\Projects\part-2\.gitignore -ItemType File -Force
```

---

## 2. Delete a File or Folder

> “To remove something, you tell the system: ‘Delete this file or folder, and all its contents if it’s a folder.’”

Command Structure: 

```powershell
Remove-Item <path-to-file-or-folder> -Recurse -Force
```

Replace:

* `<path-to-file-or-folder>` → the file or folder you want to remove
* `-Recurse` → deletes everything inside a folder
* `-Force` → ignores warnings

Example:

```powershell
Remove-Item C:\Projects\part-2\.git -Recurse -Force
```

## 3. Open a File in Editor


> “To edit a file, you ask your editor to open it.”

Command Structure:

```powershell
code <path-to-file>
```

Replace:

* `<path-to-file>` → any file you want to open in VSCode

Example:

```powershell
code C:\Projects\part-6\.gitignore
```

> Tip: You can replace `code` with `notepad` or any editor.

## 4. List Files in a Folder

> “To see the contents of a folder, you ask the system: ‘Show me what’s inside.’”

Command Structure: 

```powershell
ls <path-to-folder>
```

Replace:

* `<path-to-folder>` → the folder you want to see

- Example:

```powershell
ls C:\Projects\part-6\.git
```

## 5️. Change Directory (Move to a Folder)

> “To work in a folder, you first move into it.”

Command Structure:

```powershell
cd <path-to-folder>
```

Replace:

* `<path-to-folder>` → the folder you want to enter

Example:

```powershell
cd "C:\Users\Bharat\Projects"
```

## 6.  Check Git Status

> “To see what Git knows about your files, ask: ‘Which files are untracked, staged, or modified?’”

Command Structure:

```bash
git status
```

> No replacement needed — it works in any Git repository.
