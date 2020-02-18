# Git
Git a version control system. A Git repository consists of objects and references to these objects. A number of different Git commands can be used to manage the repository and workflow.

## Basic Git Commands
* Start a repository: git init

* Stage a file: git add [filename]

* Commit the staged changes: git commit -m "[git message]"

* Push the branch to remote: git push [remote] [branch name]

* Pull the remote to the local copy of the current branch and merge: git pull

* Fetch the remote to the local copy: git fetch

* Clone a repository: git clone [repository]

* Checkout a specific branch of the repository: git checkout [branch name]

* Merge a branch to this branch: git merge [the other branch name to be merged to this branch)]

* Rebase this branch onto another branch: git rebase [the other branch name] 

**For example:** Rebase a new branch onto an old branch.
1. git checkout [the old branch]
2. git pull --rebase
3. git checkout [the new branch]
4. git rebase [the old branch]

A cheatsheet can be found [here](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet).