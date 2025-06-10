# Version Control Systems (VCS)
- **Version Control Systems (VCS)** are tools that help developers manage changes to source code over time. 
- They allow multiple people to collaborate on a project, keep track of every modification, and revert to earlier versions if needed.
- **Git** is the most widely used distributed version control system.
- It's the foundation of platforms like **GitHub**, **GitLab**, and **Bitbucket**.

**Key functions of version control systems:**
- **Track Changes:** Record what was changed, when, and by whom.
- **Collaborate:** Allow multiple developers to work on the same codebase without overwriting each other's work.
- **Revert:** Go back to a previous state of the code if something breaks.
- **Branching:** Create separate versions of the project to work on features or fixes without affecting the main codebase.
## Centralized Version Control Systems
- In a centralized system, there is a single, central repository that stores all versions and the complete history of the project.
- Developers connect to this central server to check out files, make changes, and commit updates back to the same location.
- This model relies on a constant network connection; if the server is unavailable, developers cannot access the latest code or commit changes.
- Examples include CVS, Subversion (SVN), and Perforce.

**Workflow in Centralized VCS:**
- Developers pull (check out) the latest code from the central repository.
- They make changes locally.
- Changes are committed directly back to the central server.
- File locking is often used to prevent simultaneous edits of the same file, reducing merge conflicts.
- All collaboration and version history are managed through this central repository.

**Key Characteristics:**
- Single point of failure: If the central server fails, all work halts and project history may be at risk.
- Simpler for small teams, but less scalable for larger or distributed teams.
- Requires constant connectivity to the central server for most operations.
## Decentralized (Distributed) Version Control Systems
- In a distributed system, each developer has a complete copy of the entire repository, including all history, branches, and tags, on their local machine.
- Developers can work independently and offline, committing changes locally without needing a network connection to a central server.
- Collaboration happens by exchanging changes (push/pull) between repositories, typically with a designated remote repository serving as the main integration point.
- Popular DVCS tools include Git and Mercurial.

**Workflow in Distributed VCS:**
- Each developer clones the entire repository to their local machine.
- Developers create branches, make commits, and merge changes locally—even while offline.
- When ready, developers push their changes to a shared remote repository, making them available to others.
- Other developers pull these changes into their local repositories and can merge or further modify as needed.

**Key Characteristics:**
- No single point of failure: If the main server goes down, any local copy can restore the project.
- Enables offline work and faster local operations since most tasks do not require server access.
- More complex branching and merging workflows, suitable for larger and distributed teams.
- Requires more technical knowledge to manage multiple repositories and histories.
# Integration-Manager Workflow
- It is a common approach used in open-source projects hosed on platforms providing distributed version control, like `GitHub`.
- It uses the distributed nature of Git to enable a scalable and collaborative contribution process, while maintaining strict control over what gets merged in the official project repository.

**How the workflow operates:**
- **Canonical Repository**: There is a central, "blessed" repository managed by the project maintainer (integration manager). This is the official source of truth for the project.
- **Developer Forks**: Contributors fork (clone) the canonical repository, creating their own public copies where they have full write access.
- **Local Development**: Developers clone their fork to their local machine, make changes, commit them locally, and push updates to their own public fork.
- **Pull Requests**: Once a feature or fix is ready, the contributor sends a pull request from their fork to the canonical repository, proposing their changes for inclusion.
- **Review and Integration**:
    - The integration manager (maintainer) reviews the pull request, possibly discussing or requesting changes.
    - If approved, the integration manager merges the changes into the canonical repository, either automatically or after resolving conflicts.
- **Synchronization**: Contributors are encouraged to regularly sync their forks with the canonical repository to minimize merge conflicts and keep up to date with project changes.

>[!Info]
>A **fork** in software development refers to creating a copy of an existing project's source code, which is then developed independently from the original. Initially, the forked project is identical to the original, but over time, it may diverge significantly as changes and new features are added independently
# Repositories
A Git repository is a virtual storage area where files and their versions within a project are managed.
## Cloning A Repository
```shell
git clone link/to/repository
```
- The above command will clone the repository specified by the provided link. 
- The name of the local directory created by the cloning process will be the same as that of the original repository.

