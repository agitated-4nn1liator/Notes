- Branches are movable pointers to commits.
- They allow the experimentation in isolated lines of development, without affecting the main codebase.
- Each branch represents an independent line of work, and switching between branches lets you move to different versions of your project.

**How are branches managed:**
- When you create a new branch, Git creates a new pointer to the current commit which can move independently from others.
- A head pointer is used to track the current working repository, which is at master by default.
- `HEAD` pointer is used to indicate the currently checked-out branch.
- We can use `checkout`command to move the head pointer to the desired commit.
- As you make new commits on a branch, the branch pointer moves forward with each new commit.

**`.git` folder:**
- Git stores branches as files under `.git/refs/heads/`
- For example, `.git/refs/heads/main` contains the SHA-1 hash of the latest commit on `main`.
- This makes branches lightweight and fast to create.
# HEAD in Git
- It is a special pointer that always refers to the current working location in the repository.
- Most commonly, HEAD refers to the latest commit on the branch you have checked out.
- When you checkout a branch, the HEAD pointer moves to the latest commit of that branch.
- When you create a new commit, HEAD moves forward and the commit is added to the current branch.
- If you checkout a specific commit (not a branch), HEAD enters a detached state points directly to that commit, not to any branch.
- In the detached head state, you should not make any commits. This is because any commits made while the head is detached will be discarded by git if a separate branch is not created to preserve the commit.
# MASTER in Git
- Now, often called main in newer repositories.
- It is the default branch name created when you initialize a new git repository, representing the main line of work (production-ready branch).
- By default, HEAD points to MASTER.
- The master (or, main) pointer is a pointer to the latest commit in the main line of development.
# Local Vs Remote Branches
**Local branches:**
- These are branches stored on your machine.
```shell
git branch
```

**Remote branches:**
- These represent branches on a remote repository like `GitHub`.
```shell
git branch -r
# Example origin/main
```
- To push a local branch to remote:
```shell
git push origin new-feature
```
- To track a remote branch:
```shell
git switch --track origin/new-feature
```
# Common Branch Operations
## 1. Creating A New Branch
To create a new branch, we can use:
```shell
git branch <branch-name>
```
Let's say we create a new branch called `feature-branch`, then the branches will look like:
```shell
*---*---*---*       ← main
     \
      *---*---*     ← feature-branch
```
Each `*` is a commit. The feature branch diverges from the main, allowing independent changes.
After we have created a new branch, we can switch to that branch using the `git switch`.

It is possible to skip the switching step and combine it within a single command.
```shell
git switch -C <branch-name>
```
This command **create a new branch with the specified name or reset an existing branch to the current HEAD, and then switch to it**.
- `git switch`: A modern command (since Git 2.23) designed specifically for switching branches, making it clearer and safer than the older `git checkout` for this purpose.
- `-C`: This option tells Git to create the branch if it doesn't exist, or **reset** the branch to the current commit if it does exist (overwriting its history).
- `<branch-name>`: The name of the branch you want to create or reset and switch to.

If instead of `-C`, `-c` is used then, the command will just create a new branch and switch to it.
## 2. Listing Branches
To list all local branches, use:
```shell
git branch
```
To list all remote branches, use:
```shell
git branch -r
```
To list all branches, use:
```shell
git branch -a
```
The output will list all the branches in the repository, along with an asterisk, `*`, indicating which is the current working branch.

**Current working branch:**
```shell
git status
```
## 3. Switching Branches
```shell
git switch <branch-name>
```
Instead of `switch`, we can also use the older method::
```shell
git checkout <branch-name>
```
## 4. Renaming Branches
```shell
git branch -m <old-name> <new-name>
```
## 5. Merging Branches
The basic commands to merge the branches in git are:
```shell
# Switch to the branch you need to merge with
git switch master

# Specify the branch name that will be merged with the current checked-out branch
git merge <branch-name>
```

