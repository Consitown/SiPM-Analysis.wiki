In this page, I will guide you through the structure of the macros I was using. We start at the top.

# The Start: Initializing + file read in

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/macros_top_inlcude.png" width="400">

First, I inlcude some useful libraries. The exact libraries are subject to change.

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/macros_top_path.png" width="400">

Personally, I use `namespace std`. I know that more professional programers don't like this, but I'm a physicist, deal with it. I begin the macro with `void`. This enables calling the macro with an argument directly (like `.x macros/read_cfd_PS.cc(2)`).

Next is the storing of the string of the directory where you saved the measurements you want to analyse. I also initialize the `run` variable. It helped me various times to automatically name .pdf-files produced by a macro.

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/macros_top_selection.png" width="400">

Next is the selection of the specific measurement you want to analyse. You have to change the strings that get added to the `path`-variable to match your directories in which you have the .bin-files produced by the WC.

The `case()` function here uses the integer you gave the macro when calling it. This is how you select the specific dataset to analyse.

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/macros_top_initialize%2Bread.png" width="400">

Next is initializing the functions and stuff defined in the ReadRun.cc and ReadRun.h as a class I called `mymeas`. If you want to use **anything** from the ReadRun, you will have to write `mymeas.` in front of it. E.g. the function `ReadRun::ReadFile()` is defined in ReadRun.cc; if you want to use it in the macro, you have to write `mymeas.ReadFile()`, like it is done in the picture. The arguments of `ReadFile` here go as follows: ROOT will read in all .bin-files that are stored in the directory `path`; `true` will invert (*(-1)) all waveforms starting from channel `0`; the results (like histograms) will be stored in `path + "/cfd_results.root"`.