To change the name of the local repository, we can specify the name in the same command:
```shell
git clone link/to/repository <dir-name>
```
This will create a directory named `<dir-name>` with all the contents of the cloned repository.
## Remote Tracking Branch
- A **remote tracking branch** in Git is a local reference that represents the state of a branch in a remote repository. 
- It acts as a bookmark, showing where the remote branch was the last time you communicated with that remote (using commands like `git fetch`, `git pull`, or `git push`).

Running the `git log` command, we can see that the local repository will have two more branches other than main (or, master).
- `origin/main`
- `origin/HEAD`

Here,
- `origin` refers to the remote repository from which you originally cloned the project.
- Instead of the entire URL for the repository, `origin` can be used as a reference to that repository.
- For example, when you run commands like `git push origin main` or `git fetch origin`, Git knows to communicate with the repository URL associated with "origin".
- `origin/main` and `origin/HEAD` tells us where `main` and `HEAD` were in the original repository when we last communicated with it.

**Key Points:**
- **Automatic Updates:** Remote tracking branches are updated automatically by Git whenever you fetch or pull from the remote repository. You cannot directly modify these branches yourself; only Git updates them to reflect the latest state of the remote.
- **Naming Convention:** They typically follow the format `remote-name/branch-name`, such as `origin/main`, which tracks the `main` branch on the `origin` remote.
- **Usage:** You don't work directly on remote tracking branches. Instead, you create a local branch that tracks (is linked to) a remote tracking branch. This allows you to easily pull and push changes between your local branch and its remote counterpart.
- **Workflow Example:** When you clone a repository, Git creates remote tracking branches for all branches in the remote repository. For instance, `origin/master` is a remote tracking branch. If you create a new local branch from it, you can set it to "track" the remote branch, enabling streamlined synchronization.
## Comparing Remote Tracking Branches
```shell
git branch -vv
```
The above command will display:
- **All local branches** in your repository.
- The **remote tracking branch** (if any) that your local branch is set to track.
- An indicator if your branch is **ahead or behind** its upstream (remote tracking) branch.
- The **SHA-1 hash** (short form) of the latest commit on each branch.
- The **commit message** (subject) of the latest commit on each branch.
# Git Remote
- A **Git remote** is a reference to a version of your repository that is hosted elsewhere—typically on the Internet or a network server, such as GitHub, GitLab, or Bitbucket. 
- The remote acts as a centralized location where your code can be stored, shared, and accessed by others.
- When you clone a repository, Git automatically creates a remote called `origin`, which is an alias for the URL of the repository you cloned from.
- You can add multiple remotes to a single local repository, each with a unique name, allowing you to interact with different copies of the project (for example, your fork and the original repository).
## Common Commands
- `git remote`: Lists all the remote references configured for your repository.
- `git remote -v`: Shows the URLs associated with each remote.
- `git remote add <name> <url>`: Adds a new remote.
- `git remote remove <name>`: Removes a remote.
- `git remote rename <old> <new>`: Renames a remote.

> To see all the remote branches in the local repository, use `git branch -r`.
> While, `git branch -a` will list all remote and local branches as well.
# Fetching
- Even though we have cloned a remote repository, our local repository is not the same as the remote one.
- Any changes in the remote repository will not be reflected on our local copy.

To bring the changes to our local repository, we need to use:
```shell
git fetch
```
- It will download commits, files, branches, and tags from a remote repository to your local machine **without modifying your current working files or branches**.
- It will only update the remote tracking branches and will not change any current local branch.
- After fetching, you can review the changes and decide when and how to merge them into your local branches, minimizing the risk of unwanted conflicts.
- If we want to accept the change, we can merge local `MAIN` with `origin/MAIN`.
- If there are any merge conflicts, we need to resolve them separately.
## Common Fetch Commands
- `git fetch`: Fetches all branches form the default remote repository (`origin`).
- `git fetch <remote>`: Fetches all branches form the specified remote repository.
- `git fetch <remote> <branch>`: Fetches only the specified branch from the remote.
- `git fetch -all`: Fetches updates from all configured remotes.
- `git fetch --prune`: Updates your local repository to reflect branches deleted from the remote.

