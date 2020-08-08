Welcome to the git-for-SVN-users wiki!

# A fundamental difference: multiple, distributed repositories

Subversion uses a single, shared repository for each project.  Each developer checks out a working copy of the shared repository.  The developer then commits any changes from their working copy back to the single, shared repository.

The fundamental difference with git is: in addition to the shared repository, each developer also has their own local, private repository. Developers create their own local, private repository by "cloning" the shared repository.  Cloning the shared repository creates both a local, private repository as well as a working copy for the developer.

Developers can then commit any changes from their working copy back their, local private repository. To make changes in the shared repository, developers have these options:
1. if the developer has permission to write to the shared repository, then they can "push" their changes directly from their local, private repository to the shared repository.
1. if the developer does not have permission to "push" changes directly to the shared repository, they can either
    1. request one of the owners of the shared repository to "pull" changes from the developer's private repository to the shared repository
    2. send a patch to one of the owners of the share repository, and ask the shared repository owner to merge the patch into the shared repository 