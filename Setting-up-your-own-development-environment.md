# Setting up NetBeans

First of all we need to set up Netbeans.

Vist the Netbeans download section: [http://netbeans.org/downloads/index.html](http://netbeans.org/downloads/index.html) .

This should look like this:

[screenshot: NetBeans download section]

Now you can choose your language and your operation system. Download the Java SE.

Open Netbeans after installing it.You can just close the welcome page in the top left corner.\

[screenshot: NetBeans application]

Open the team menu in at the top, then the git menu and click on clone.. .

Now this window pops up:

[screenshot: NetBeans clone window]

Now you need to enter the repository URL. Just delete everything which is already in the textfield and type 

in: git://github.com/t-oster/VisiCut.git and click on the next button.

In the next screen there should be two check boxes remove the check mark from the one which says master and 

set a check mark at box which says develop.(we don't want to download an old and outdated Visicut build) 

Now click on the next button. 

On the next screen we don't need to change anything. So just click on the finish button.

At this point we have Visicut but we can't work with it because it needs LibLasercut.

To get this we need to open the terminal.

First type in `cd NetBeansProjects/VisiCut`

The output line should say this `fm@chambers:~/NetBeansProjects/VisiCut`

Then type in `git submodule init`

The terminal should answer 
`Submodule 'lib/LibLaserCut' (git://github.com/t-oster/LibLaserCut.git) registered for path 'lib/LibLaserCut'`










# Cloning the VisiCut repository
