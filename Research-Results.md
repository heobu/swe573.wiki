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

* Merge a branch to this branch: git merge [the other branch name (to be merged here)]

* Rebase this branch onto another branch: git rebase [the other branch name] 

**For example:** Rebase a new branch onto an old branch.
1. git checkout [the old branch]
2. git pull --rebase
3. git checkout [the new branch]
4. git rebase [the old branch]

# Wikidata
Wikidata is a database supporting all Wikimedia wikis including Wikipedia. It is a central repository providing data that can be dynamically downloaded and used by multiple projects, not requiring individual maintenance effort for each project.

A detailed glossary about the terms associated with Wikidata can be found [here](https://www.wikidata.org/wiki/Wikidata:Glossary).

Wikidata can be retrieved in a number of ways including [Wikidata API](https://www.mediawiki.org/wiki/Wikibase/API).

[Source](https://www.wikidata.org/wiki/Wikidata:Introduction)

## Wikidata Items
Data is stored as items in the Wikidata repository.

Each item has:
* a label,
* a description,
* a number of aliases.

This data can be retrieved via an HTTP GET request such as:

https://www.wikidata.org/w/api.php?action=wbgetentities&sites=enwiki&titles=Berlin&props=descriptions&languages=en&format=json

### In detail:

URL: http://www.wikidata.org/w/api.php

Tokens:
* action=wbgetentities _Retrieve data from the repository._
* sites=enwiki _Data source. Example: "enwiki" for English Wikipedia._
* titles=Berlin _Page title for the data source. Example: "Berlin"_
* props=descriptions
* languages=en _Results language._
* format=json _Output format. Example: "json"_

[Source](https://www.mediawiki.org/wiki/Wikibase/API)