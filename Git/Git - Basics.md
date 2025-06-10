- Version control system.
- Records the changes made to the project over time in a database called repositories.
- Changes can be tracked and restored, if the need arises.

**Features of Git:**
- Free
- Open source
- Fast 
- Scalable
- Cheap branching / merging
# Version Control Systems(VCS)
They are tools that track and manage changes to files over time, allowing developers to collaborate, revert to previous versions and maintain a history of modifications.

There are 2 categories of version control systems:
1. **Centralized:** Users connect to a central server to access and contribute to the codebase. Examples of centralized version control systems include Subversion and Microsoft Team Foundation Server. It has a single point of failure. 
2. **Distributed:** Each user has their own snapshot of the code with their own history and can save any changes locally. After which they can synchronize and commit changes to the actual codebase. Examples of distributed version control systems include Git and Mercurial.
# Using Git
- The command line
- Code Editors and IDE
- Graphical User Interfaces (GUI)

> Most used Git GUI are:
> - `GitKraken`: Free for open-source project. Annual Subscription for commercial projects
> - `Sourcetree`: Free. Only for MAC OS and Windows
## Why Command Line
- GUI tools have some limitations.
- GUI tools may not be always available.
# Installing Git
To check whether Git is installed or not or to check the current version of the git, use:
```shell
git --version
```
> We can run git commands in Git Bash.
# Configuring Git
The first time we use git, we have to specify the following settings:
- Name
- Email
- Default Editor
- Line Ending

We can specify these settings at different levels, which are:
![[git-configuration-levels.png | 500 | center]]

```shell
git config --global --list
```
Displays a list of all global parameters.
****
```shell
git config --global user.name "User Name"
```
To specify the name used for all commits at system level (for all users).
Omit the `--global` flag in a repository, if you want to change the configuration settings for the said repository. 
****
```shell
git config --global user.email email@example.com
```
To specify the email used for all commits at system level (for all users).
****
```shell
git config --global core.editor "code --wait"
```
- Sets Visual Studio Code as the default text editor for git commands that require user input, such as writing commit messages or editing merge conflicts.
- Only works if VS Code's path is specified in the environmental variables.
- The `--wait` flag ensures that Git waits for you to finish editing and close the editor before proceeding with the command.
****
```shell
git config --global -e
```
It opens your global git configuration file in the default text editor, allowing you to view and manually edit all global git settings for your user account.
****
**Configuring to handle end of line:**
- `\r`: Carriage return
- `\n`: line feed

**Property used:** `core.autocrlf`, where `cr` stands for carriage return and `lf` is line feed.
**On Windows:**
```shell
git config --global core.autocrlf true
```
**On MAC:**
```shell
git config --global core.autocrlf input
```

**Explanation:**
- Different platforms use different end of line in text files.
- Windows uses carriage return as well as line feed (`\r`, `\n` or CRLF).
- MAC uses only line feed (`\n`).
- `core.autocrlf` controls how git converts line endings when checking files in and out of the repository.

| **Value** | **Behavior on commit (to repo)** | **Behavior on checkout (to working directory)** |
| --------- | -------------------------------- | ----------------------------------------------- |
| true      | CRLF -> LF                       | LF -> CRLF (typical in windows)                 |
| false     | No conversion                    | No conversion                                   |
| input     | CRLF -> LF                       | No conversion (typical in `macOS` and Linux)    |
# Getting Help
```shell
git config --help
```
This opens the `git-config` manual page installed with the git package.
****
```shell
git config -h
```
This command provides a short summary of the `git config` command.
# Creating Snapshot
```shell
mkdir newDir
```
It creates a new empty directory.
After creating an empty directory, to move to the created directory, use:
```shell
cd newDir
```
After moving to the created directory, we need to initialize an empty repository. To do so, use:
```shell
git init
```
- It cerates an empty git repository in the current directory.
- After running this command, git adds a hidden `.git` directory to the current directory.
- This hidden directory contains all the metadata, configuration, and history necessary for version control.
- It enables git to track changes, commits, branches, and other repository features.
# Git Workflow
1. **Working Directory:** This is the local directory where the project is stored. Any changes made to the directory, like editing, adding, or deleting, will be tracked by git.
2. **Staging Area(Index):** When you are ready to prepare specific changes for the next commit, you add them to the staging area by using `git add`. It acts as a buffer between the working directory and the repository, allowing you to select which changes you want to include in your next commit.
3. **Repository(Local):** Once all the changes are staged, use `git commit` to commit the changes to the local repository. This creates a permanent record in your projects history.
4. **Remote Repository:** At last, use `git push` to share the changes over the remote repository (like `GitHub` or `GitLab`).

