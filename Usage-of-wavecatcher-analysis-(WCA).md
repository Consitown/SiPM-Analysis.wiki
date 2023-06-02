# Usage of the WCA

In general, the WCA (or rather the file ReadRun.cc) contains functions that will make it much easier and comfortable to read in .bin-files and analyze their content. Let's see how it works on an example compilation.

## Example compilation

Open an Ubuntu Terminal (WSL-terminal) if you don't already have one opened and navigate to where you downloaded the repository, e.g. `cd /mnt/c/Users/<your User name>/SiPM-Analyis/analysis_programm`. I will call this address `path` from now on. Should look like this:

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/terminal_cd_direc.png" width="700">

To test whether the installation of the WCA was successful, try to execute `read_exampledata.cc`. Do it like this:
1. Open `read_exampledata.cc` (it is in the `path/macros/` directory) with your favourite coding editor (I recommend VS code).
1.5. You may also explore the code a bit. It will be explained later (see the navigation on the right of the wiki).
2. Replace the string in line 20 (it should be `"/mnt/d/Work_SHK_Bachelor/analysis-program/measurements/"` when you first open the macro) with `"/path/measurements/"`. Otherwise, ROOT won't be able to find the right `.bin`-file.
3. Open a WSL-terminal (if you don't already have one opened), navigate to `path` (`cd /path/`) and open ROOT.
4. Execute the macro with `.x macros/read_exampledata.cc`
5. If it works, some windows with histograms should pop up.

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/example_execute.png" width="700">

## Using the macros

Having the WCA installed, you can now use it to analyse .bin-files.

Open an Ubuntu Terminal (WSL-terminal) and type `cd /mnt/path`. Type `root`. Type something like this:

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/terminal_macro.png" width="700">

the `.x` tells ROOT that it shall compile and execute that file `macros/read_everyother_group.cc` is the path to the file and `(4)` is a paramater of the macro which in this case chooses the .bin-files which are about to be analysed. More on that can be found [here](https://github.com/Consitown/SiPM-Analysis/wiki/Struture-of-macros).

## My file setup (outdated, will update soon)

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