**For example:**
```shell
git fetch origin main
```

>[!Note]
>- `git fetch` **only downloads** new data from the remote repository and lets you review it first.
>- `git pull` **combines** `git fetch` and `git merge`, automatically integrating the remote changes into your current branch.
# Pulling
- **Pulling** in Git refers to the process of updating your local repository with changes from a remote repository. 
- This is done using the `git pull` command, which is a combination of two Git commands: `git fetch` and `git merge`.

```shell
git pull <remote> <branch>
```
The above command will fetch the branch from the remote and perform a merge on local branches to reflect the changes.
Alternatively, we can specify that we want to do a `rebase` instead of a `merge`:
```shell
git pull --rebase <remote> <branch>
```
## Difference Between Fetching And Pulling
| **Feature**                 | **`git fetch`**                                                           | **`git pull`**                                                                |
| --------------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| **Action**                  | Downloads changes from the remote to local repo                           | Downloads changes and **merges** them into the current branch                 |
| **Impact on Local Branch**  | **No effect** on your local working directory                             | Changes your working directory by merging or rebasing the fetched updates     |
| **Risk of Merge Conflicts** | No risk of conflicts (since no merge occurs)                              | Potential merge conflicts, as it automatically tries to merge fetched changes |
| **Use Case**                | Checking for new changes, reviewing updates without affecting your branch | Actively updating your branch with remote changes                             |
| **Speed**                   | Generally faster (since it only fetches updates)                          | Slower, because it fetches and merges/rebases                                 |
| **Safe to Run Anytime?**    | Yes, since it does not modify your current branch                         | No, because it may alter your working branch and lead to conflicts            |
| **Default Behavior**        | Updates remote-tracking branches (e.g., `origin/main`)                    | Fetches updates **and** merges into your current branch                       |
| **Requires Further Action** | Yes, after fetching, you need to merge manually if needed                 | No, it automatically merges (or rebases) updates                              |
| **Command Example**         | `git fetch`                                                               | `git pull`                                                                    |
# Pushing
We can not control the remote branches and their pointers in our local repository. To reflect local changes in the remote repository, we need to push our local changes to the remote repository.
- **Pushing** in Git is the process of uploading your local commits from your repository to a remote repository, such as one hosted on GitHub, GitLab, or Bitbucket. 
- This is done using the `git push` command, which transfers your changes to the remote repository.

```shell
git push <remote> <branch>
```
- If we are on the branch we wish to push, we can omit the branch name in the above command.
- Omitting the remote name will push the changes to the default remote, (i.e., `origin`).

**How `git push` works?**
- **Uploads Commits:** When you run `git push`, Git sends the commits from your local branch to the corresponding branch on the remote repository.
- **Synchronizes Remote:** This updates the remote repository, making your changes available to other collaborators.
- **Counterpart to Fetch:** While `git fetch` brings remote changes to your local repository, `git push` exports your local changes to the remote repository.

**Key Points:**
- **You must commit changes locally** before you can push them—`git push` only uploads committed changes.
- **If your local branch is behind the remote**, Git may reject the push and ask you to fetch and merge the latest remote changes first (a "non-fast-forward" error).
- **You can push all branches, tags, or even delete remote branches** using various flags with `git push`.
- **Force push** (`git push --force`) can overwrite remote history and should be used with caution.

