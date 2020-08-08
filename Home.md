Welcome to the git-for-SVN-users wiki!

#  The fundamental difference:  SVN has 1 repository, git has multiple repositories

Subversion uses just a single, shared repository for each project.  All changes are committed from the developers' working copies directly to that single, shared repository.

Git has a different approach. In addition to the shared repository, each developer also has their own local, private repository (plus a working copy).  Developers commit changes from their working copy to their local, private repository.  Then they push changes from their local, private repository to the shared repository.

In simple terms:  
SVN: shared repository <-> working copy
git: shared repository <-> private repository <-> working copy 

## Why does git add private repositories?

1. You can track your code changes, even if you don't currently have write access to the shared repository.
1. Committing changes to your local repository is much faster than committing changes over the internet to a shared repository. So you can quickly make several commit changes to your local repository during testing, and then periodically push your updates to the shared repository.

## What if I just want to commit directly to the shared repository, without creating a local repository?

TBD

# Creating a working copy

SVN:  svn checkout https://svn.example.com/repos/MyRepo/MyProject/trunk MyWorkingCopy
git:  git clone https://svn.example.com/repos/MyRepo/MyProject -b master MyWorkingCopy

The "git clone" command will create both a private repository and a working copy for the developer. In git, the primary development branch is normally called "master" rather than "trunk"

# Committing changes

SVN: svn commit -m "My Descriptive Log Message"
git: 
* Step 1, commit to local private repository:  git commit -m "My Descriptive Log Message"
* Step 2, push changes from local private repository to shared repository:  git push

As mentioned earlier, git allows a developer to commit multiple changes to the local private repository before pushing changes to the shared repository:
Make change 1
git commit -m "change 1"
Make change 2
git commit -m "change 2"
git push



