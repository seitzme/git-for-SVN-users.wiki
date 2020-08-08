Welcome to the git-for-SVN-users wiki!

#  The first big difference between SVN and git: SVN has 1 repository, git has multiple repositories

Subversion uses a single, shared repository for each project.  Each developer checks out a working copy of the shared repository.  The developer then commits any changes from their working copy back to the single, shared repository.

In simple terms:  SVN shared repository <-> working copy

Git has a different approach. In addition to the shared repository, each developer first "clones" the shared repository to their own local, private repository. Cloning the shared repository also creates a local working copy for the developer.  

Developers commit any changes from their working copy to their local, private repository.  Finally, developers "push" their changes from their local, private repository to the shared repository.

Again, in simple terms:  git shared repository <-> git private repository <-> working copy 