**Git Commits:**
- Each commit contains a unique identifier as well as information about what was changed.
- These include: ID, Message, Date/Time, Author, Complete snapshot.
- Unlike some other version control system, git doesn't store `delats` (what was changed). Rather, it stores the entire content, with which it can restore the previous context of the project without having to compute the changes.
# Staging files
- Make the necessary changes to the working directory. 
- Git will not automatically track changes in the directory. We have to add the changes to the staging area.
## Reviewing Changes
This command will display the current state of the working directory and the staging area.
```shell
git status
```
It provides a real-time summary of:
- Which files have been modified but not yet staged.
- Which changes are staged and ready to be committed.
- Which files are untracked (new files not yet added to Git).
- The current branch you are on.
- Whether your working directory is clean (no changes) or has pending changes.
#### `git status -s`
- **`git status -s`** (or `git status --short`) provides a concise, summary view of the current state of your working directory and staging area in Git. 
- Instead of the detailed, verbose output of `git status`, the `-s` flag shows changes using short, two-letter codes.

**How the Output Works**
Each line in the output represents a file and begins with two columns:
- The **first column** indicates the status of the file in the staging area (index).
- The **second column** indicates the status of the file in the working directory.

**Common status codes:**

| Code | Meaning                 |
| ---- | ----------------------- |
| ??   | Untracked file          |
| M    | Modified                |
| A    | Added (to staging area) |
| D    | Deleted                 |
| R    | Renamed                 |
| C    | Copied                  |
| U    | Unmerged (conflicts)    |
## Adding Changes to Staging Area
We can use `git add` command to add files to the staging area.
There are multiple ways to do so:
**Adding a single file:**
```shell
git add fileName.extension
```
**Adding multiple files:**
```shell
git add file1.ext file2.ext
```
**Adding all files of a specific extension:**
```shell
git add *.ext
```
**Adding all files of the current directory:**
```shell
git add .
```
- This command adds all the files of the current directory recursively to the staging area.
## Looking up files in the staging area
To see what files are tracked by git in the staging area, use:
```shell
git ls-files
```
## Committing changes to the local repository
```shell
git commit -m "Message"
```
- It is used in Git to create a new commit with a message describing the changes you are saving to the repository.
- This command records changes to the repository. It packages up the staged changes (those added via `git add`) into a new commit.
- The `-m` flag allows you to provide a commit message directly from the command line, rather than opening a text editor.
### Structure of a good commit message
A typical commit message can have up to three parts:
- **Header (Subject Line):** A brief summary of the change, ideally 50 characters or less. This is mandatory.
- **Body:** (Optional) More detailed explanation of what and why, wrapped at 72 characters per line.
- **Footer:** (Optional) Extra metadata, such as references to issues or breaking changes.

**For example:**
```shell
git commit -m "fix: correct dropdown menu alignment"
```
# Skipping the staging area
```shell
git commit -a -m "Message"
```
- The above command is used to commit changes in Git while skipping the explicit staging step for tracked files.
- The `-a` flag stands for "all" and tells Git to automatically stage all modified and deleted files that are already being tracked by Git.
- This means you do not need to run `git add` for those files before committing.
- However, new untracked files (files not yet added to the repository) are not included and still require `git add` before they can be committed.
# Removing Files
The standard UNIX command to remove a file is:
```shell
rm file.ext
```
This command will remove the file from the working directory.
Now, upon running `git ls-files`, we can see that the removed file is still being tracked by git and is still in the staging area.
After file removal, we can run `git commit` to commit the changes to the repository.\

> We can also combine the `rm` command with the git command.

```shell
git rm file.ext
```
The command `git rm file.txt` is used to remove a file named `file.txt` from both your working directory (the actual files on your computer) and the staging area (Git index). This means:
- The file is deleted from your filesystem.
- The removal is staged, so the next commit will record the deletion in the repository’s history.

After running `git rm file.txt`, you should commit the change with a message, for example:
```shell
git commit -m "Remove file.txt"
```
This finalizes the removal in your repository's history.
# Renaming or Moving Files
**Conventional way:** It is a 2 step process where, first, we make changes in the working directory by renaming the file and then staging these changes in the staging area.
The UNIX command to rename a file is:
```shell
mv file.txt main.js
```
The above command will rename the file to main and change its extension as well.
Now we need to stage both files in the staging area.
```shell
git add file.txt
git add main.js
```
Now git will recognize the name change of file -> main. This can be verified by using `git status` command.
**Shorthand:**
Instead of using the UNIX command to first remove and then stage the changes, we can just use the following git command:
```shell
git mv file.txt main.js
```
# Ignoring Files
Git sees every file in your working copy as one of three things:
1. tracked - a file which has been previously staged or committed;
2. untracked - a file which has not been staged or committed; or
3. ignored - a file which Git has been explicitly told to ignore.

