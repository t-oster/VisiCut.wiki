This is a guide for people who want to start contributing to VisiCut as a developer.

**Work in progress, please continue this!** It should explain everything from zero until the final pull-request is merged into VisiCut.

**TODO** merge https://hci.rwth-aachen.de/visicut-hacking into here

# Necessary software
* Debian/Ubuntu: "sudo apt-get install netbeans" (and "sudo apt get-install ant" only for compiling from command line)
* Windows: Get NetBeans (Java SE) here: http://netbeans.org/downloads/

If you want to change the GUI, some parts are created with an old UI-Editor-Version of NetBeans, which means that you have to use NetBeans <= 7.0.1 (http://netbeans.org/downloads/7.0.1/index.html) to change those. However we are continuing to change those to newer Version, so first try to open it with a more recent version. If you just change code, which is no UI-Form, you do not need the old version.

# Initial setup
* Create account at github
* Fork the VisiCut repository - you now have your own VisiCut repository where you commit your changes. As soon as you have finished something, send a _pull request_ to t-oster/visicut (the main VisiCut repository).
VisiCut github fork:
... TODO normal github fork

	cd $your_repository
	git submodule init

* Add the upstream to your local setup (you just want to do this once):

  git remote add upstream https://github.com/t-oster/VisiCut.git 

  whenever you want to pull files from the upstream (from Thomas), do this:

  git pull upstream develop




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