|Command Example|Description|
|---|---|
|git push origin main|Pushes local `main` branch to remote `origin`|
|git push|Pushes current branch to its upstream remote branch|
|git push --tags|Pushes all local tags to the remote|
|git push --delete origin branch-name|Deletes a branch on the remote|
## Handling Conflicts While Pushing
Git will reject a push in the following cases:
- **Non fast-forward updates:** If the remote branch contains commits that your local branch does not have, Git will reject your push to prevent overwriting changes on the remote. This typically happens if someone else has pushed to the branch, or if you made changes directly on the remote (e.g., via GitHub’s web interface), and you haven’t integrated those changes into your local branch yet. You’ll see an error like `! [rejected] branch -> branch (non-fast-forward)`.
- **Diverged histories:** If you have rewritten your local branch history (using commands like `git commit --amend` or `git rebase`), your branch’s commit history will differ from the remote, and Git will reject the push to avoid data loss unless you force push.
- **Branch naming conflicts:** If you have branches with similar or conflicting names, Git may reject the push due to ambiguity or naming issues.
- **Remote hooks or permissions:** The remote repository may have server-side hooks or permission restrictions that explicitly reject certain pushes (for example, protected branches, or policies that prevent force pushes).
- **Email privacy or other account restrictions:** Some platforms, like GitHub, may reject pushes for account-related reasons, such as email privacy settings.

