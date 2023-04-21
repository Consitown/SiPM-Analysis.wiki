In this page, I will guide you through the structure of the macros I was using, using `read_everyother_group.cc` as an example. I start at the top.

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

Next is initializing the functions and stuff defined in the ReadRun.cc and ReadRun.h as a class I called `mymeas`. If you want to use **anything** from the ReadRun, you will have to write `mymeas.` in front of it. E.g. the function `ReadRun::ReadFile()` is defined in ReadRun.cc; if you want to use it in the macro, you have to write `mymeas.ReadFile()`, like it is done in the picture. The arguments of `ReadFile` here go as follows: ROOT will read in all .bin-files that are stored in the directory `path`; `true` will invert (multiplication with (-1)) all waveforms starting from channel `0`; the results (like histograms) will be stored in `path + "/cfd_results.root"`.

# Preparation for plotting

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/plot_active_channels.png" width="400">

You can also configure some variables in the `mymeas` class, like the vector `plot_active_channels`. All variables that can be configured like this are declared in `ReadRun.h` (look around line 251).\
With `plot_active_channels` you can decide which channels are allowed to be considered when executing most plotting-functions of the script.

<img src="https://github.com/Consitown/Lab_protocols-images/blob/main/images_wiki/smooth%2Bbaseline.png" width="400">

Next is one of the essentials of my analysis: the baseline correction (why it is necessary will be explained when I talk about integration windows (if I remember)). Well, the first function in this image is `SmoothAll()`, which I used rarely to smooth all waveforms prior to the analysis (get rid of some noise at the cost of precision on the rest of the waveform).\
The first baseline correction here uses the mean value of the bins in the waveforms between 0 ns and 50 ns as a baseline.\
The second baseline correction uses a minimum root mean square method to determine the baseline (Idk too what it really does).\
The third baseline correction I used for my final analysis (not included in this macro) is `CorrectBaselineMin()`. This takes an interval of the waveform (given as arguments of the function), computes the mean of the bins in a smaller interval (given as an argument) and then searches for the minimal mean of this smaller interval in the bigger interval. This minimal mean is then used as the baseline. This takes a bit of time, but is better than just `CorrectBaseline()`.