Some common examples are:
- dependency caches, such as the contents of `/node_modules` or `/packages`
- compiled code, such as `.o`, `.pyc`, and `.class` files
- build output directories, such as `/bin`, `/out`, or `/target`
- files generated at runtime, such as `.log`, `.lock`, or `.tmp`
- hidden system files, such as `.DS_Store` or `Thumbs.db`
- personal IDE config files, such as `.idea/workspace.xml`

Ignored files are tracked in a special file named `.gitignore` that is checked in at the root of your repository. There is no explicit git ignore command: instead the `.gitignore` file must be edited and committed by hand when you have new files that you wish to ignore. `.gitignore` files contain patterns that are matched against file names in your repository to determine whether or not they should be ignored.

| **Pattern**                        | **Example Matches**                                                                                      | **Explanation**                                                                                                                                                                                                                |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `**/logs`                          | `logs/debug.log`  <br>`logs/monday/foo.bar`  <br>`build/logs/debug.log`                                  | You can prepend a pattern with a double asterisk to match directories anywhere in the repository.                                                                                                                              |
| `**/logs/debug.log`                | `logs/debug.log`  <br>`build/logs/debug.log`  <br>_but not_  <br>`logs/build/debug.log`                  | You can also use a double asterisk to match files based on their name and the name of their parent directory.                                                                                                                  |
| `*.log`                            | `debug.log`  <br>`foo.log`  <br>`.log`  <br>`logs/debug.log`                                             | An asterisk is a wildcard that matches zero or more characters.                                                                                                                                                                |
| `*.log`  <br>`!important.log`      | `debug.log`  <br>_but not_  <br>`logs/debug.log`                                                         | Prepending an exclamation mark to a pattern negates it. If a file matches a pattern, but _also_ matches a negating pattern defined later in the file, it will not be ignored.                                                  |
| `/debug.log`                       | `debug.log`  <br>_but not_  <br>`logs/debug.log`                                                         | Patterns defined after a negating pattern will re-ignore any previously negated files.                                                                                                                                         |
| `debug.log`                        | `debug.log`  <br>`logs/debug.log`                                                                        | Prepending a slash matches files only in the repository root.                                                                                                                                                                  |
| `debug?.log`                       | `debug0.log`  <br>`debugg.log`  <br>_but not_  <br>`debug10.log`                                         | A question mark matches exactly one character.                                                                                                                                                                                 |
| `debug[0-9].log`                   | `debug0.log`  <br>`debug1.log`  <br>_but not_  <br>`debug10.log`                                         | Square brackets can also be used to match a single character from a specified range.                                                                                                                                           |
| `debug[01].log`                    | `debug0.log`  <br>`debug1.log`  <br>_but not_  <br>`debug2.log`  <br>`debug01.log`                       | Square brackets match a single character form the specified set.                                                                                                                                                               |
| `debug[!01].log`                   | `debug2.log`  <br>_but not_  <br>`debug0.log`  <br>`debug1.log`  <br>`debug01.log`                       | An exclamation mark can be used to match any character except one from the specified set.                                                                                                                                      |
| `debug[a-z].log`                   | `debuga.log`  <br>`debugb.log`  <br>_but not_  <br>`debug1.log`                                          | Ranges can be numeric or alphabetic.                                                                                                                                                                                           |
| `logs`                             | `logs`  <br>`logs/debug.log`  <br>`logs/latest/foo.bar`  <br>`build/logs`  <br>`build/logs/debug.log`    | If you don't append a slash, the pattern will match both files and the contents of directories with that name. In the example matches on the left, both directories and files named _logs_ are ignored                         |
| `logs/`                            | `logs/debug.log`  <br>`logs/latest/foo.bar`  <br>`build/logs/foo.bar`  <br>`build/logs/latest/debug.log` | Appending a slash indicates the pattern is a directory. The entire contents of any directory in the repository matching that name – including all of its files and subdirectories – will be ignored                            |
| `logs/`  <br>`!logs/important.log` | `logs/debug.log`  <br>`logs/important.log`                                                               | Wait a minute! Shouldn't `logs/important.log`be negated in the example on the left  <br>  <br>Nope! Due to a performance-related quirk in Git, you can not negate a file that is ignored due to a pattern matching a directory |
| `logs/**/debug.log`                | `logs/debug.log`  <br>`logs/monday/debug.log`  <br>`logs/monday/pm/debug.log`                            | A double asterisk matches zero or more directories.                                                                                                                                                                            |
| `logs/*day/debug.log`              | `logs/monday/debug.log`  <br>`logs/tuesday/debug.log`  <br>_but not_  <br>`logs/latest/debug.log`        | Wildcards can be used in directory names as well.                                                                                                                                                                              |
| `logs/debug.log`                   | `logs/debug.log`  <br>_but not_  <br>`debug.log`  <br>`build/logs/debug.log`                             | Patterns specifying a file in a particular directory are relative to the repository root. (You can prepend a slash if you like, but it doesn't do anything special.)                                                           |
> These explanations assume that the `.gitignore` file is in the root of your directory.
> To include comments, you can use `#`.

## Ignoring a Previously Committed File
```shell
$ echo debug.log >> .gitignore    

$ git rm --cached debug.log 
rm 'debug.log'    

$ git commit -m "Start ignoring debug.log"
```
## Committing an Ignored File
It is possible to commit an ignored file while bypassing the ignore rules set in the `.gitignore` file.
It can be achieved in following ways:
```shell
$ cat .gitignore 
*.log
```
This command will display the contents of the `.gitignore` file, which in this case is a single line `*.log`.
```shell
$ git add -f debug.log
```
Here, `-f` is a flag which stands for `--force`. It will forcefully add the `debug.log` file to the staging area, even though it is set to be ignored, without changing the ignore rules for the entire directory.
After that, we need to make the commit.
```shell
$ git commit -m "Force adding debug.log"
```

> [!Tip]
> Repository for helpful `.gitignore` templates.
> https://github.com/github/gitignore
# Untracking Files
Files that were previously added to the repository before being listed in `.gitignore` will continue to be tracked, even if subsequent rules exclude them.
- **Solution:** Untrack these files by running the following command and commit the changes:

```shell
git rm --cached <file>
```
This ensures that the files are no longer staged for tracking.
# Viewing the Staged and Un-staged Changes
## Diff Tool
- A **diff tool** is a software utility designed to compare two files or sets of data and highlight the differences between them. 
- In software development, diff tools are commonly used to compare different versions of code, making it easy to see what has changed, been added, or removed between versions.
### Key Features
- **Line-by-line comparison:** Diff tools typically compare files line by line, showing additions, deletions, and modifications.
- **Highlighting changes:** They visually highlight differences, often using colors or symbols to indicate what has changed.
- **Integration with version control:** Many diff tools are integrated with version control systems like Git, allowing developers to review changes before committing or merging.
## Git Diff Command
The command used to view staged and un-staged changes is:
```shell
git diff --staged
```
- It shows the differences between the files as they are staged for the next commit and the last commit(HEAD).
### Structure of the output:
The output of this command uses "unified diff" format which is widely used for displaying changes in files.

**File Headers:**
```shell
diff --git a/filename b/filename
index <old_hash>..<new_hash> <file_mode>
--- a/filename
+++ b/filename
```
- Each changed file starts with these lines.
- They indicate which files are being compared and the internal hashes of the file states.
- `a/filename` is the copy that was previously was in the staging area.
- `b/filename` is the updated/newer copy of the file.

**Change Hunks:**
Each section of changes (called a "hunk") starts with a line like:
```shell
@@ -start,count +start,count @@
```
- This shows the line numbers in the old and new files where the changes occur.

**Line-by-line Changes:**
- Lines starting with `-` show content removed from the previous commit.
- Lines starting with `+` show content added in the staging area.
- Lines with no prefix are unchanged context lines.

**Example Output:**
```shell
diff --git a/example.txt b/example.txt
index 83db48f..f735c20 100644
--- a/example.txt
+++ b/example.txt
@@ -1,3 +1,4 @@
 Line 1
-Line 2
+Line 2 modified
 Line 3
+Line 4 added
```
- Here, "Line 2" was modified, and "Line 4 added" is a new line staged for commit.

> `git diff`, without any flags, will review changes that are not in the staging area.
## Visual Diff Tools
```shell
git config --global diff.tool vscode
```
This command sets VS Code as the default diff tool for Git globally.
> A diff tool is a software utility that is used to compare two files or sets of data and highlight the differences between them,.

```shell
git config --global difftool.vscode.cmd "code --wait --diff $LOCAL $REMOTE"
```
- It defines the command git should use while running the `vscode` diff tool.
- `code --wait --diff $LOCAL $REMOTE` opens VS Code in diff mode, comparing the two files, (`$LOCAL` and `$REMOTE`), and waits until you close the VS Code before returning the control to Git.

After setting up the global configurations for the diff tool, we can run `git difftool` to view changes that have not been staged yet and `git difftool --staged` to review the staged changes.
# Viewing History
To view the commit history, use:
```shell
git log
```
- Each commit has a unique identifier.
- The displayed log can have multiple pages, we can press `space` to move to the next page.
- We can press `q` to exit.

```shell
git log --oneline
```
This command shows a short summary of the commit.

> The output of `git log` will be sorted by most recent commits first. 

To reverse the default order of the output, we can use:
```shell
git log --reverse
```
# Viewing a Commit - Git Show
The `git show` command is used to display detailed information about various Git objects, most commonly commits, but also tags, trees, and blobs.

There are multiple usages of `git show` command:
```shell
git show
```
Shows details of the latest commit (HEAD) on the current branch.
****
```shell
git show <commit-hash>
```
Shows details of a specific commit.
****
```shell
git show HEAD
```
Shows the detailed information about the latest commit.
****
```shell
git show --pretty="oneline"
```
Formats the output to display only the commit hash and message.
****
```shell
git show --name-only <commit-hash>
```
Lists only the files changed in a specific commit.
****
```shell
git show <commit-hash> <file-path>
```
Shows the changes made to a specific file in a given commit.
****
```shell
git show HEAD~<int>: <file-name>
```
Displays the contents of a specific file as it existed in the previous commit (number of commits before the current HEAD).
- **`HEAD~<int>`** refers to the number of commits before the current commit (HEAD).
- **`<file-name>`** specifies the path to the file you want to examine.
- The colon (`:`) syntax tells Git to show the version of the file from that specific commit, not the current working directory or staging area.

**For example,**
```shell
git show HEAD~1: App/app.bin
```
## Output Format
The output typically includes:
1. The commit summary (metadata and message).
2. The diff, showing:
    - Lines removed (prefixed with `-`)
    - Lines added (prefixed with `+`)
    - Context lines (no prefix)
## Viewing All Files
```shell
git ls-tree HEAD~<int>
```
**For example,**
```shell
git ls-tree HEA~1
```
This command lists all the files and directories of the repository as they were in the commit immediately before the current one.

**Output format:**  
Each line shows information for a file or directory, including:
- The object mode (file permissions, e.g., 100644 for files)
- The object type (`blob` for files, `tree` for directories)
- The object’s SHA-1 hash
- The file or directory name

![[git-objects.png | 300]]
# Restoring Files / Un-Staging a Commit
The `git restore` command is used to undo changes in your working directory and staging area (index), allowing you to revert files to a previous state without affecting your commit history.

**Key Uses:**
```shell
git restore <file>
```
This discards any local, uncommitted changes in the specified file(s) and reverts the local file to their last committed state.

**Note:**
- This works only for uncommitted changes. If you've already committed changes, you'd need to use a different command like `git revert` or `git reset`.
- If you're working in an older version of Git (pre-2.23), the `git restore` command might not be available—you'd use `git checkout -- <file>` instead.
****
```shell
git restore --staged <file>
```
This removes the file(s) from the staging area, but leaves your edits in place. It is useful when you want to remove the files in your staging area but wish to keep the changes in your local directory.
****
```shell
git restore --source=HEAD --staged --worktree <file>
```
It is used to completely reset a file to its state in the latest commit(HEAD), both in the staging area and in the working directory.
- `--source=HEAD`:  
    Specifies the source (in this case, the latest commit) from which to restore the file.
- `--staged`:  
    Restores the file in the **staging area**. This **un-stages** the file if it was staged for commit.
- `--worktree`:  
    Restores the file in the **working directory**. This **discards any local, uncommitted changes** to the file.
****
```shell
git restore --source=HEAD~<int> <file>
```
This command will restore the file to the version in the specified commit.
# Discarding Local Changes
To discard local changes that are not being tracked by git, we can use:
```shell
git clean
```
We can provide different flags along with the clean command:
- `-q`, `--quiet`: Do not print names of the files removed.
- `-n`, `--dry-run`: Show what would be removed but do not actually remove anything.
- `-f`, `--force`: Actually remove the files, required for the clean operation.
- `-i`, `--interactive`: interactive mode, ask before each removal.
- `-d`: Remove untracked directories in addition to files.
- `-e <pattern>`, `--exclude <pattern>`: Excludes files matching the pattern from being removed.
- `-x`: Removed ignored files as well, files listed in `.gitignore`.
- `-X`: Remove only ignore files, not all untracked files.
