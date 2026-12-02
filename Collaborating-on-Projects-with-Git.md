## Overview

This is a guide focused on collaborating on Android projects together with teammates using Git. 

## Setup Git

First, you need to properly setup git for your project:

```bash
git init
```

Next, setup a **.gitignore** file at the **root** with the [contents from this file](https://gist.githubusercontent.com/nesquena/5617544/raw/.gitignore) to ignore files that shouldn't be shared between collaborators.

If you have **already committed files** and need to **remove them after adding the ignore**, you can run this command to remove them before committing.

```bash
git rm -r --cached . 
```

You can now add the initial files to git using the SourceTree or [GitHub Desktop](https://github.com/apps/desktop) client or by typing:

```bash
git add .
git commit -am "Initial commit"
```

Next, make sure you have **setup a repository on github** and then add that repo as the origin:

```bash
git remote add origin git@github.com:myusername/reponame.git
```

and now go ahead and push the code to Github with:

```bash
git push origin master
```

You can also use your favorite Git GUI (for example [GitHub Desktop](https://github.com/apps/desktop)) to do a lot of this process as well.

## Git Workflow

### Pulling Updates

The following outlines how to collaborate with others using git. When first starting a session working on a project, we need to pull any updates pushed by other collaborators:

```bash
git checkout master
git pull origin master
```

### Resolving Merge Conflicts

A merge conflict occurs when two branches have changed the same part of the same file, and then those branches are merged together. For example, if you make a change on a particular line in a file, and your colleague working in a repository makes a change on the exact same line, a merge conflict occurs. 

When this sort of conflict occurs, Git writes a special block into the file that contains the contents of both versions where the conflict occurred:

```text
the number of planets are
<<<<<<< HEAD
nine
=======
eight
>>>>>>> branch-a
```

To complete this type of merge, use your text editor to resolve the conflict, then add the file and commit it to complete the merge. In this case, Git has trouble understanding which change should be used, so it asks you to help out. Refer to [this excellent github guide](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/resolving-a-merge-conflict-using-the-command-line) to resolve these edit merge conflicts.

### Adding New Features

New features should be added in special [feature branches](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell) that allow changes to be made in isolation. First, we can create a new branch to work on:

```bash
git checkout -b my_branch_name
```

Now changes can be locally committed to the branch:

```bash
git add .
git commit -am "Initial commit"
```

You can check your current branch:

```bash
git branch
```

and push changes back to github in a branch with:

```bash
git push -u origin my_branch_name
```

While working on the branch, be sure to rebase with master to pull in mainline changes:

```bash
git checkout master
git pull origin master
git checkout my_branch_name
git rebase master
```

If there are conflicts, they have to be resolved in the files and then you need to run:

```bash
git rebase --continue
```

until all conflicts have been resolved.

Rebasing rewrites the commits on your branch, so if you already pushed the branch, a plain `git push` will now be rejected: Git [refuses to update a remote ref that is not an ancestor of the local ref](https://git-scm.com/docs/git-push). Push the rebased branch with `--force-with-lease`, which replaces the remote branch only if nobody else has pushed to it since your last fetch:

```bash
git push --force-with-lease origin my_branch_name
```

### Creating Pull Requests

When a branch is ready to be merged, a pull request should be opened. Make sure your branch is up to date with master with the rebasing steps above. Then push the branch to github with `git push -u origin my_branch_name` (or `git push --force-with-lease origin my_branch_name` if you pushed it before rebasing).

Go to the repository on github and look for:

![](https://i.imgur.com/hae8B6L.jpg)

Press "Create Pull Request" and then if there's an associated issue then in the **description part of the PR** list the issue number you are closing like this: `closes #23` to automatically close the related issue when this is merged.

Tag your team members so they can review your pull request. When you get approval from your team members then merge the pull request back into the mainline.

### Reverting Changes

If your last commit is working and you want to throw away all of the changes to tracked files you have made since that commit, you can run (with no commit argument, `git reset` defaults to `HEAD`):

```bash
git reset --hard
```

If you want to revert your current code to a past commit:

```bash
git log
...find the commit i.e c1fc1c2d1aa1d37c...
git reset --hard c1fc1c2d1aa1d37c
```

That's it! After running that, your current branch points at the chosen commit and your working tree matches it: all uncommitted changes to tracked files are discarded, and any commits made after that commit are dropped from the branch. For more information, check out this Github guide on [how to undo almost anything with Git](https://github.blog/open-source/git/how-to-undo-almost-anything-with-git/).

## Google Maps Access Across Computers

Often when collaborating on a project with others, you need to have **maps work across multiple computers**. The problem is that the map key fingerprint is different from computer to computer and thus by default maps will only work on the computer that was used to generate the key.

The simplest fix is described in detail within [this stackoverflow post](https://stackoverflow.com/a/9653946/313399) but in short you can get the `debug.keystore` from one of the team members, check that into git and then instruct other team members to replace their `debug.keystore` file with the one from repository. See also [this link](https://groups.google.com/g/android-developers/c/yQUWNas38lI) and [this guide](https://developer.android.com/studio/publish/app-signing#debug-mode). 
