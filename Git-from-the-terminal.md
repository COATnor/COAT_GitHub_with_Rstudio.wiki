This guide shows how to use Git and GitHub from the terminal. It follows the same steps as the RStudio guide, with commands instead of buttons.

See the guide for using Git in RStudio [here](https://github.com/COATnor/COAT_GitHub_with_Rstudio/wiki/RStudio,-Git-&-GitHub-Integration).

# Git vs GitHub?

Git is a version control system for tracking changes in computer files and coordinating work on those files among multiple people.

Git is not GitHub. Git is the version control software, and GitHub is a hosting service for Git repositories. GitHub is where you upload your Git repository, so that you can keep on the cloud, or to let others see it and work on it.

Some of the advantages of Git:
* **Non-linear development:** you can work on different parts of a project at the same time, on separate branches, so you don't have to build an app in a fixed order.
* **Distributed development:** several people can work on the same project at the same time.
* **Safeguards:** everything you commit can be recovered later, even if you delete it.

In everyday file editing, you save a file and overwrite the old one. In Git, files travel through several zones:

1. Working Tree (Untracked): files in your project folder that Git doesn't watch yet, e.g. a new file you create.
2. Working Tree (Tracked): your active workbench. This is where you write and edit your code.
3. Staging Area: your packing box. If you modified five files, you don't have to ship them all at once. The staging area lets you select only the changes that belong to one coherent update.
4. Local Repository: the permanent history on your computer. When you commit, Git takes a snapshot of whatever is in the staging area and logs it with a unique ID and a timestamp.
5. Remote (GitHub, GitLab, etc.): the personal or shared team copy in the cloud, where your collaborators can see and review your work.

In the diagrams below, zones 1 and 2 are drawn as two boxes, Working Tree (untracked) and Working Tree (tracked). It is one project folder; the two boxes only show whether Git is following the file.

* `git add` puts a file in the packing box.
* `git commit` takes the snapshot.
* `git push` sends your snapshots to GitHub.

Source: [Git Gud: The Working Tree, Staging Area, and Local Repo](https://medium.com/@lucasmaurer/git-gud-the-working-tree-staging-area-and-local-repo-a1f0f4822018)

# Before you start

* Git: run `git --version`. If Git is missing, install it ([Git for Windows](https://gitforwindows.org/); on macOS run `xcode-select --install`).
* A GitHub account.

**Tip:** run `git status` whenever you are unsure. It is always safe, and it often tells you what to do next.

# 1. Set up Git and GitHub credentials (once per computer)

## 1.1 Set your Git identity

Use the email address of your GitHub account:
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

Make `main` the name of the first branch in every new repository:
```bash
git config --global init.defaultBranch main
```

## 1.2 Create a Personal Access Token

GitHub does not accept your account password from the terminal. You need a Personal Access Token instead. Never share it, paste it into a chat, or write it into a script.

1. On GitHub, go to **Settings > Developer settings > Personal access tokens > Tokens (classic) > Generate new token (classic)**.
2. Name the token after the computer, choose an expiration date (avoid **No expiration**), tick the `repo` scope, and click **Generate token**.
3. Copy the token now. It starts with `ghp_`, and GitHub will never show it again.

The first time you push, Git asks for your username and password. Enter your GitHub username, and paste the token as the password.

## 1.3 Check your setup

```bash
git config --global --list
```
Check that `user.name`, `user.email`, and `init.defaultbranch=main` are correct.

# 2. Set up version control (initialize git)

## 2.1 New project

```bash
mkdir git-demo
cd git-demo
git init
```

## 2.2 Existing project without Git

Go into the folder and initialize Git:
```bash
cd path/to/your-project
git init
```

Create a `.gitignore` file listing the files Git should not track, for example with `nano .gitignore`:
```
.Rproj.user/
.Rhistory
.RData
```

# 3. Make your first commit

```bash
# Create a file
echo "# new rscript" > first-script.R

# See which files are untracked or modified
git status

# Stage the file
git add first-script.R

# Check what will go into the commit
git diff --staged

# Commit with a message that says why you made the change
git commit -m "Add first script"

# See the history
git log --oneline
```

Only staged files go into the commit. In the diagrams, follow `data.csv`: `plot.R` stays behind because it was not added.

<img src="images/git-add.png" alt="git add data.csv: data.csv moves from Working Tree (untracked) to Working Tree (tracked) and is copied to the Staging Area, while plot.R stays untracked" width="560">

<img src="images/git-commit-1.png" alt="git commit: continuing from git add, data.csv moves from the Staging Area to the Local Repo, while plot.R stays untracked" width="560">

# 4. Connect the project to GitHub

## 4.1 Create the GitHub repository and push

1. On GitHub, click **+ > New repository**. Give it the same name as your folder, and choose **Public** or **Private**.
2. Leave it empty: do not add a README, `.gitignore`, or licence.
3. Connect your project and push it. Replace `USERNAME` with your GitHub username:
```bash
git remote add origin https://github.com/USERNAME/git-demo.git
git push -u origin main
```
`origin` is a nickname for the GitHub address. `-u` remembers it, so next time plain `git push` is enough.

<img src="images/git-push.png" alt="git push: committed files are copied from the Local Repo to the Remote on GitHub" width="560">

## 4.2 Clone a repository from GitHub

1. On GitHub, open the repository, click the green **Code** button, and copy the HTTPS address.
2. Go to the folder where you want the project, and clone it:
```bash
cd path/to/projects
git clone https://github.com/USERNAME/git-demo.git
cd git-demo
```

The clone is connected to GitHub as `origin`, so `git pull` and `git push` work straight away.

**NB!** Do not clone into a folder that is already a Git repository. Choose a separate folder.

# 5. Daily workflow

```bash
git pull                   # 1. Get changes from GitHub before you start
                           # 2. Edit and save your files
git diff                   # 3. Check what changed
git add <file>             # 4. Stage the files that belong together
git commit -m "Message"    #    and commit them
git push                   # 5. Send your commits to GitHub
```

# When you get stuck

| What you see | Fix |
|---|---|
| `not a git repository` | `cd` into your project folder |
| `Author identity unknown` | Repeat section 1.1 |
| An editor opens after `git commit` | You forgot `-m`. In nano, press Ctrl+X. In vim, press Esc, then type `:q!`. Commit again with `-m` |
| `remote origin already exists` | Fix the address with `git remote set-url origin <url>` |
| `src refspec main does not match any` | Make a commit first, or rename the branch with `git branch -M main` |
| `Authentication failed` or `403` | Use your token, not your password. If it has expired, create a new one (section 1.2) |
| Push `rejected` | Run `git pull` first, then `git push`. On a first push, check that the GitHub repository is empty |

More help: [Git Basics](https://github.com/admash/NPIGitLearn/wiki/Git-Basics).

Diagrams and commands adapted from [Exercises](https://github.com/admash/NPIGitLearn/wiki/Exercises) in the NPIGitLearn wiki, which also has a longer walkthrough with branches, merge conflicts, and ways to remove a file.
