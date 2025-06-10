**Bad History:**
- Poor commit messages.
- Large commits - contain unrelated changes.
- Small commits - scattered changes.

**Creating a clean and meaningful history:**
- Squash small, related commits into a single commit.
- Split large commits into multiple meaningful commit.
- Reword commit messages.
- Drop unwanted commits.
- Modify commits to include certain files.

>**Golden rule of rewriting history:** Don't rewrite a public history.
>On the other hand, rewriting private history is perfectly fine.
# A Case Of Rewriting Public History
Consider the following scenario, we have our local repository and a remote repository:
![[intial-local-remote.png | center]]

Let's say we modify `B`. Since, commits in git are immutable, git will create another commit, `B*`, in case we want to recover it later. 
![[modified-B-local.png | center]]

Now, if we try to push the changes in the local repository to remote, git will reject the push.
This is because, the local branches have diverged. To successfully, push the changes, we have to merge the changes and then push.
![[merged-B-local-push.png | center]]

This will result in an unnecessary non-linear history. 
Let's look at an alternative solution:

We are back at the modified state of our local commit and the branches have diverged. Git will reject the operation if we try to push now.
![[modified-B-local.png]]

Instead of creating a merge commit, we can try:
```shell
git push --force
```
This command will force git to drop the previous commit in the remote repository and replace it with the modified commit.
In the local repository, git will attach `origin/master` to `master`, creating a simple linear history.
![[git-push-force.png | center]]
## Force - Explained
- The `git push --force` command is used to forcefully update a remote branch with your local branch's commit history, overwriting any changes on the remote that do not exist in your local branch. 
- This is different from a standard `git push`, which only works if your local history is a direct extension of the remote branch (a "fast-forward") and will fail if there are conflicting changes.

**How it works:**
- When you run `git push --force`, Git disregards the usual safety checks and replaces the remote branch's commit history with your local branch's history, even if this means deleting commits that exist only on the remote.
- This is commonly used after rewriting commit history locally, such as after performing a rebase or squashing commits, and you want the remote branch to match your local changes exactly.

**Risks and warnings:**
- **Destructive:** Using `--force` can permanently delete commits from the remote repository if those commits are not present in your local branch. This can result in loss of work, especially in shared repositories.
- **Collaboration Danger:** If others have pushed changes to the remote branch that you haven't incorporated locally, `git push --force` will overwrite and erase their work.
- **Best Practice:** Avoid using `--force` on shared branches (like `main` or `develop`). Instead, use `--force-with-lease`, which adds a safety check to ensure you don't overwrite others' work that you haven't seen. This command checks if the remote branch has changed since your last fetch/pull and will abort if it detects new commits, helping prevent accidental data loss.

**Use cases:**
- After rewriting history with commands like `git rebase`, `git commit --amend`, or squashing commits, and you need the remote to reflect the new history.
- Removing sensitive information or mistakes from the commit history that have already been pushed to the remote.
# Undoing Commits
In case we want to undo the current commit (`head`), there are 2 possible cases:

