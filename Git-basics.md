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



