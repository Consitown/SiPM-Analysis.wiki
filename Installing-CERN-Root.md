# Guide to install Root on Win11

If you are not using Windows from the getgo, you can skip the "Install WSL" part.

Installing Root can be a headache sometimes. Contact your local software expert if you encounter any problems (although this guide should be pretty reliable).

This "Install WSL" part of this documentation was originally created and tested (Jan 2023) by another student. I was permitted to use it as I see fit.\

## Install WSL (Windows Subsystem for Linux)
Follow all the 6 steps in this [guide](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-11-with-gui-support#1-overview). See the comments below before you start though.

I recommend installing the same Ubuntu version as me (so 20.04). If this version is very old by the time you read this, then of course use a newer version. Just be aware that I have not tested other version at the time writing this (Jan 2023).

I did not follow the optional step in step 4. In step 5, you do not need to install octave.

Note that Windows will automatically install WSL 2, if you did not have WSL 1 installed prior.

In theory, you could also install other Debian or Linux distribution, but I recommend Ubuntu. All steps further down the line assume that you installed Ubuntu.

When you start your WSL, it should open a terminal whichs looks like this:

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/Ubuntu_terminal.png" width="800">

## Install Root + wavecatcher-analysis (WCA) (work in progress)

### Requirements
CERN ROOT Release 6.24/02 or later recommended (you will automatically install a appropiate version)\
Needs `make` for compilation, if not already installed, install with e.g. `sudo apt install make`\

### Creating the local/costum setup
Before you do anything, use `cd` to navigate to a sensible directory. DO NOT BE MESSY! You will regret it.\
On WSL I recommend navigating to a Windows directory like this: 

`cd /mnt/c/Users/<your_user_name>/`

To get started, download my repository:

`git clone --depth 1 -b main https://github.com/Consitown/SiPM-Analysis`

Copy the "analysis_programm" folder and move it one level up.

How to avoid sourcing root everytime on WSL:
+ Open a Ubuntu Terminal
+ type `sudo nano .bashrc` (the terminal will ask for a pw which you should have already chosen when installing the WSL)
+ navigate to the bottom using your arrow keys
+ paste the line given in the guide (with the correct version number)
+ `Control+O` and `Enter` to save and then `Control+X` to exit

Now your Root is ready to be used. Just enter `root` and it will start. This is how it looks:

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/Root_terminal.png" width="800">

Try `.demo` for example.

See also: [original WCA guide](https://cscharf-hub.github.io/wavecatcher-analysis/)\
I took the bulk of the guide from there with permission of the author C. Scharf. Additionally, you can find how to use the WCA on the HU EE computing infrastructure there.