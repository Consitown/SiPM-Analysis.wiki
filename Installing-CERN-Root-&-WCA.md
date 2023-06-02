# Guide to install Root on Win11 + WCA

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

## Install Root + wavecatcher-analysis (WCA)

### Requirements
CERN ROOT Release 6.24/02 or later recommended (you will automatically install a appropiate version)\
Needs `make` for compilation, if not already installed, install with e.g. `sudo apt install make`

### Creating the local/costum setup
Before you do anything, use `cd` to navigate to a sensible directory. DO NOT BE MESSY! You will regret it.\
On WSL I recommend navigating to a Windows directory **like** this (you may choose whatever path suits your fancy): 

`cd /mnt/c/Users/<your_user_name>/`

To get started, download my repository:

`git clone --depth 1 -b main https://github.com/Consitown/SiPM-Analysis`

Inside are 3 folders: `analysis_programm` contains the WCA + my own stuff. The other 2 folders are for documentation only (but don't use much space).\
Navigate to the WCA:

`cd ./SiPM-Analysis/analysis_programm`

Check if you have conda and ROOT installed:

`conda --version && root --version`

If you don’t, please first install conda:

`bash etc/scripts/install_miniconda.sh`

and close and restart the shell once the installation has finished. Now you should see a base in front of your username in the shell. This is the default conda environment. You can create dedicated environments for the ROOT installation(s) if you like. ROOT can be installed with

`bash etc/scripts/install_root.sh`

This will likely take a few minutes, so please be patient.\
Now you should have all the requirements and can compile the analysis library:

`make`

Now your the WCA and Root are ready to be used. Just enter `root` and it will start. This is how it looks (minus the base that you should see in front of your username):

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/Root_terminal.png" width="800">

Try `.demo` for example.

See also: [original WCA guide](https://cscharf-hub.github.io/wavecatcher-analysis/)\
I took the bulk of the guide from there with permission of the author C. Scharf. Additionally, you can find how to use the WCA on the HU EE computing infrastructure there.

The documentation of all functions and variables can be found here\
https://wavecatcher-analysis.web.cern.ch/ \
https://wavecatcher-analysis.web.cern.ch/classReadRun.html

The documentation of ROOT can be found here:\
https://root.cern/doc/master/

### Additional remarks (worth a read)

You should close root with `.q` and restart it if you want to re-run a macro.

If you start root from a different directory you might need to add

`gSystem->Load("ReadRunLib.sl");`

to your macros or to rootlogon.C (the rootlogon.C needs to be in the directory from where you start CERN ROOT).

Note that you can add `-b` for batch mode or `-q` to quit root after running your macro.

The results of the analysis are stored in `.root` files. In order to see the content of the `.root` files you need to start a TBrowser. You can do so by starting ROOT with `root` and then typing `new TBrowser`. You can, of course, also double click on the file if you have root installed locally. If you don’t like the browser-based TBrowser you can use the old-school TBrowser by calling `root --web=off`.

To save typing, you can create an alias with `sudo nano ~/.bash_aliases` and add the line `alias root='root --web=off'`. For WSL you could also add a Windows browser `alias root='root --web="/mnt/c/Program\ Files\ \(x86\)/.../your-browser.exe"'`.

To update the repository to the latest version, navigate into the folder of the repository and type `git pull` and then compile it again with `make`. Please note that this does not apply if there are changes in your local repository.

The analysis can be easily used with Jupyter Notebook (see examples). It can be installed e. g. with `pip install notebook` and open with `jupyter notebook`.