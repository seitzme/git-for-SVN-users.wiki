#  Why choose git?

Git was designed for use cases where some developers may
* have no write access to the shared repository.
* sometimes have slow (or occasionally no) network access to the shared repository
* have custom changes that they need to maintain, but that should not be committed to the shared repository

This was the situation for Linus Torvalds, who manages the code repository for the Linux kernel. He designed git for these use cases, which are common for global open source projects.

# What makes git different? Multiple repositories

To solve these use cases, git gives each developer their own local repository that is linked to the shared repository. Developers commit changes from their working copy to their local repository. They can also update their local repository by pulling in changes from the shared repository.

If a developer has write access to the shared repository, they can then push changes from their local repository directly to the shared repository.  Otherwise, the developer can ask the owners of the shared repository to pull changes from the developer's repository into the shared repository (this is known as a "pull request").


