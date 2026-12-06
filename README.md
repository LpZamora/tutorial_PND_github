# Git and GitHub Tutorial (Windows)

This tutorial for the PND lab covers the basic Git workflow using **Git Bash** on Windows and **GitHub**.

## 0\. Download Git from the "Centre logiciel"

![centre logiciel](screenshots/1.png)

## 1\. Create a GitHub account

1. Go to [https://github.com](<https://github.com>).
2. Click **Sign up** and create an account. Use an email address you are comfortable having associated with public commits.
3. Verify your email address.
4. send your GitHub handle on Discord so that you get added to the PND private repositories

## 2\. Connect Git Bash to GitHub

Open `GitBash.exe` (e.g. search for `Git Bash` in the Windows search bar or go to `C:\Program Files\Git`). From now on everything will happen here:


![git bash interface](screenshots/2.png)


First, configure your Git identity:

```bash
git config --global user.name "Your Name" # Will be public
git config --global user.email "your_email@example.com" # Your GitHub email
```

### Set up SSH authentication (recommended)

This only needs to be done once per computer and GitHub account.

Generate an SSH key:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com" # Same email
```

Press Enter to accept the default file location. You can optionally set a passphrase.

Display your public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

1. Copy the displayed key.
2. On GitHub, go to **Settings → SSH and GPG keys**.
3. Click **New SSH key**, paste the key and save.

Test the connection:

```bash
ssh -T git@github.com
```

You should receive a successful authentication message.

**Important:** Use SSH rather than HTTPS when cloning or connecting repositories. This allows Git to authenticate using the SSH key configured above, without requiring you to authenticate separately for each operation.

## 3\. Create or Clone a repository

Navigate to the directory where you want to store the project:

```bash
cd /c/Users/YourName/Documents/git_code
```

### To create a new repository first
**On GitHub**

1. Click the **+** icon in the top-right corner.
2. Select **New repository**.
3. Enter a repository name.
4. Choose **Public** or **Private**.
5. Click **Create repository**.

### To clone
On GitHub:

1. Open the repository you want to clone.
2. Click the green **Code** button.
3. Select the **SSH** tab (not HTTPS).
4. Copy the repository URL.

Clone the repository:

```bash
git clone git@github.com:username/repository.git
```

Enter the project directory:

```bash
cd repository
```

## 4\. Pull the latest changes

Before modifying files, make sure your local repository is up to date:

```bash
git pull
```

This downloads and integrates the latest changes from the remote repository.

## 5\. Make a change

Open the project files using your preferred editor and make a modification.

Check the repository status:

```bash
git status
```

This displays modified, deleted and untracked files.

To see the actual changes:

```bash
git diff
```

## 6\. Add and commit changes

Add the modified files to the staging area:

```bash
git add .
```

Alternatively, add a specific file:

```bash
git add filename.m
```

Check the staging status:

```bash
git status
```

Commit the changes with a descriptive message:

```bash
git commit -m "Describe the changes made"
```

## 7\. Push changes to GitHub

Upload your local commit to GitHub:

```bash
git push
```

Your changes should now be visible in the GitHub repository.


### Typical workflow

```bash
git pull
# Make changes
git status
git add .
git commit -m "Describe changes"
git push
```

### `.gitignore` file

A `.gitignore` file specifies which files and directories Git should ignore. Very important as some files can cause problems (e.g. google drive) and some are too large for github (e.g. .set). Also note that some file format cannot be easily track changed (e.g. docx). These would typically be excluded from the gitignore depending on what you plan to have. When taking notes prefer .txt or .md.

You can also excluse specific folder e.g. `results/`

Example `.gitignore`:

```gitignore
# Python
__pycache__/
*.pyc
.venv/

# MATLAB
*.avs
*.mat

# Environment variables
.env

# IDE
.vscode/

# System files
.DS_Store
Thumbs.db
*.ini

# PND frequent files
*.set
*.fdt
*.bdf
*.mat
*.docx
*.xlsx

# Specific folders
# name_of_the_folder_to_ignore/
```
## Useful Git commands

| Command | Purpose |
| --- | --- |
| `git status` | Check repository status |
| `git diff` | View unstaged changes |
| `git pull` | Download and integrate remote changes |
| `git add .` | Stage all changes |
| `git commit -m "message"` | Commit staged changes |
| `git push` | Upload commits to GitHub |
| `git log --oneline` | View commit history |
| `git branch` | List local branches |
| `git remote -v` | Display remote repository URLs |

**Important:** Always run `git pull` before starting work to reduce the risk of conflicts with changes made by other contributors. Always select **SSH** rather than **HTTPS** when copying repository URLs from GitHub.
