Go to the main branch of the repository:

`git checkout master`

Get the changes:

`git pull`

Create a new branch (to create a copy of master branch, make sure you're on master and have pulled):

`git checkout -b BRANCHNAME`

To add with local changes to a list of files to be uploaded to the repository (ie: files staged for commit):

`git add FILENAME`

To commit these added files to a local (this computer) branch in this repository:

`git commit -m "BRANCHNAME Message about changes made."`

To push added and committed files to the remote (server) repository on the current branch:

`git push origin BRANCHNAME`

When files are pushed to the remote repository, we can issue a Pull Request from GitHub to pull changes from BRANCHNAME into the master branch. The changes will be code-reviewed and tested before being merged into the master branch.

If you have accidentally changed a file and want to revert it back to the original:

`git checkout FILENAME`

To see the changed and untracked files in the git workspace:

`git status`

To see the differences in a changed file:

`git diff FILENAME`