**Case 1: We have already pushed the commit and other people may have based their work on top of that commit.**
In this case, we should revert the commit (See [[Branching#Reverting A Commit]]). Removing the current commit will cause other's works to be discarded as well.
```shell
git revert <target-commit>
```
To revert a range of commits, we can use:
```shell
git revert <from-commit>..<to-commit>
```
**For example:**
```shell
git revert HEAD~3..HEAD
```
This command will revert `HEAD`, `HEAD~1`, and `HEAD~2` in that same order, one-by-one.
The `<from-commit>` will not be reverted but the `<to-commit>` will be.
However, this approach pollutes the history even more. We can simplify the process in just a single commit by using:
```shell
git revert --no-commit HEAD~3..
```
The above command tells git to apply the changes needed to revert the commit, but not to create a new commit automatically. Instead, all the changes will be staged and we can commit them using a single commit.

**Case 2: We haven't pushed the changes and wish to undo the changes locally.**
In this case, we can use the `reset` command to reset the current commit. (See [[Branching#Rewriting History - `reset`]])
```shell
git reset --hard <target-commit-hash>
```
There are different reset options we can use:
![[reset-options.png | 300]]
# Recovering Lost Commits
Since git commits are immutable, we can recover commits if we accidentally lost them.
The command which is helpful for this purpose is the `git reflog` command.
## `git reflog`
- It is short for reference log.
- It records updates to the tips of branches and other references in your local repository.
- It maintains a chronological log of where your branch heads and `HEAD` pointer have been, tracking every change—even those not visible in the regular commit history.

**Key Features:**
- **Tracks All Reference Updates:** Records every time you make a commit, switch branches, rebase, reset, merge, or perform other actions that move `HEAD` or branch pointers.
- **Local History Only:** The `reflog` is stored locally and is not pushed to or fetched from remote repositories.
- **Recovery Tool:** Allows you to recover lost commits and branches, even if they are no longer referenced by any branch or tag and are missing from `git log`.
## Applications
**Viewing the `reflog`:**
```shell
git reflog
```
This displays a list of recent actions that updated `HEAD` or branch references, including the commit hash, the `reflog` index (e.g., `HEAD@{0}`), and a description of the action.

To see the `reflog` of any specific branch, use:
```shell
git reflog show <branch-name>
```

**Restore lost commits:**
```shell
git checkout -b <branch-name> <commit-hash>
```
The above command recreates a branch at the desired commit.

If you accidentally delete a branch or reset to an earlier commit, you can use the `reflog` to find the commit hash of the lost state and recover it by using the `reset` command.
**For example,**
```shell
git reset --hard HEAD@{1}
```

**Reference past states:**
```shell
git checkout HEAD@{2}
```
You can use entries like `HEAD@{2}` to refer to the state of your repository at a specific point in the `reflog` history. This checks out the repository as it was at that point.
The above command will lead to a detached head state.
# Amending The Last Commit
To amend the last commit, make the necessary changes to the directory. 
After that, stage the changes in the index (staging area).
Use the `--amend` option with the `commit` command to amend the last commit (where the current HEAD is).
```shell
git commit --amend -m "message"
```
The above command will create a new commit with all the changes in the last commit along with the new changes and replace it with the last commit.
On the surface, it appears that we have modified the last commit, however, git has created a different commit. The modified commit and the last commit are not same.

**Adding a new file to the last commit:**
The process to include a new file in the last commit is the same.
Create a new file, stage it to the staging area and then use the following command, to amend the last commit.
```shell
git commit --amend -m "message"
```

**Removing a file from the last commit:**
To remove a file from the last commit, we can use the `reset` command with `--mixed` option. (See [[Branching#Rewriting History - `reset`]])
```shell
git reset --mixed HEAD~1
```
This command will move HEAD to 1 commit before the current commit and un-stage all the changes.

Now, to remove all untracked files, use the `git clean` command. (See [[Git - Basics#Discarding Local Changes]])
**For example,**
```shell
git clean -fd
```
This command will delete all the untracked files along with unracked directories.

In order to remove a tracked file, we'll have to un-track it first.
```shell
git rm --cached <file-path>
```
The above command will remove the file from the staging area but leave the working directory untouched.

Alternatively, to delete the file from both the working directory and the staging area, use:
```shell
git rm <file-path>
```
# Amending An Earlier Commit
To amend an earlier commit, we'll use interactive rebasing. We can provide the `-i` option along with the `rebase` command to the parent of the commit we want to amend.
```shell
git rebase -i <commit-hash-of-parent-of-commit-that-is-to-be-modified>
```
Now git will replay all of the commits after the provided commit hash on top of the provided commit hash.
>[!Note]
>Rebasing is a destructive operation because it rewrites history.

For each commit that comes after the provided commit hash, git will create a new commit identical to that.
![[interactive-rebasing.png | center | 400]]
The command will open up a script in the default text editor and prompt you to edit the script as needed.
- `pick`: Use the commit as is.
- `reword`: Edit the commit message.
- `edit`: Pause and allow you to amend the commit.
- `squash`: Combine this commit with the previous one.
- `fixup`: Like squash, but discard this commit's message.
- `drop`: Remove the commit entirely.

After saving and closing the editor, Git will replay the commits according to your instructions. If you chose to edit a commit, Git will pause and let you amend it (e.g., with `git commit --amend`), then continue with `git rebase --continue`.

If something goes wrong, you can always abort the process and return to the original state using:
```shell
git rebase --abort
```
this command will stop the rebase operation and go back to the previous state before we started rebasing.
## Dropping Commits
While dropping commits, there are chances for conflicts to arise. In case of a conflict, we can either manually try to resolve them, or we can abort the rebase operation by using:
```shell
git rebase --abort
```

> It is always a good idea to know about the changes that were introduced in the commits before and after the commit we are trying to drop. 
## Rewording Commit Messages
To reword commits, we need to perform interactive rebase starting from the parent of the commit we wish to reword. 
While editing the commands to perform while rebasing, use `reword` against the commit you wish to reword.
>[!Important]
>It is important to note that the rebase operation is a destructive operation because it rewrites history.
>It is advised to perform only on the local repository if it hasn't been shared already.
## Reordering Commits
To reorder a commit, run:
```shell
git rebase -i <parent-commit-hash>
```
This will open the default text editor. Change the order of the commits manually, save and close the file.
Git will perform a rebase operation on all the commits following the provided commit hash.
## Squashing Commits (`fixup`)
We have 2 options to squash multiple commits into a single one. We have to run the `git rebase -i` command. We should either pick `squash` or `fixup`.
- The `squash` command will merge the current commit with the previous one and will keep the commit message. It will prompt you to edit the message while squash merging.
- If the commits that we want to squash are not directly next to each other, we can reorder them and then perform squash.
- The `fixup` command works the same way, except it discards the message of the commit being merged with its parent and doesn't prompt you to enter any message. The commit message of the parent is used.
## Splitting A Commit
To split a commit, note down the hash of the parent commit and run:
```shell
git rebase -i <parent-commit-hash>
```
this will start the interactive rebase operation. Choose to edit the commit you wish to split, save the file and close it.
Upon running the `git log` command, you will see that the HEAD is detached. Now you can reset the HEAD to `HEAD~1` and un-stage any changes you do not wish to include in the current commit.
```shell
git reset --mixed HEAD^
```
This will reset the HEAD to its parent and un-stage the changes.
Make the commits for specific files and once finished, run:
```shell
git rebase --continue
```
Alternatively, you can also `--amend` the current commit.
