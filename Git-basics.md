#  The fundamental difference:  SVN has 1 repository, git has multiple repositories

Subversion uses just a single, shared repository for each project.  All changes are committed from the developers' working copies directly to that single, shared repository.

Git has a different approach. In addition to the shared repository, each developer also has their own local, private repository (plus a working copy).  Developers commit changes from their working copy to their local, private repository.  Then they push changes from their local, private repository to the shared repository.

In simple terms:  
SVN: shared repository <-> working copy<br>
git: shared repository <-> private repository <-> working copy 

## Why does git add private repositories?

1. You can track your code changes, even if you don't currently have write access to the shared repository.
1. Committing changes to your local repository is much faster than committing changes over the internet to a shared repository. So you can quickly make several commit changes to your local repository during testing, and then periodically push your updates to the shared repository.

## What if I just want to commit directly to the shared repository, without creating a local repository?

TBD

# Creating a working copy

* SVN:  svn checkout https://svn.example.com/repos/MyRepo/MyProject/trunk MyWorkingCopy
* git:  git clone https://git.example.com/repos/MyRepo/MyProject -b master MyWorkingCopy

The "git clone" command will create both a private repository and a working copy for the developer. In git, the primary development branch is normally called "master" rather than "trunk". (Note: some git repositories may choose a name other than "master" for the primary development branch).

## Adding new files or directory to the working copy

* SVN: svn add foo.cs<br>
* git: git add foo.cs

## Renaming files or directories in the working copy
* SVN: svn move foo.cs bar.cs<br
* git: git mv foo.cs bar.cs

## Copying files or directories in the working copy
* SVN: svn copy foo.cs bar.cs
* git:
    * Step 1, copy the file the way you normally would (ex: cp foo.cs bar.cs)
    * Step 2, add the copy: git add bar.cs

## Deleting files or directories from the working copy
* SVN: svn delete foo.cs
* git: git rm foo.cs

# Update working copy from shared repository
* SVN: svn update
* git: 
    * Step 1, commit working copy changes to your local private repository: git commit -a -m "change msg"
    * Step 2, pull the latest changes from the shared repository: git pull

# Commit changes to shared repository
* SVN: svn commit -m "My Descriptive Log Message"
* git: 
    * Step 1, commit working copy changes to local private repository:  git commit -a -m "My Descriptive Log Message"
    * Step 2, push changes from local private repository to shared repository:  git push

As mentioned earlier, git allows a developer to commit multiple changes to the local private repository before pushing changes to the shared repository:
1. Make change 1
1. git commit -a -m "change 1"
1. Make change 2
1. git commit -a -m "change 2"
1. git push



