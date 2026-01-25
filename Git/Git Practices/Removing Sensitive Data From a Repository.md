**About Removing Sensitive Data From A Repository**
- It is important to note that if the sensitive data you need to remove is a secret (e.g. password/token/credential), as is often the case, then as a first step you need to revoke and/or rotate that secret.
- Once the secret is revoked or rotated, it can no longer be used for access, and that may be sufficient to solve your problem.
- Going through the extra steps to rewrite the history and remove the secret may not be warranted.
# Side Effects of Rewriting History
**High risk of recontamination:** It is easy to re-push the sensitive data back to the repository. If another developer has the repository cloned before you rewrite, and after your re-write, the developer simply runs `git pull` followed by `git push`, the data will return.
To prevent this from happening, they need to discard their clone and re-clone the updated repository, or clean up their code to remove the sensitive information as well.

**Risk of losing other developer's work:** If other developers continue updating branches which contain the sensitive data while you are trying to clean up, you will be forced to either redo the cleanup, or to discard their work.

**Changed commit hashes:** Rewriting history will change the hashes of the commits that introduced the sensitive data and all commits that came after. Any tooling or automation that depends on commit hashes not changing will be broken or have problems.

**Branch protection challenges:** If you have any branch protections that prevent force pushes, those protections will have to be turned off (at least temporarily) for the sensitive data to be removed.

**Broken diff view for closed pull requests:** Removing the sensitive data will require removing the internal references used for displaying the diff view in pull requests, so you will no longer be able to see these diffs. 
This is true not only for the PR that introduced the sensitive data, but any PR that builds on a version of history after the sensitive data PR was merged (even if those later PRs didn't add or modify any file with sensitive data).

**Poor interaction with open pull requests:** Changed commit SHAs will result in a different PR diff, and comments on the old PR diff may become invalidated and lost, which may cause confusion for authors and reviewers. We recommend merging or closing all open pull requests before removing files from your repository.

> SHAs (Secure Hash Algorithms) are a unique 40 character alphanumeric string that serves as a fingerprint for the commits in the repository.
> It is a cryptographic hash (typically SHA-1) that acts as an identifier, ensuring the integrity and traceability of every change made to your code.

**Lost signatures on commits and tags:** Signatures for commits or tags depend on commit hashes; since commit hashes are modified by history rewrites, signatures would no longer be valid and many history rewriting tools (including `git-filter-repo`) will simply remove the signatures. 
In fact, `git-filter-repo` will remove commit signatures and tag signatures for commits that pre-date the sensitive data removal as well. (Technically one can workaround this with the `--refs` option to `git-filter-repo` if needed, but then you will need to be careful to ensure you specify all `refs` that have sensitive data in their history and that include the commits that introduced the sensitive data in your range).

**Leading others directly to the sensitive data:** Git was designed with cryptographic checks built into commit identifiers so that nefarious individuals could not break into a server and modify history without being noticed. That's helpful from a security perspective, but from a sensitive data perspective it means that expunging sensitive data is a very involved process of coordination; it further means that when you do modify history, users with an existing clone will notice the history divergence and can use it to quickly and easily find the sensitive data still in their clone that you removed from the central repository.
# About Sensitive Data Exposure
Removing sensitive data from a repository includes 4 high-level steps:
- Rewrite the local repository using `git-filter-repo`.
- Update the central repository using your locally rewritten history.
- Coordinate with other developers to clean up other clones that exist
- Prevent repeats and avoid future sensitive data spills

If you only rewrite your history and force push it, the data may still persist elsewhere:
- In any clones or forks of your repository
- Directly via their SHA-1 hashes in cached views
- Through any pull requests that reference them

To remove the data from other users' clones, visit this [guide](https://htmlpreview.github.io/?https://github.com/newren/git-filter-repo/blob/docs/html/git-filter-repo.html#_make_sure_other_copies_are_cleaned_up_clones_of_colleagues).

> [!Note]
> Alternatively, you can also contact [Github Support](https://support.github.com/) to remove sensitive data.

If the commit that introduced the sensitive data exists in any forks, it will continue to be accessible there. You will need to coordinate with the owners of the forks, asking them to remove the sensitive data or delete the fork entirely. GitHub cannot provide contact information for these owners.

**Purging a file from your local repository**
You can use `git-filter-repo` to delete files from your local repository.
Follow the steps outlined in [this article](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository#purging-a-file-from-your-local-repositorys-history-using-git-filter-repo) to learn how.

**Fully removing data from GitHub**
After using git-filter-repo to remove the sensitive data and pushing your changes to GitHub, you must take a few more steps to fully remove the data from GitHub.
Follow the steps in [this article](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository#fully-removing-the-data-from-github) to learn how.
# Avoiding Accidental Commits Of Sensitive Data
There are a few things you can do to avoid committing or pushing things that should not be shared:
- If the sensitive data is likely to be found in a file that should not be tracked by git, add that filename to `.gitignore` (and make sure to commit and push that change to `.gitignore` so other developers are protected).
- Avoid hardcoding secrets in code. Use environment variables, or secret management services like Azure Key Vault, AWS Secrets Manager, or `HashiCorp` Vault to manage and inject secrets at runtime.
- Create a pre-commit hook to check for sensitive data before it is committed or pushed anywhere, or use a well-known tool in a pre-commit hook like git-secrets or `gitleaks`. (Make sure to ask each collaborator to set up the pre-commit hook you have chosen.)
- Visual programs, like `Github Desktop` or `gitk`, generally make it easier to see exactly which files will be added, deleted, and modified with each commit.
- Avoid the catch-all commands git add . and git commit -a on the command line—use git add filename and git rm filename to individually stage files, instead.
- Use git add --interactive to individually review and stage changes within each file.
- Use git diff --cached to review the changes that you have staged for commit. This is the exact diff that git commit will produce as long as you don't use the -a flag.
- Enable push protection for your repository to detect and prevent pushes which contain hardcoded secrets from being committed to your codebase. For more information, see [about push protection](https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection).