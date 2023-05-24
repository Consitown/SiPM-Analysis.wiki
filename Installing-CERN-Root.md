# Guide to install Root on Win11

Installing Root can be a headache sometimes. Contact your local software expert if you encounter any problems (although this guide should be pretty reliable).

This "Install WSL" part of this documentation was originally created and tested (Jan 2023) by another student. I was permitted to use it as I see fit.\
If you are using Ubuntu from the getgo, you can skip the "Install WSL" part.

## Install WSL (Windows Subsystem for Linux)
Follow all the 6 steps in this [guide](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-11-with-gui-support#1-overview). See the comments below before you start though.

I recommend installing the same Ubuntu version as me (so 20.04). If this version is very old by the time you read this, then of course use a newer version. Just be aware that I have not tested other version at the time writing this (Jan 2023).

I did not follow the optional step in step 4. In step 5, you do not need to install octave.

Note that Windows will automatically install WSL 2, if you did not have WSL 1 installed prior.

In theory, you could also install other Debian or Linux distribution, but I recommend Ubuntu. All steps further down the line assume that you installed Ubuntu.

When you start your WSL, it should open a terminal whichs looks like this:

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/Ubuntu_terminal.png" width="800">

## Install Root



How to avoid  this on WSL:
+ Open a Ubuntu Terminal
+ type `sudo nano .bashrc` (the terminal will ask for a pw which you should have already chosen when installing the WSL)
+ navigate to the bottom using your arrow keys
+ paste the line given in the guide (with the correct version number)
+ `Control+O` and `Enter` to save and then `Control+X` to exit

Now your Root is ready to be used. Just enter `root` and it will start. This is how it looks:

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/Root_terminal.png" width="800">

Try `.demo` for example.

See also: [original WCA guide](https://cscharf-hub.github.io/wavecatcher-analysis/#fn:2)