# Viewing Commit History
To view the commit history, use:
```shell
git log
```
There are various options that can be provided along with the `git log` command:
- `--oneline`: Displays the commit history in a single line format containing the commit hash and message.
- `--stat`: Shows a summary of changes made in each commit, including the number of insertions and deletions for each file. We can combine `--stat` with `--online` for a more concise view. It is useful when you need to see the impact of each commit, in terms of number of lines modified, without diving into the full diff.
- `--patch`: Shows full diff (patch) of changes introduced in each commit. It is more detailed as it shows the actual content modification. It can also be combined with `--oneline`.
# Filtering The History
**Filter by number of commits:**
To see the last specific number of commits, we can use `-<int>` with `git log` command.
**For example,** the following command will display the last three commits:
```shell
git log --oneline -3
```
****
**Filter by author:**
To see the commits made by a specific author, use `--author="author-name"`.
**For example,**
```shell
git log --oneline --author="author-name"
```
> This command will display all the commits whose author name contains the string provided in the `--author`.

****
**Filter by date:**
To see the date before or after a specific date, use `--before="YYYY-MM-DD"` or `--after="YYYY-MM-DD"`.
**For example,** the following command will show all the commits made after 15th of May, 2025.
```shell
git log --oneline --after="2025-05-15"
```
> We can also use relative dates like yesterday, one week ago, etc.

****
**Filter by commit message:**
To see the commits that contain a specific commit message, we can use:
```shell
git log --grep="key"
```
The command will list all the commits that contains the provided key in their commit message.
>[!Important]
>The search is case sensitive.

****
**Filter by content:**
To see the commits that made specific modifications to content, we can use:
```shell
git log -S"fun()"
```
The above command will display all the commits that have added `fun()` to their content.

To view the content that was modified in the commit, we can use the combination of various filters:
```shell
git log --oneline -S"fun()" --patch
```
****
**Filter by range:**
```shell
git log <start-commit-hash>..<end-commit-hash>
```
- The above command will display all the commits that are between the start and end commits. 
- The end commit is inclusive and will be included in the result, however, start commit will not be included. 
- They will be ordered from most recent to least recent.
****
**Filter by file modified:**
To see the commits that have modified a specific file, use:
```shell
git log <file-name>
```
>[!Important]
>If the command outputs an error reporting that the file name is ambiguous, we have to use `--` to separate the file name from the options.
>**For example,** `git log --oneline -- <file-name>`
# Formatting The log Output
To format the output of the `git log` command:
```shell
git log --pretty=format:"Formatted String"
```
In the above command, we can provide a formatted string with placeholders, which will be replaced by git while displaying the output of the command.