> [!Note]
> More information on switching is listed further in this document. (See [[#Merging]])
## 6. Deleting Branches
After we have successfully merged the branch to main, we can delete the branch.
```shell
git branch -d <branch-name>
```
If the branch is not completely merged with the main branch, then git will display an error. To force git to delete the branch, we can use:
```shell
git branch -D <branch-name>
```
# Comparing Branches
## Listing Commits
To compare two branches, we can use:
```shell
git log <branch-1>..<branch-2>
```
The above command will list all the commits that are present in `branch-2` but not in `branch-1`.
## Listing Changes
- The following command shows the differences between your current working branch and the specified `<branch-name>`. 
- It displays the changes that would need to be made to your current branch to make it identical to `<branch-name>`, focusing on file content differences.
```shell
git diff <branch-name>
```

**To compare two specific branches, regardless of the current branch:**
```shell
git diff <branch-1> <branch-2>
```
We can also use options like `--name-only` or `--name-status` to view only the names of files that will be affected or the status of changes (modified, added, or deleted).
# Stashing Changes
**Stashing** in Git is a way to temporarily save your uncommitted changes (both staged and un-staged) so you can switch contexts (branches) and work on something else, then come back and re-apply those changes later.

To stash the local changes, use:
```shell
git statsh push -m "message"
```
The above command will stash all the tracked and uncommitted changes into a special stash stack and attaches a descriptive message to that stash entry.

To stash any untracked changes we have to use the `-a` option or short for `--all`. We can also combine the `-a` and `-m` in `-am` like:
```shell
git stash push -am "message"
```
## Example Workflow
1. You have changes you’re not ready to commit.
2. You run `git stash push -m "WIP: update signup form"`.
3. Your changes are saved in the stash stack with the message "WIP: update signup form".
4. You can view your stashes with `git stash list`.
5. Later, you can restore your changes with `git stash apply` or `git stash pop`.

> Stashing is handy if you need to quickly switch context and work on something else, but you're mid-way through a code change and aren't quite ready to commit.
## Viewing Stashes
```shell
git stash list
```
- The above command will show a list of all stash entries saved in your Git repository. 
- Each entry is displayed with its stash index (like `stash@{0}`), the branch it was created on, and any message or commit reference associated with it.
- By default, `git stash list` displays **all stashes present in the current repository**, regardless of which branch they were created on.
- Stashes are stored globally for the repository, not per branch.
## Viewing Changes
To view the changes contained in any specific stash entry, we can use:
```shell
git stash stash@{id}
```
In the above command, we can replace `stash@{id}` with just the index (id).
**For example,** let's say id is 1.
```shell
git stash show 1
```

**What does it show?**
- By default, it shows a `diffstat`, a summary of which files were changed and how many lines were added or removed in each file.
- It does **not** show the actual line-by-line changes unless you add the `-p` (patch) option.

To view the actual line-by-line changes:
```shell
git stash show -p stash@{1}
```
This will show the full diff of what was changed in that stash.
## Applying Changes
To apply the changes stashed in the stash stack, use:
```shell
git stash apply <id>
```
It reapplies the changes saved in a specific stash entry (identified by `<id>`, such as `stash@{1}`) to your current working directory **without removing that stash entry from the stash list**.

Alternatively, if we wish to remove a stash after reapplying the changes to the current working directory, we can use:
```shell
git stash pop
```
However, this command will not apply any specific stash to the working directory. It will apply the topmost stash in the stack and remove it from the stack.
To apply any specific stash, we can provide the id of the stash.
**For example,** `git stash pop <id>`.
## Deleting A Stash
To delete any specific stash from the stash stack, we can use:
```shell
git stash drop <id>
```
To clear the entire stash stack,
```shell
git stash clear
```
# Merging
- **Branch merging** in Git is the process of integrating changes from one branch into another. 
- This is typically done when you want to combine independent lines of development, such as bringing a feature branch's changes into the main branch.
- When you run `git merge <branch>`, Git attempts to combine the histories of the current branch and the specified branch. 
- The result depends on how the two branches have diverged.

In git, there are 2 kinds of merges:
## Fast-Forward Merge
- A **fast-forward merge** occurs when the current branch has not diverged from the branch being merged in.
- In other words, there is a direct linear path from the current branch to the target branch.
- In other words, the current branch's tip is an ancestor of the branch being merged. 
- In this case, Git simply moves the current branch pointer forward to the tip of the merged branch—no new merge commit is created.
- The history of the branch will remain linear after the merge.

![[fast-forward-merging.png | 350]]
In the above figure, the current branch is `MASTER` and the branch being merged is `BUGFIX`. The tip of `MASTER` is an ancestor of the `BUGFIX`, hence git will apply a fast-forward merge here.

**To apply a fast-forward merge:**
Simply, switch to the main branch (or the branch you need the other branch to be merged with).
```shell
git merge <branch-name>
```
If there will be no changes in the main branch and a fast-forward merge will be possible, git will apply a fast-forward merge.
Otherwise, if there will be uncommitted changes, git will abort the merging.
> After a successful merge, both branches will point to the same commit.
### No Fast-Forward
It is possible to force git to avoid fast-forward merging which may have a couple of benefits.
```shell
git merge --no-ff <branch-name>
```
The above command merges the specified branch into your current branch, **forcing the creation of a merge commit even if a fast-forward merge is possible**.

There are multiple pros as well as cons of forcing a merge commit and avoiding fast-forward merge.
**Cons:**
- Pollutes the history.

**Pros:**
- True reflection of history.
- Makes reverting a feature easier, since we only have to revert the merge commit.
## Disable Fast Forward Merging
It is possible to disable fast forward merging both in the current repository and globally.
To disable fast forward merging in the current repository, use;
```shell
git config ff no
```
To disable fast forward globally, use:
```shell
git config --global --add merge.ff false
```
Alternatively, you can also use:
```shell
git config --global ff no
```
## 3-Way Merge
A **3-way merge** is used when the branches have diverged—meaning both branches have made independent changes since their common ancestor. In this case, Git uses three commits to perform the merge:
- The tip of the current branch.
- The tip of the branch being merged.
- Their common ancestor.

Git compares the changes made in each branch since the common ancestor and attempts to combine them. If there are conflicting changes, Git will stop and ask you to resolve the conflicts manually.

![[3-way-merge.png | 400]]
- A new merge commit is created.
- The commit history shows where the branches joined.
- Needed when branches have diverged and are not in a straight line.

The command for a 3-way merge is the same as fast-forward merge. Git decides what to perform when we run the command. We can explicitly command git to avoid fast-forward merge.
>[!Tip]
>It is helpful to add the `--graph` option with `log` command to get a more detailed view of the commit log.
# Viewing Merged And Unmerged Branches
**Listing merged branches:**
The following command will display all the branches that have been merged with the master and are safe to delete.
```shell
git branch ---merged
```

**Listing unmerged branches:**
The following command will list all the branches that have not been merged.
```shell
git branch --no-merge
```
# Merge Conflicts
A **merge conflict** happens in Git when **two branches have changes to the same part of the same file**, and Git doesn't know which change to keep when trying to merge them.

In case a merge conflict occurs, git will terminate the operation with a message:
```shell
Auto-merging <file-name>
CONFLICT (content): Merge conflict in <file-name>
Automatic merge failed; fix conflicts and then commit the result.
```
## When Do Conflicts Happen?
Following are the most common scenarios where conflicts are likely to occur:
### 1. Merging Branches
`git merge`
Occurs while merging when two branches modify the **same line** in the same file or one branch deletes a file that the other changes.
```shell
git merge <branch-name>
```
### 2. Rebasing
`git rebase`
Re-applying commits on top of another branch can cause conflicts if the target branch has conflicting changes.
```shell
git rebase main
```
### 3. Cherry-Picking
`git cherry-pick`
If you cherry-pick a commit that affects the same lines as existing code in your current branch.
```shell
git cherry-pick <commit-hash>
```
### 4. Pulling Changes
`git pull`
When you pull from a remote branch and your local changes conflict with incoming changes:
```shell
git pull origin main
```
If you've modified the same parts of a file locally that someone else changed remotely, Git can't decide which version to use.
### 5. Stashing And Applying
If you stash changes and later try to apply them to a codebase that’s changed since you stashed, you may hit a conflict.
## Viewing A Conflict
We can use the `status` command to view if there are any conflicts in the current branch.
The conflicts will appear under `Unmerged paths:`, stating which file has the conflict and you will have to manually resolve the conflicts.
```shell
git status
```
If there are any conflicts, use:
```shell
code <file-name>
```
to open that file in VS Code. It will display the current changes and the incoming changes. (If the changes are not being highlighted install `GitLens`).
## Handling A Conflict
There are multiple ways to handle a conflict.
After opening the file in VS Code, we have 3 options that we can choose from:
- **Accept current change:** This will accept changes that are made in the current branch.
- **Accept incoming change:** This will accept the changes that are made by the branch we are trying to merge.
- **Accept both changes:** Accepts both changes.
- **Compare changes:** Opens a diff view of changes in a new tab and compares them.

Alternatively, we can manually try to edit the file.
>[!Important]
>Ideally, we do not add any new line of code at this point. The objective is to just handle the conflict and manually decide which code to keep.

After resolving the conflict, add the changes to staging area ad commit.
# Graphical Merge Tools
If you use `GitKraaken` or powerful IDEs like `IntelliJ` , you don't need a Graphical Merge Tool.
Most popular merge tools are:
- `Kdiff`
- `P4Merge`
- `WinMerge` (Windows Only)
## Setting Up `P4Merge`
After installing, `P4Merge`, you have to set up git to use `P4Merge` as the default merge tool.
```shell
git config --global merge.tool p4merge
git config --global mergetool.p4merge.path "path/to/p4merge.exe"
```
## Handling Conflicts With `P4Merge`
To handle conflicts in a file using `P4Merge`, use:
```shell
git mergetool
```
After making the necessary changes, we need to again add the changes to the staging area and commit them.
>[!Note]
`P4Merge` may create a backup file of the merged file. We can check this by running `git status`. If there is a backup file, it will be named as `file.txt.orig`, or something similar. It is same to remove it. 

To make sure that `P4Merge` does not generate a backup in future, we can use:
```shell
git config --global mergetool.keepBackup false
```
# Aborting A Merge
In case there are multiple conflicts and you are not ready to handle those conflicts and complete the merge, you can abort the merge by using:
```shell
git merge --abort
```
It will revert the repository back to the state from where you started the merge. So if there were any resolution in the files, staged or un-staged, all of them will be reverted back.
# Undoing A Faulty Merge
In case there is a faulty merge operation and we need to go back to the state where the branches were not merged, we can do so in 2 ways:
1. By rewriting the history and deleting the merge commit.
2. By creating another commit that will undo all the changes done by the merge commit. (Revert the merge commit)

> It is okay to rewrite the history, if all the changes were made and kept locally.
> However, if the changes were pushed onto a remote repository, then rewriting history is not advised.
## Rewriting History - `reset`
- **Resetting** in Git is the process of moving the current branch pointer (HEAD) to a specified commit, and optionally updating the staging area (index) and working directory to match that commit. 
- `git reset` is a powerful tool for undoing commits, un-staging files, or discarding changes entirely.

There are 3 types of reset in git:
- Soft
- Mixed
- Hard

| **Reset Type** | **HEAD**            | **Staging Area**                                | **Working Directory**                              |
| -------------- | ------------------- | ----------------------------------------------- | -------------------------------------------------- |
| `--soft`       | Moved to new commit | Stays the same (keeps staged changes)           | Stays the same                                     |
| `--mixed`      | Moved to new commit | Updated to match new commit (un-stages changes) | Stays the same                                     |
| `--hard`       | Move to new commit  | Updated to match new commit                     | Updated to match new commit (all changes are lost) |
In summary:
- `--soft` keeps everything staged,
- `--mixed` un-stages changes but keeps them in your files,
- `--hard` erases everything after the target commit, both staged and un-staged.
### Hard Reset
```shell
git reset --hard <commit-hash>
```
- Here we can use a `commit-hash` or a relative commit like `HEAD~1`.

The above command will remove all commits that were done after the provided commit, reset the working directory and staging area to match the current commit.
After resetting the commit, there will be no way to reach the latest commits directly, unless we have the commit hash. Using the commit hash, we can undo the reset until git automatically removes unreachable commits.
## Reverting A Commit
**Reverting** in Git refers to undoing the changes introduced by a specific commit by creating a new commit that reverses those changes, rather than deleting the commit from the project's history.

**How `git revert` works?**
- When you run `git revert <commit>`, Git generates a new commit that applies the inverse of the changes made in the specified commit.
- The original commit remains in the history, preserving a complete and auditable record of all changes.
- This is especially useful in collaborative environments or on shared branches, as it avoids rewriting history and potential conflicts that can arise from commands like `git reset --hard`.

```shell
git revert <target-commit>
```
This works fine for linear commits, but if current commit (HEAD) is a merge commit and has 2 parent commits, we have to specify how we want to revert the commit.
- To revert a merge commit, we have to use the `-m` option. 
- `-m` specifies the mainline parent - the branch you want to keep as the base.
- Typically, `-m 1` refers to the branch you merged into (master or main). For the second branch which was merged with the main branch, you can use `-m 2`.

The syntax for the command will be:
```shell
git revert -m 1 <commit-hash>
```
Here, the `commit-hash` has to be the target commit for which we are creating a revert commit, which in this case will be HEAD.

**Handling conflicts while reverting:**
- If there are conflicts, Git will pause and prompt you to resolve them manually.
- After resolving conflicts, stage the changes with `git add <file>`, then continue the process with:
```shell
git revert --continue
```
- Repeat the process until all conflicts are resolved.
# Squash Merging
- **Squash merging** is a Git workflow that combines all the changes from a feature or topic branch into a single commit when merging into the target branch (such as `main` or `master`). 
- Instead of preserving every commit from the feature branch, squash merging condenses them into one, making the commit history cleaner and more linear.
- It is important to note that the new commit is not a merge commit.
![[squash-merging.png | 400]]
> After creating a new commit that combines all the commits in the second branch, we can delete the branch if it is no longer needed. This will provide a linear commit history.

**How squash merging works?**
- When you perform a squash merge (using `git merge --squash <feature-branch>`), Git collects all the changes from the feature branch and stages them as if they were made in a single commit.
- You then create one new commit on the target branch that contains all the changes from the feature branch.
- The individual commits from the feature branch are **not** included in the target branch’s history—only the squashed commit appears.

The syntax command will be:
```shell
git merge --squash <branch-name>
```
After the merge is complete, git will stage the changes and you can create a new commit.
>[!Note]
>Since the new squash commit is not a merge commit, running `git branch --no-merge` will display the branch. This is because it wasn't merged with the main using a merge commit.

After the merge is complete, delete the branch or it may create confusion in the future.
```shell
git branch -D <branch-name>
```
# Rebasing
- **Rebasing** in Git is a process that moves or combines a sequence of commits from one branch and re-applies them onto another branch
-  This effectively changes the base of your branch to a new commit.
- Useful for maintaining a linear project history.

![[rebase.png | 700]]
- Now, if we need to merge master with feature, we can use a fast-forward merge.

>[!CAUTION]
>We need to be careful while using rebasing. This is because rebasing rewrites history.
>This can be understood by learning how rebasing works internally.

**How does git rebasing work?**
- When you rebase, Git takes the commits from your current branch that are not in the target base branch and "replays" them one by one on top of the latest commit of the base branch.
- Internally, this creates new commits with new hashes, even if the content is the same as the original commits.
- The result is as if your work started from the tip of the base branch, making the history appear linear and clean.
- Even though the contents of the commit are same, the newer commits are different from the original commits. In git, commits are immutable and can not be changed.
## Rebase Operation
In the above example, if we wish to rebase `feature` to `master`, we need to do the following:
1. Switch to `feature` branch.
2. Run the rebase command to change the base of feature branch.
```shell
git rebase master
```
3. After the rebase is complete, run `git merge feature` to move the master pointer to the HEAD. Git will do a fast forward merge.
### Handling Conflict While Rebasing
If there is a conflict, the process of resolution is same. We need to resolve the conflict and tell git to do one of the following:
- `--continue`: Continue with the next conflict, if the current conflict id resolved.
- `--skip`: Skip the current conflict and continue with the next one.
- `--abort`: Abort the rebase operation.
# Cherry Picking
**Cherry picking** in Git is the process of selecting specific commits from one branch and applying them to another branch, rather than merging or rebasing all changes from the source branch.
![[cherry-picking.png | 400]]
**How cherry-picking works?**
- When you run `git cherry-pick <commit-hash>`, Git applies the changes introduced by that commit to your current branch, creating a new commit with a different hash but the same content as the original.
- Unlike merging or rebasing, which operate on entire branches or ranges of commits, cherry picking targets only the commits you specify.

**Typical Use Cases**
- **Backporting bug fixes:** Move a fix from a development branch to a stable or release branch without merging unrelated changes.
- **Applying hotfixes:** Quickly apply a critical fix from one branch to another, such as from development to production.
- **Correcting misplaced commits:** If a commit was made on the wrong branch, cherry-pick it to the correct one.
- **Reusing changes:** Apply the same update across multiple branches without merging all branch history.

It is also possible to cherry-pick multiple commits:
```shell
git cherry-pick <commit1> <commit2> <commit3>
```
Or a range of commits:
```shell
git cherry-pick <start-commit>^..<end-commit>
```
# Picking Files From Another Branch
To pick a file from another branch, we can use the `restore` command with the `--source` option set to the branch we want to retrieve the file from.
```shell
git restore --source=<branch-name> -- <file-name>
```
