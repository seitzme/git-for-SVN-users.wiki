Welcome to the git-for-SVN-users wiki!

#  The first big difference between SVN and git: SVN has 1 repository, git has multiple repositories

Subversion uses a single, shared repository for each project.  Each developer checks out a working copy of the shared repository.  The developer then commits any changes from their working copy back to the single, shared repository.

In simple terms:  SVN shared repository <-> working copy

Git has a different approach. In addition to the shared repository, each developer first "clones" the shared repository to their own local, private repository. Cloning the shared repository also creates a local working copy for the developer.  

Developers commit any changes from their working copy to their local, private repository.  Finally, developers "push" their changes from their local, private repository to the shared repository.

Again, in simple terms:  git shared repository <-> git private repository <-> working copy 


Git's additional layer of having a local, private repository between the shared repository and the working copy is the first 

Developers can then commit any changes from their working copy back their, local private repository. To make changes in the shared repository, developers then "push" their changes directly from their local, private repository to the shared repository.
1. if the developer does not have permission to "push" changes directly to the shared repository, they can either
    1. request one of the owners of the shared repository to "pull" changes from the developer's private repository to the shared repository.  This is known as a "pull request"
    2. send a patch to one of the owners of the share repository, and ask the shared repository owner to merge the patch into the shared repository 