**To resolve most push rejections, you should first fetch and merge (or rebase) the latest changes from the remote branch into your local branch, resolve any conflicts, and then try pushing again.**
## Storing Credentials
While trying to push any changes to the remote, we have to provide out `GitHub` credentials. If we want to store it temporarily, we can use:
```shell
git config --global credential.helper cache
```
The above command will set git to store our credentials in cache memory for 15 minutes.
If we want to permanently store it, we can use:
- `Keychain` in MAC.
- `Windows Credential Store` in Windows
# Sharing Tags
By default, the `push` command does not push the tags from our local repository to the remote. We have to explicitly specify it by using:
```shell
git push <remote> <tag>
```
## Removing The Tags From Remote
```shell
git push <remote> --delete <tag>
```
After running the above command, the tag will be deleted from the remote repository. However, it will be present in the local repository. 
To delete it, use: (See [[Browsing History#Tagging]])
```shell
git tag -d <tag-name>
```
# Sharing Branches
Local branches are also not automatically shared across the remote repository just lite tags. We have to explicitly share it.
## Upstream Branch - Setting Up
- An **upstream branch** in Git is the remote branch that your local branch is set to track for synchronization purposes. 
- This association tells Git which remote branch to fetch from or push to by default when you use commands like `git pull` or `git push` without specifying a branch name.
- When you clone a repository, Git automatically sets the upstream branch for your local branches to track their remote counterparts (for example, your local `main` branch tracks `origin/main`).
### How to set an upstream branch?
- If we try to commit a branch that doesn't have an upstream branch, git will throw an error.
- To set the upstream of a local branch, we can use:

```shell
git push -u <remote> <branch>
```
where,
- `remote` is the reference to remote repository, and
- `branch` is the branch you want to push.

The above command will set up the upstream for the specified branch and push it to remote.
It does the following:
- **Pushes** the local branch to the remote.
- **Sets the upstream** branch in one step.
- Common when you're **pushing a new local branch for the first time**.

If we only want to set up an upstream for a branch that already exists and do not wish to push any changes, we can use:
```shell
git branch --set-upstream-to=<remote>/<branch>
```
- Using the above command, we can specify the current local branch to track `remote/branch` on remote.
- Useful **after you've already pushed** the branch, or if you're linking to a branch that already exists remotely, or changing the upstream of a local branch.
### Checking Upstream
To see which upstream branch is set for your local branches, use:
```shell
git branch -vv
```
## Deleting A Remote Branch
To delete a remote branch, use:
```shell
git push -d <remote-name> <branch-name>
```
Running the above command, will delete the branch on remote. However, the branch will still remain locally available. 
It is advised to remove the local branch as well. To do so, see [[Branching#6. Deleting Branches]].
### Updating Local Repo With Remote In Case Of Deletion
- The `git remote prune origin` command is used to **clean up references to remote branches** that no longer exist on the remote repository (`origin` in this case). 
- Specifically, it removes "stale" references to branches that have been deleted from the remote but still exist locally in your repository as remote-tracking branches.
- If you have remote-tracking branches (e.g., `origin/feature-xyz`) that no longer exist on the remote (because someone deleted them), running this command will remove those references locally.

**Breakdown:**
- **`git remote`**: This refers to the remote repositories your local repository is connected to (like `origin`).
- **`prune`**: This means cleaning up or removing things that are no longer needed.
- **`origin`**: This specifies the remote you want to clean up. In most cases, `origin` refers to the default remote repository.
## Fetching A Branch
To fetch a branch from a remote repository, use:
```shell
git fetch <remote-name> <branch-name>
```
The branch will be fetched from the remote. But if it is a new branch, you'll have to create a local branch to track it.
To create a local branch and set it to track the remote branch, we can use:
```shell
git switch -C <local-branch-name> <remote/remote-branch-name>
```
# Pull Requests (PR)
It is a proposal to merge a set of changes from one branch (often a feature or bugfix branch) into another branch (typically main or default branch) within a repository.

**How pull request work:**
- **Proposal for Change:** When you create a pull request, you are asking project maintainers to review and consider merging your changes into the main codebase.
- **Branch Comparison:** The pull request displays the differences (diffs) between your source branch (where you made changes) and the target branch (where you want the changes applied).
- **Review and Discussion:** Collaborators can review the code, discuss the changes, suggest improvements, and request modifications before the final merge. This process helps maintain code quality and fosters collaboration.
- **Continuous Updates:** You can continue to make changes to your branch after opening a pull request; these updates will automatically appear in the pull request.
- **Approval and Merge:** Once the changes are reviewed and approved, a maintainer merges the pull request, integrating your contributions into the target branch.

**Typical Workflow**
1. Create a new branch for your feature or fix.
2. Make and commit your changes.
3. Push your branch to GitHub.
4. Open a pull request, specifying the source and target branches.
5. Collaborate on the review process through comments and additional commits as needed.
6. After approval, the pull request is merged by a maintainer.
## Handling Merge Conflicts In PR
**For simple conflicts, you can resolve conflicts directly on `GitHub`.**
- Go to the pull request with the conflict.
- Click the **Resolve conflicts** button near the bottom of the PR.
- Edit the file(s) in the conflict editor. You’ll see conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`). Decide which changes to keep or combine them, then remove the markers.
- For multiple conflicts, repeat the process for each file.
- Click **Mark as resolved** after editing each file.
- Once all conflicts are resolved, click **Commit merge** to save your resolution.

**For complex conflicts, you can resolve them locally:**
- Fetch the latest changes and switch to your feature branch.
- Merge the base branch (e.g., `main` or `master`) into your feature branch:
```shell
git checkout your-feature-branch
git fetch origin
git merge origin/main
```
- Edit the conflicted files to resolve conflicts, following the conflict markers.
- Stage and commit the resolved files:
```shell
git add <resolved-file>
git commit -m "Resolve merge conflicts"
```
- Push your updated branch to GitHub:
```shell
git push origin your-feature-branch
```
- The pull request will update automatically, and if all conflicts are resolved, you can proceed to merge.
# Forked Repository
A **forked repository** on GitHub is a personal copy of another user’s repository created under your own account or organization.

**Typical Forking Workflow:**
1. **Fork** the repository on GitHub to create your own copy.
2. **Clone** your fork to your local machine for development.
3. **Create a branch** and make your changes locally.
4. **Push** your branch to your forked repository on GitHub.
5. **Open a pull request** to propose your changes to the original (upstream) repository.
6. **Sync** your fork with upstream as needed to keep it updated.

In platforms like `GitHub`, we can fork other repositories. However, the forked repository is not connected to the base repository. Therefore, any changes in the base repository will not be reflected directly on the forked repository. 
To bring in changes from the base repository and keeping our forked repository up-to-date, we can create another reference to the base repository.
![[forked-repo.png | 400]]
**To create a reference to the base repository, we need to create a new remote reference:**
We can use the `git remote add <remote-name> <remote-url>`:
**For example,**
```shell
git remote base link/to/repo
```
For more operations on remotes, see [[#Git Remote]].
