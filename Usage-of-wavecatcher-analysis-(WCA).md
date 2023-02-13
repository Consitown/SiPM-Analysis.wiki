# Usage of the WCA

## Installing the WCA

See also the README in the [original repository](https://github.com/cscharf-hub/wavecatcher-analysis).

First, download my repository (SiPM-analysis), unzip it, delete the leftover .zip-file (you won't need it) and delete the "images_wiki" and "RootReader" folders.\
The "images_wiki" folder is obviously only needed for the images in this wiki, the "RootReader" is not needed for the WCA and it is only in the repository for pure documentary reasons. You may also want to delete the "WC-setup" folder. It only contains some .bat-files that are needed for the data taking, but should also be saved on the computer, which takes the measurements and the server on which the measurements are saved. I have this in my repository as a backup.

Now move the "analysis_programm" folder somewhere reasonable. In my case, I moved it to ```D:\Work_SHK_Bachelor\``` which looks like this (don't mind all the additional folders/files, I will explain the purpose of everything): 

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/analysis_program_explorer.png" width="700">

So now, all the important folders/files are located in ```your_directory\analysis_programm``` (I will call this ```path``` from now on).

Now, open an Ubuntu Terminal (WSL-terminal) and type ```cd /mnt/path```. Should look like this:

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/terminal_cd_direc.png" width="700">

Now type ```make -f makefile```. In case the terminal gives back a 'command not found' error, do ```sudo apt install make``` and after successful installation,\
try ```make -f makefile``` again. Your C++ compiler should start compiling the ReadRun-script and building the libraries. 5 additional files should appear after this:

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/ReadRun_libs.png" width="700">

Congrats, you have now installed the WCA. Wasn't so hard now, was it?\
NB: If you change smth in the ReadRun.cc and/or ReadRun.h , you need to compile the code again. I recommend deleting the 5 files before that because it happend to me a few times that those were not updated.

## Using the macros

Having the WCA installed, you can now use it to analyse .bin-files.

Open an Ubuntu Terminal (WSL-terminal) and type ```cd /mnt/path```. Type ```root```. Type something like this:

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/terminal_macro.png" width="700">

the ```.x``` tells ROOT that it shall compile and execute that file ```macros/read_everyother_group.cc``` is the path to the file and ```(4)``` is a paramater of the macro which in this case chooses the .bin-files which are about to be analysed. More on that can be found [here](https://github.com/Consitown/SiPM-Analysis/wiki/Struture-of-macros) 