> A detailed list of placeholders that expand to information extracted from the commit can be found on [this](https://git-scm.com/docs/git-log) page.

Some of the most common placeholders include:

| **Placeholder** | **Description**                                |
| --------------- | ---------------------------------------------- |
| `%H`            | commit hash                                    |
| `%h`            | abbreviated commit hash                        |
| `%T`            | tree hash                                      |
| `%t`            | abbreviated tree hash                          |
| `%P`            | parent hash                                    |
| `%p`            | abbreviated parent hash                        |
| `%an`           | author name                                    |
| `%ae`           | author email                                   |
| `%al`           | author email local part (part before @)        |
| `%ad`           | author date (format respects `--date= option`) |
| `%cd`           | commit date                                    |
We can also change colors of the formatted output by specifying the color after `%C`.
**For example,** to change the color of the author name to green, we can use:
```shell
git log --pretty=format:"%Cgreen%an%Creset committed %h on %cd"
```
Various placeholders to change the output color:

| **Placeholder** | **Description**       |
| --------------- | --------------------- |
| `%Cred`         | switch to color red   |
| `%Cgreen`       | switch to color green |
| `%Cblue`        | switch to color blue  |
| `%Creset`       | reset color (white)   |
# Creating Aliases
We can create custom aliases for git commands.
**For example,** to set up an alias for `git log --pretty option`, we can use:
```shell
git config --global alias.lg "log --pretty=format:'%an committed %h'"
```
Now, `git lg` will act like `git log --pretty=format:"%an committed %h"`
A very useful trick is to set up an un-stage command. 
```shell
git config --global alias.unstage "restore --staged ." 
```
This command will un-stage all the staged changes.
# Viewing A Commit
To view a commit, we can use `git show` command. We can use a commit hash or a relative reference using the head pointer.
**For example,** to view a commit 2 steps before the HEAD, we can use:
```shell
git show HEAD~2
```
This command will show the detailed commit information like:
- Commit hash
- Author name and email ID
- Commit date
- Commit message
- Detailed diff (changes that were made in the commit)

If we wish to view the final version of a specific file in a specific commit, we can use:
```shell
git show HEAD~2:path/to/file.txt
```
If we wish to only see the files that were changed in any specific commit, we can use:
```shell
git show HEAD~<int> --name-only
```
The above command will only show the name of the file that was altered in the commit.
To see the operation which file was added, modified or deleted, we have to use:
```shell
git show HEAD~<int> --name-status
```
# Viewing The Changes Across Commits
```shell
git diff HEAD~2 HEAD
```
The above command will show all the changes that were made from 2 commits before HEAD till the current HEAD.
To see the changes in a specific file, we can use:
```shell
git diff HEAD~2 HEAD <file-name>
```
We can also use flags like:
- `--name-only` along with the diff command to see only the names of the files that were changed in the commits.
- `--name-status` to view the status of the changes along with the file names.
# Checking-out A Commit
We can change the HEAD pointer to point to any specific commit and make changes to our local working directory. This is helpful for any experimentation or viewing the older versions of the project. (See [[Branching]]).
```shell
git checkout <commit-reference>
```
We can use commit hash or relative reference (for e.g., `HEAD~2`) for commit-reference in the above command.

**For example,**
```shell
git checkout HEAD~9
```
After running the above command, the HEAD pointer will move 9 commits earlier from the latest commit.
Upon running `git log --oneline`, we can verify this. 
To see all the logs of the current branch, we can use: `git log --oneline --all`.

To return back to the master pointer (latest commit), 
```shell
git checkout master
```

Specifically, `git checkout` command is used to switch between branches, or to restore files to a previous state. It has several use cases:
## 1. Switching Branches
The following command switches your working directory to the specified branch. 
```shell
git checkout <branch-name>
```
- All files in your current working directory will be updated to match that branch.
- You must commit or stash any changes before switching branches, or git may prevent branch switching to avoid losing work.
## 2. Restoring Files
Before `git restore` was introduced in Git 2.23, `git checkout` was used to discard local changes to a file to match the version of file in the latest commit (HEAD).
```shell
git chechout -- <file>
```
## 3. Checking Out A Specific Commit Or Tag
Checkout command also be used to move to a specific commit int he current branch (detached HEAD state).
```shell
git checkout <commit-hash>
```
This makes it so that you are not on any specific branch but are viewing a past snapshot of the repository.
# Finding Bugs Using Bisect
- It is a debugging tool in git that helps you find the commit that introduced a bug.
- It uses **binary search** which takes log(n) time.

**How it works:**
1. You mark a bad commit (where the bug is present).
2. You mark a good commit (where the bug was not present).
3. Git checks out a commit halfway between them.
4. You test it and tell git if it's good or bad.
5. Git continues this process until it finds the commit the introduced the bug.

**Step 1: Start the bisect tool:**
```shell
git bisect start
```
**Step 2: Mark the current commit as bad (buggy):**
```shell
git bisect bad
```
**Step 3: Mark an earlier commit where things were working (good commit):**
```shell
git bisect good <commit-hash>
```

Now, git will check a commit halfway through the good and bad commits.
Test the selected commit. 
If it's good, then run: `git bisect good`
If it's bad, then run: `git bisect bad`
Continue the process until you find the first bad commit.

After you've found the first bad commit, use:
```shell
git bisect reset
```
This command will return you to the branch and commit you were on before running bisect.

>[!Note]
>You can automate the test using `git bisect run ./test-script.sh`
>Git will automatically mark the commits as good or bad on the script's exit code:
>- `0` = good
>- `1` = bad
>- `125` = skip
# Finding Contributors Using `Shortlog`
`git shortlog` summarizes **`git log` output grouped by author**, typically showing the **number of commits per author** and the **commit messages** in a compact format.
There are several options that we can use to filter or format the output of the `shortlog`:
- `-c`: group by committer rather than author
- `-n`: sort output according to the number of commits per author
- `-s`: suppresses commit messages, only displays the commit count per author
- `-e`: shows the email address of each author
# Viewing The History Of The File
To see the commits that have touched a file, we can use:
```shell
git log -- <file-name>
```
- To get a less verbose output, we can use the `--oneline` option.
- We can also use `--stat` option to see the number of insertions and deletions made in each commits.
- To see the actual changes in the commits, we can use `git log --patch -- <file-name>`.
# Restoring A Deleted File
To restore a deleted file, we can follow the following steps:

**Step 1: See which commits have touched the file**
```shell
git log --oneline -- <file-name>
```

**Step 2: Check each commit for deletion of the file and copy the hash of the parent of that commit**
This is because the parent of the commit that deleted the file will have the correct version of the deleted file.

**Step 3: Check out the file from the correct commit**
```shell
git checkout <commit-hash> <file-name>
```

Now the working directory will have the correct version of the deleted file restored.
# Blaming
Using the blame tool, we can find the author who last modified each line of the file and when.
```shell
git blame -- <file-name>
```
- This shows the commit hash, author, timestamp, and the line content.
- We can use the `-e` option to show the email ID of author instead of the author name.
- The `blame` command will by default show all the line in the file. To see specific lines, we can specify the start and end. 

**For example,**
```shell
git blame -L 1,3 -- <file-name>
```
The above command will only display information about the first three lines in the file.
## Common Options
**Blame a specific commit range**
```shell
git blame HHEAD~10..HEAD <file-name>
```
Blames only lines changed in the last 10 commits.

**Ignore whitespace changes**
```shell
git blame -w <file-name>
```

**Blame with detailed commit info**
```shell
git blame --show-email <file-name>
```
Shows author email alongside the name.
# Tagging
- It is a way to mark specific points in your commit history as important, usually to denote releases (e.g., `v1.0.0`, `v2.1.1`).
- Tags are like **bookmarks** — they don’t move like branches and are typically used for **version control**, deployment, and release tracking.

**There are 2 main types of tags in git:**
## Lightweight Tags
- A **lightweight tag** in Git is a simple, quick way to label a specific commit. 
- It acts as a named pointer or bookmark to a commit, without storing any additional metadata such as the tagger’s name, date, or a message.

To create a lightweight tag, use:
```shell
git tag <tagname> <commit-hash>
```
- In the above command, if the `commit-hash` is omitted, it will associate the specified ag with the head.
- The above command will associate the `tag-name` to the `commit-hash` and we can use the `tag-name` instead of `commit-hash` to refer to this specific commit.
- **For example,** if `tag-name` is `v1.0`, then `git show v1.0` will display the commit referenced by the tag.

**Key Characteristics:**
1. **No extra metadata:** Unlike annotated tags, lightweight tags do not store information about who created the tag, when it was created, or any message. They are just a reference to a commit hash.
2. **Creation:** You create a lightweight tag with `git tag <tagname>`. For example, `git tag v1.0` creates a lightweight tag named `v1.0` pointing to the current commit.
3. **Use cases:** Lightweight tags are best for quick, internal references, temporary bookmarks, or private labels. They are not recommended for public releases or situations where traceability and context are important.
4. **Comparison to annotated tags:** Annotated tags are full Git objects and include metadata (author, date, message), and are generally used for marking release points. Lightweight tags are just names for commits, with no extra data.
## Annotated Tags
- They are complete git objects in the git database.
- They are a special kind of tag in git that store additional metadata.
- They are used for marking important points in the repository's history and are recommended for marking release versions.

**Key Features of Annotated Tags:**
1. **Metadata storage:** Annotated tags store the tagger's name, email, and the date the tag was created, along with a tagging message.
2. **Tag message:** You can add a descriptive message to an annotated tag, providing context about the reason for the tag or details about the release.
3. **Security:** Annotated tags can be signed and verified with GNU Privacy Guard (GPG), adding a layer of authenticity and integrity to the tag.
4. **Permanent reference:** Since annotated tags are full objects, they serve as permanent, traceable references to specific commits.
5. **Recommended for releases:** Best practices suggest using annotated tags for public releases, as they contain all relevant information about the tag’s creation and purpose.

To create an annotated tag,
```shell
git tag -a <tag-name> -m "message"
```
- `git show <tag-name>` will display the metadata of the tag along with the entire commit.
## Viewing the list of tags
To view the full list of tags, use:
```shell
git tag
```
To view the list of tags along with the messages:
```shell
git tag -n
```
- For lightweight tags, git will display the commit message.
- For annotated tags, the message provided at the time of tag creation will be displayed.
## Deleting A Tag
```shell
git tag -d <tag-name>
```
