# Usage of the WCA

## Installing the WCA (old, Improvement will come)

See also the README in the [original repository](https://github.com/cscharf-hub/wavecatcher-analysis).

First, download my repository (SiPM-analysis), unzip it, delete the leftover .zip-file (you won't need it) and delete the "RootReader" folder.\
The "RootReader" is not needed for the WCA and it is only in the repository for pure documentary reasons. You may also want to delete the "WC-configs" folder. It only contains some .bat-files that are needed for the data taking, but should also be saved on the computer which takes the measurements and the server on which the measurements are saved. I have this in my repository as a backup.

Now move the "analysis_programm" folder somewhere reasonable. In my case, I moved it to `D:\Work_SHK_Bachelor\` which looks like this (don't mind all the additional folders/files, I will explain the purpose of everything further down on this page): 

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/analysis_program_explorer.png" width="700">

So now, all the important folders/files are located in `your_directory\analysis_programm` (I will call this `path` from now on).

Now, open an Ubuntu Terminal (WSL-terminal) and type `cd /mnt/path`. Should look like this:

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/terminal_cd_direc.png" width="700">

Now type `make`. In case the terminal gives back a 'command not found' error, do `sudo apt install make` and after successful installation,
try `make` again. Your C++ compiler should start compiling the ReadRun-script and building the libraries. 5 additional files should appear after this:

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/ReadRun_libs.png" width="700">

Congrats, you have now installed the WCA. Wasn't so hard now, was it?\
NB: If you change smth in the ReadRun.cc and/or ReadRun.h , you need to compile the code again. In case the changes apperently did not change anything in your output of your analysis, try deleting the 5 files before recompiling, because it happend to me a few times that those were not updated.\
To test whether the installation of the WCA was successful, try to execute `read_exampledata.cc`. Do it like this:
1. Open `read_exampledata.cc` (it is in the `path/macros/` directory).
2. Replace the string in line 20 (it should be `"/mnt/d/Work_SHK_Bachelor/analysis-program/measurements/"` when you first open the macro) with `"/path/measurements/"`. Otherwise, ROOT won't be able to find the right `.bin`-file.
3. Open a WSL-terminal, navigate to `path` (`cd /mnt/path/`) and open ROOT.
4. Execute the macro with `.x macros/read_exampledata.cc`
5. If it works, some windows with histograms should pop up.

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/example_execute.png" width="700">

## Using the macros

Having the WCA installed, you can now use it to analyse .bin-files.

Open an Ubuntu Terminal (WSL-terminal) and type `cd /mnt/path`. Type `root`. Type something like this:

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/terminal_macro.png" width="700">

the `.x` tells ROOT that it shall compile and execute that file `macros/read_everyother_group.cc` is the path to the file and `(4)` is a paramater of the macro which in this case chooses the .bin-files which are about to be analysed. More on that can be found [here](https://github.com/Consitown/SiPM-Analysis/wiki/Struture-of-macros).

## My file setup

I shall now present what the purpose of each directory/file in the picture from above (and below, so you don't have to scroll) is.

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/analysis_program_explorer.png" width="700">

- backupstuff: directory where I stored some versions of the ReadRun.cc and some other random stuff, that I might need again in the future.
- examples: some example macros + example data (from the [original repository](https://github.com/cscharf-hub/wavecatcher-analysis)).
- macros: directory where I store all my macros.
- mathematica: directory where I store 2 mathematica notebooks to compute my final results and get some additional analysis.
- misc: directory where the fit functions for the ReadRun are stored in a header file.
- results: directory where I store the results coming from the execution of the macros.
- server_version: my setup to get the WCA/ROOT running on the institute server
- files :
   - c++_version.cc : for checking my own installed c++ version (see [this](https://stackoverflow.com/questions/2324658/how-to-determine-the-version-of-the-c-standard-used-by-the-compiler))
   - clipboard.txt : text file to store some code or other things.
   - interpolation.png : sketch of how the linear interpolation works (used in ReadRun::GetTimingCFD()).
   - LinkDef.h : header to link all the necessary classes from the WCA with ROOT.
   - makefile : needed to compile the ReadRun.cc script + header files
   - positioncuts.png : sketch that shows the approximate positions (C0,C1,L2,R1,...) of incidence for cosmics through our detector. For orientation.
   - ReadRun.cc : the srcipt of the WCA - all functions are provided here.
   - ReadRun.h : header for ReadRun.cc - defines public and private C++ objects. You can see all global variables of the WCA here (e.g. `timing_results`)
   - ReadRun.o : compiled ReadRun.cc .
   - ReadRunDictUX.cc - ReadRunDictUX_rdict.pcm : I have no idea what these do. But these are necessary I guess.
   - ReadRunLib.sl : C++ library with all the functions defined in ReadRun.cc in it.
   - rootlogon.C : tells your ROOT to load ReadRunLib.sl .