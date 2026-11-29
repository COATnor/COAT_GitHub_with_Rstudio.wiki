This guide shows how to use Git and GitHub from inside RStudio. You set up your credentials once per computer, then use the Git tab to commit, push and pull.

See the guide for using Git from the terminal [here](Git-from-the-Terminal).

# Before you start

Check these before the session, because they are slow to fix once it has started:

* R and a recent version of RStudio.
* Git. In RStudio, open the **Terminal** tab (next to Console) and run `git --version`. If Git is missing, install it ([Git for Windows](https://gitforwindows.org/); on macOS run `xcode-select --install`), then restart RStudio.
* RStudio can find Git: in **Tools > Global Options > Git/SVN**, **Git executable** should show a path.
* A GitHub account.

# 1. Set up Git and GitHub credentials (once per computer)

GitHub does not accept your account password from RStudio. You need a Personal Access Token (PAT) instead.

## 1.1 Install the helper packages

Run this in the RStudio Console:
```r
install.packages(c("usethis", "gitcreds"))
```

## 1.2 Set your Git identity

Use the email address of your GitHub account, so that GitHub links your commits to you:
```r
usethis::use_git_config(
  user.name = "Your Name",
  user.email = "your.email@example.com"
)
```

Make `main` the name of the first branch in every new repository:
```r
usethis::git_default_branch_configure()
```

## 1.3 Create and store a Personal Access Token

A token is a password that lets RStudio reach GitHub on your behalf. Never share it, paste it into a chat, or write it into an R script.

1. Open the token page on GitHub:
```r
usethis::create_github_token()
```
2. Sign in, name the token after the computer (e.g. `RStudio work laptop`), and choose an expiration date (avoid **No expiration**). The recommended scopes are already ticked.

<img src="images/github-token-new.png" alt="GitHub New personal access token (classic) page, with the Note set to rstudio-test and the Expiration set to 7 days" width="560">

Scroll to the bottom of the page and click **Generate token**.

<img src="images/github-token-generate.png" alt="Bottom of the GitHub token page with the green Generate token button" width="400">
3. Copy the token now. It starts with `ghp_`, and GitHub will never show it again.
4. Store the token on your computer, pasting it when asked:
```r
gitcreds::gitcreds_set()
```
## 1.4 Check your setup

```r
usethis::git_sitrep()
```
Check that your name and email are correct, and that a personal access token is discovered for `https://github.com`.

**NB!** Run this before you create a project. In a project with no commits yet, it stops with `Can't determine the local repo's default branch`. This is expected: make your first commit (section 3), then run it again.

# 2. Put a project under Git

## 2.1 Create an RStudio Project

Go to **File > New Project... > New Directory > New Project**.

<img src="images/new-project-wizzard.png" alt="RStudio New Project Wizard with three options: New Directory, Existing Directory and Version Control" width="480">

Name the folder `rstudio-git-demo`, tick **Create a git repository**, and click **Create Project**. You can leave **Use renv with this project** unticked.

<img src="images/create-new-project.png" alt="Create New Project dialog with directory name Test-project, and the boxes Create a git repository and Use renv with this project ticked" width="480">

A **Git** tab appears in the top-right pane, next to Environment and History. **Pull** and **Push** stay greyed out until you connect the project to GitHub in section 4.

<img src="images/git-tab-not-connected.png" alt="RStudio Git tab before connecting to GitHub: .gitignore is staged with status A, test.Rproj is untracked with status ?, and the Pull and Push buttons are greyed out" width="430">
 If **Create a git repository** is missing, RStudio cannot find Git: see [Before you start](#before-you-start).

## 2.2 Existing project without Git

For a folder you already have, use **File > New Project... > Existing Directory**, then run this in the Console:
```r
usethis::use_git()
```
It initializes Git, adds common R files such as `.Rhistory` and `.RData` to `.gitignore`, and asks whether to commit your files and restart RStudio. Agree to both.

# 3. Make your first commit

The Git tab lists every file that has changed since your latest commit:

| Status | Meaning |
|---|---|
| `?` (yellow) | Untracked: Git is not following this file yet |
| `A` (green) | Added: a new file is staged |
| `M` (blue) | Modified |
| `D` (red) | Deleted |

1. Create a new R script with a couple of comment lines and save it as `first-script.R`. It appears in the Git tab with a yellow `?`.
2. Click **Commit**. The **Review Changes** window opens.
3. Tick **Staged** next to `first-script.R`. Its status changes to `A`.
4. Check the diff at the bottom: added lines are green, deleted lines are red.
5. Type a short message that says why you made the change, and click **Commit**.

<img src="images/commit-window.png" alt="RStudio Review Changes window: first-script.r is staged with status A, .gitignore is modified but not staged, the commit message reads Add first script to the pipeline, and the diff shows two added lines" width="640">

Only ticked files go into the commit. Here, `.gitignore` is modified but not ticked, so it stays out.

6. RStudio shows the result of the commit. Click **Close**.

<img src="images/commit-done.png" alt="Git Commit output window showing the new commit ID, the message Add first script to the pipeline, and 1 file changed, 2 insertions" width="640">

Click **History** to see all commits, and select one to see what it changed.

<img src="images/changes-history.png" alt="RStudio History view listing two commits, add gitignore and Add first script to the pipeline, with the details and diff of the selected commit below" width="640">

# 4. Connect the project to GitHub

## 4.1 Create the GitHub repository from RStudio

Once you have at least one commit, run:
```r
usethis::use_github()
```
This creates a GitHub repository with the same name as your project folder, connects it as `origin`, pushes your `main` branch, and opens it in your browser. **Pull** and **Push** in the Git tab now work. If they are still greyed out, click the refresh icon in the Git tab, or close and reopen the project.

**NB!** The repository is public by default. To make it private, run `usethis::use_github(private = TRUE)` instead.

## 4.2 Clone a repository from GitHub

Use this when the repository is already on GitHub, for example your `git-demo` from the terminal guide or a lab project. Cloning copies the repository, with its full history, into a new folder on your computer.

1. On GitHub, open the repository, click the green **Code** button, and copy the HTTPS address (e.g. `https://github.com/USERNAME/git-demo.git`).
2. In RStudio, go to **File > New Project... > Version Control > Git**.
3. Paste the address into **Repository URL**. **Project directory name** fills in by itself.
4. Next to **Create project as subdirectory of**, click **Browse...** and choose the local folder to put the project in.
5. Click **Create Project**.

RStudio clones the repository and opens it as a project, connected to GitHub as `origin`. The Git tab appears, and **Pull** and **Push** work straight away. For a private repository, you need the token from section 1.3.

RStudio adds a `.Rproj` file and updates `.gitignore`, so they show up in the Git tab. Commit them if you want to share the project setup.

**NB!** Do not clone into a folder that is already a Git repository, such as another project. Choose a separate folder.

# 5. Daily workflow in the Git tab

<img src="images/git-tab-connected.png" alt="RStudio Git tab connected to GitHub: the Diff, Commit, Pull, Push and History buttons are active, the current branch is main, and .gitignore is modified" width="540">

1. **Pull** (blue down arrow) to get changes from GitHub before you start.
2. **Edit and save** your files.
3. **Diff** to check what changed.
4. **Commit**: tick **Staged** for the files that belong together, write a message and click **Commit**.
5. **Push** (green up arrow) to send your commits to GitHub.

# When you get stuck

| What you see | Fix |
|---|---|
| No **Git** tab | Open the `.Rproj` file, run `usethis::use_git()`, and check **Tools > Global Options > Git/SVN** |
| **Push** and **Pull** are greyed out | The project is not connected to GitHub yet: make a commit (section 3), then run `usethis::use_github()` (section 4.1) |
| `Can't determine the local repo's default branch` or `Can't find any local branches` | The project has no commits yet: make your first commit (section 3) |
| `Author identity unknown` | Repeat section 1.2 |
| GitHub asks for a password, or `Authentication failed` | Your token is missing or expired: repeat section 1.3 |
| Push `rejected` | Click **Pull** first, then **Push** |

More help: [Happy Git and GitHub for the useR](https://happygitwithr.com/).