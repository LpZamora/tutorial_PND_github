# Git and GitHub Tutorial (Windows)

This tutorial for the PND lab covers the basic Git workflow using **Git Bash** on Windows and **GitHub**.

**What is git useful for?**:

- a complete history of modifications of your code (and the ability to revert changes back to an anterior version. E.g. version you used in a former publication, version before a bug was introduced...)
- a cloud-based backup of the code you push on Github
- collaborative coding : obtain up-to-date code from your collaborators. Quickly tracking and validating the changes made by your collaborators
- work on private repositories, that will only be accessible by invited collaborators
- open science: sharing your code along a publication

![tracking changes made by yourself or your collaborators](screenshots/3.png)

Here you can for example see the changes author, date, the commit text describing the purpose of the change, the name of the modified files, and the modifications (red = deletion, green = insertion).

**When is git not useful?**:

- if you don't `commit` and `push` the changes you make at **every step**, your collaborators won't have updated code to work on, the changes they make in the mean time might not be adapted to the new code you made. Plus your own history of changes will contain too large commits to easily diagnose what introduced a bug for example
- if you don't `pull` the changes made by others **every-time** before starting to modify the code, there will likely be conflicts between the collaborative code and your version (if you work on a side project and don't want to take into account the changes made by others for a while, you can create a different `branch`).
- tracking non code related, voluminous files, such as outputs and input data. To avoid tracking them, either :
    - 1) have a code that inputs/outputs outside of your local git folder, or
    - 2) add the inputs/outputs to the `.gitignore`, which lists files and directory that will automatically be ignored by git.
    A **template** is available on this repository. Files listed in `.gtignore` won't be pushed to Github so you should rely on different backup options for them, making option 1) simpler to set-up for files you wish to backup. This way you have two main folders in `Documents`: one for code that is synched with Github, and another that is synched with e.g. OneDrive

Below you can find the installation procedure + a basic workflow for your projects


# Installation on PND PCs
## 0\. Download Git from the "Centre logiciel"

![centre logiciel](screenshots/1.png)

## 1\. Create a GitHub account

1. go to [https://github.com](<https://github.com>)
2. click **Sign up** and create an account. Use an email address you are comfortable having associated with public commits.
3. verify your email address
4. send your GitHub handle on Discord so that you get added to the PND private repositories

## 2\. Connect Git Bash to GitHub

Open `GitBash.exe` (e.g. search for `Git Bash` in the Windows search bar or go to `C:\Program Files\Git`). From now on everything will happen here:


![git bash interface](screenshots/2.png)


First, configure your Git identity in `Git bash`:

```bash
git config --global user.name "Your Name" # Will be public
git config --global user.email "your_email@example.com" # Your GitHub email
```

### Set up SSH authentication (recommended)

This only needs to be done once per computer and GitHub account.

Generate an SSH key in `Git bash`:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com" # Same email
```

Press Enter to accept the default file location. You can optionally set a passphrase.

Display your public key in `Git bash`:

```bash
cat ~/.ssh/id_ed25519.pub
```

1. Copy the displayed key.
2. On GitHub, go to **Settings → SSH and GPG keys**.
3. Click **New SSH key**, paste the key and save.

Test the connection in `Git bash`:

```bash
ssh -T git@github.com
```

You should receive a successful authentication message.

**Important:** Use SSH rather than HTTPS when cloning or connecting repositories. This allows Git to authenticate using the SSH key configured above, without requiring you to authenticate separately for each operation.

# Basic workflow
## 1. Create/clone a repository for a new project

The idea is to make a dedicated repository for each of your projects. Two scenarios are possible, either you create a new repository yourself at the start of the project and invite your collaborators on it, or you `clone` the repository that one of your collaborators made for the project.

### To create a new repository first
If you create the repository yourself, follow this section. Otherwise directly skip to the clone section.

**On GitHub**

1. Click the **+** icon in the top-right corner.
2. Select **New repository**.
3. Enter a repository name.
4. Choose **Public** or **Private**.
5. Select a License
6. Click **Create repository**
7. Invite collaborators in the repository settings

At this point your repository only exists on the Github cloud, but not on your local storage. To create the synched local version you will work on, follow the steps described in the **Clone** section just below.

### To clone
**On GitHub**:

1. Open the repository you want to clone
2. Click the green **Code** button
3. Select the **SSH** tab (not HTTPS)
4. Copy the repository URL

**On Git bash**:

First, navigate to the directory where you want to store the project in `Git bash`:

```bash
cd /c/Users/**YourName**/Documents/**git_code**
```

Clone the repository:

```bash
git clone **paste SSH**
```

At this point, you should find the Github folder on your local storage (`/c/Users/**YourName**/Documents/**git_code**`)

## 2. Work on an existing repository

### a. Pull before you code:
**In Git bash**:

- **Navigate to the git folder**

```bash
cd /c/Users/**YourName**/Documents/**git_code**/**repository_name**
```

- **`Pull` the latest changes of your collaborators**

```bash
git pull
```

This downloads and integrates the latest changes from the remote Github repository. If you want to have a quick peak at them before pulling, click the `commits` button on the Github website repository.

### b. Code

Use the software you usually use, e.g. Matlab, to work

**If they don't already exist**, create a `readme.md` and a `.gitignore` in the folder of the repository. You can adapt the `.gitignore` template provided here.

### c. Commit every-time you reach a goal to keep a comprehensive history

To easily and nicely organize your code history, the best is to make a commit every-time you finish a task, this way your commits will be grouped functionally.

**Note**: commits are local, your collaborators won't see them until you `push`

**In Git bash**:

- **Review all the changes you made:**

List all the modified, deleted and new/untracked files:

```bash
git status
```
Inspect the changes made to each file:

```bash
git diff **file name**
# Press `q` to exit the diff view
```

- **Add changes**

Add the modified files to the staging area:

```bash
git add .
```

Alternatively, add specific files file by file:

```bash
git add **filename**
```

- **Commit changes**

Check the staging status:

```bash
git status
```

Commit the changes with a descriptive message:

```bash
git commit -m "**Describe the changes made**"
```

### d. Push your commits to Github regularly to keep your collaborators updated and backup your code

Upload your local commit to GitHub:

```bash
git push
```

Your changes should now be visible in the GitHub repository.


### Other useful Git bash commands

| Command | Purpose |
| --- | --- |
| `git log --oneline` | View commit history |
| `git branch` | List local branches |
| `git remote -v` | Display remote repository URLs |
|`git reset HEAD~1` | Cancel the last `add`+`commit` |
