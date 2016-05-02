`# go to the main branch of the repository`
`git checkout master`

`# get the changes`
`git pull`

`# create a new branch (to create a copy of master branch, make sure you're on master and have pulled)`
`git checkout -b BRANCHNAME`

`# to add with local changes to a list of files to be uploaded to the repository (ie: files staged for commit)`
`git add FILENAME`

`# to commit these added files to a local (this computer) branch in this repository `
`git commit -m "Message about changes made."`

`# to push added and committed files to the remote (server) repository on the current branch`
`git push origin BRANCHNAME`

`# when files are pushed to the remote repository, we can issue a Pull Request from GitHub to pull changes from BRANCHNAME into the master branch`
`# the changes will be code-reviewed and tested before being merged into the master branch`

`# if you have accidentally changed a file and want to revert it back to the original`
`git checkout FILENAME`

`# to see the changed and untracked files in the git workspace`
git status

`# to see the differences in a changed file`
git diff FILENAME