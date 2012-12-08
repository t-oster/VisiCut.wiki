This is a guide for people who want to start contributing to VisiCut as a developer.

**Work in progress, please continue this!** It should explain everything from zero until the final pull-request is merged into VisiCut.

**TODO** merge https://amedeo.informatik.rwth-aachen.de/groups/visicut/wiki/fc916/Developing.html into here

# Necessary software
Debian/Ubuntu: sudo apt-get install netbeans ant 

**TODO** somewhere it says that netbeans must not be newer than version XY - still correct?

# Initial setup
* Create account at github
* Fork the VisiCut repository - you now have your own VisiCut repository where you commit your changes. As soon as you have finished something, send a _pull request_ to t-oster/visicut (the main VisiCut repository).
VisiCut github fork:
... TODO normal github fork

	cd $your_repository
	git submodule init

** TODO ** explain flow: upstream -> local -> github/you -> pull-request (probably needs a chart)

# update
	git submodule update
	git fetch origin
	git fetch upstream
	git merge upstream/develop # import changes from main VisiCut repository into your local one

# create a new branch for your changes
Use a separate branch for every topic (bug report, feature) you work on.
	git branch advanced-mappings
	git checkout advanced-mappings

# Open
switch to the branch you want to edit
	git checkout advanced-mappings
Start netbeans
	netbeans .
* Project -> Run
* close it again


* then start changing everything for this specific item
* commit whenever it useful, but only if it compiles and runs
*when it's done: commit to your repo, send pull-request
* don't mix up different changes - everytime you commit to this branch, the pull-request will change!
* create a new branch for every topic you work on