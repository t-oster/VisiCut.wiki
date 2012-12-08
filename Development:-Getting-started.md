This is a guide for people who want to start contributing to VisiCut as a developer.

Work in progress, please continue this! It should explain everything from zero until the final pull-request is merged into VisiCut.


Create account at github
VisiCut github fork:
... TODO normal github fork

`cd $your_repository`
`git submodule init`

`# update`
`git submodule update`
`git fetch origin`
`git fetch upstream`
`git merge upstream/develop`

`# create a branch for your changes`
`git branch advanced-mappings`
`git checkout advanced-mappings`

`netbeans .`
* Project -> Run
* close it again
* then start changing everything for this specific item
* commit whenever it useful, but only if it compiles and runs
*when it's done: commit to your repo, send pull-request
* don't mix up different changes - everytime you commit to this branch, the pull-request will change!
* create a new branch for every topic you work on
