# Git-related Stuff

https://www.atlassian.com/git/tutorials/merging-vs-rebasing

| Command | Description |
| --- | --- |
| `git checkout -b FEATURE` | Create and start work on a new branch called FEATURE, which will be a duplicate of the current branch. |
| `git checkout into-branch; git merge from-branch`  | Perform merge (locally) |
| `git merge origin/master` | merge remote master to local branch |
| `git pull origin develop --rebase` | fast forward your master to upstream's, *then* apply your changes on top (https://stackoverflow.com/a/7200641/10254742) |
| `git checkout --track origin/examplebranch` | checkout for Remote Branches, Update: https://stackoverflow.com/a/1783426/10254742 |
| `git branch -d localBranchName` | delete branch locally |
| `git push origin --delete remoteBranchName` | delete branch remotely |
| `git restore --source master dirname` | copy directory from another branch without tracking it. also removes files according to source branch. |
|`git tag -d <tag_name>`|Delete a local Git tag|
|`git push --delete origin <tag_name>`|Delete a remote Git tag|
|`git tag <tag_name>; git push origin --tags`|Create and push a new Git tag|


## Squash commit history

Use GitHub: https://github.blog/2016-04-01-squash-your-commits/

Or use Git rebasing:

```
# start on your feature branch

# fast forward your develop to upstream's, *then* apply your changes on top 
git pull origin develop --rebase 

# if conflicts occur:
# solve them 
git add editedFiles
git rebase --continue
# maybe solve further conflicts

# count commits
git log --oneline | head

git rebase -i HEAD~10  # adjust commit count
# "pick" first, "squash" others 
# (see https://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html)
```

![Merge Method](https://github.com/tripl3a/wiki/blob/master/images/git-merge_method.png)

## Split a PR into smaller PRs (and squash commit history)

If you can't cherry-pick, b/c you want changes from multiple commits or just subparts of a single commit, do:

```bash
# create new branch for PR from feature branch
git checkout -b pr-branch-1 feature-branch

# soft reset to master
git reset --soft master

# unstage unwanted changes
# then commit

git push --set-upstream origin pr-branch-1
```

## How can I rollback a github repository to a specific commit?

```
git reset --hard <old-commit-id>
git push origin <your_branch_name> -f
```

Note: Using this is dangerous in a collaborative environment: you're rewriting history

## Keeping a fork up to date

1. Clone your fork:

```bash
git clone git@github.com:YOUR-USERNAME/YOUR-FORKED-REPO.git
```

2. Add remote from original repository in your forked repository:

```bash
cd into/cloned/fork-repo
git remote add upstream git://github.com/ORIGINAL-DEV-USERNAME/REPO-YOU-FORKED-FROM.git
git fetch upstream
```

3. Updating your fork from original repo to keep up with their changes:

```
git pull upstream master
```

Source: https://gist.github.com/CristinaSolana/1885435

## “pull request” a specific commit

Create a new branch with just that change:

```bash
$ git fetch --all
$ git checkout -b my-single-change upstream/master
$ git cherry-pick b50b2e7
$ git push -u origin my-single-change
```

Then create the PR from that branch.

The above assumes you've set up upstream as a remote. If not, do this first:

```bash
git remote add upstream https://github.com/user/repo.git
```

Source: https://stackoverflow.com/a/34027874

## New repository

```
cd git-reps
mkdir wiki
git init wiki

cd wiki
git remote add origin https://github.com/tripl3a/wiki.git
git pull origin master
```

## Add stuff

```
# commit all changes:  
git commit -a
# Push the changes in your local repository to GitHub:
git push origin master
```

## Remove stuff

```
# unversion a file
git rm --cached <filename>
```

## Configure SSH (for GitLab.com) on Linux

1.) generate a new key-pair:

```
ssh-keygen -t rsa -C "triple_a@mailbox.org" -P "" -q -f ~/.ssh/gitlab_rsa
```

2.) propagate the new key

```
eval $(ssh-agent -s)
ssh-add ~/.ssh/gitlab_rsa
```

3.) edit .ssh/config

```
# GitLab.com
Host gitlab.com
  Preferredauthentications publickey
  IdentityFile ~/.ssh/gitlab_rsa
```

4.) test setup

```
ssh -T git@gitlab.com
```
5.) clone repo

```
git clone git@gitlab.com:tripl3a/transfer-learning-for-hatespeech-detection.git
```


## Create SSH Key for GitLab on Windows

### Voraussetzungen

*  Git Bash muss installiert sein

### Vorgehen

*  unter Windows Git Bash öffnen und eingeben:

```bash
ssh-keygen -t rsa -C "your.email@example.com" -b 4096
```

*  die eigene Mail Adresse sollte eingesetzt werden
*  als Speicherort ist der Default gut
*  den SSH Key ohne Passphrase erstellen (leere Eingabe) - warum siehe
   hier:
   https://code.visualstudio.com/docs/editor/versioncontrol#_common-questions
*  die Datei `id_rsa.pub` anzeigen lassen (keinesfalls id_rsa ohne
   pub), diese Datei liegt unter `C:\Users\<username>\.ssh`
*  den inhalt der Datei in GitLab einfügen:
  * Profilbild klicken (oben rechts)
  * Settings
  * SSH Keys
  * Inhalt bei Key einfühen
  * Add Key klicken