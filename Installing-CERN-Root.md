# Guide to install Root on Win11

If you are not using Windows, installing Root should not be that hard. See this [page](https://root.cern/install/) (for Ubuntu go to the second section of this page). I recommend either downloading a pre-compiled distribution or using Conda.

This documentation was originally created and tested (Jan 2023) by another student. I was permitted to use it as I see fit.\
If you are using Ubuntu from the getgo, you can skip the "Install WSL" part.

## Install WSL (Windows Subsystem for Linux)
Follow all the 6 steps in this [guide](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-11-with-gui-support#1-overview). See the comments below before you start though.

I recommend installing the same Ubuntu version as me (so 20.04). If this version is very old by the time you read this, then of course use a newer version. Just be aware that I have not tested other version at the time writing this (Jan 2023).

I did not follow the optional step in step 4. In step 5, you do not need to install octave.

Note that Windows will automatically install WSL 2, if you did not have WSL 1 installed prior.

In theory, you could also install other Debian or Linux distribution, but I recommend Ubuntu. All steps further down the line assume that you installed Ubuntu.

When you start your WSL, it should open a terminal whichs looks like this:

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/Ubuntu_terminal.png" width="800">

## Install Root (old; do not use, I will update shortly)

Follow the first 8 steps in this [second guide](https://newini.wordpress.com/2017/08/08/install-root/). See the comments below before you start though.

For step 3: go to https://root.cern/install/all_releases/ and choose the latest release. Copy the download-link of the source distribution (just right-click on the source distribution file and choose the 'copy link' option; actual description might differ, since my Windows is in german) and use that link instead of the link given in the guide.

For step 3/4: make sure that the version number (6.22.02 in the guide) is in correspondece with the latest release you just looked for.

For step 4: Keep all the cmake configurations. Installing root in /opt/root/... is preferable.

For step 7: How to do this on WSL:
+ Open a Ubuntu Terminal
+ type ```sudo nano .bashrc``` (the terminal will ask for a pw which you should have already chosen when installing the WSL)
+ navigate to the bottom using your arrow keys
+ paste the line given in the guide (with the correct version number)
+ ```Control+O``` and ```Enter``` to save and then ```Control+X``` to exit

For step 5: If an error occurs during building, try doing the command again. This worked for the other student.

Now your Root is ready to be used. Just enter ```root``` and it will start. This is how it looks:

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/Root_terminal.png" width="800">

Try ```.demo``` 
for example.