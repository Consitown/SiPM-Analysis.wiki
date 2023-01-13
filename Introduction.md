# The Wavecatcher-Analysis

Read the whole README beforehand. I will use terminology here that I introduced in the README.

## General info

I renamed the wavecatcher-analysis (WCA) to analysis_programm, so everytime I write something about the wca, I am talking about the stuff inside analysis_programm.

The WCA needs CERN Root ver. 6.24/02 or higher compiled with c++17. If your ROOT has c++14 you need to change line 15 in analysis_programm/makefile --std=c++17 to --std=c++14.

A complete documentation of all the things the WCA has to offer can be found here:  
<https://wavecatcher-analysis.web.cern.ch/>  
<https://wavecatcher-analysis.web.cern.ch/classReadRun.html>

See also the README in [the original repository](https://github.com/cscharf-hub/wavecatcher-analysis).

The WCA uses a centralized script which will be compiled into a library. The functions in this library can then be used to analyze the .bin-files. That is the general idea of the software.

Note that I did/am doing this on Windows. If you are using Ubuntu, you can skip some parts (these are commented) and you will need to pay attention to some paths.

## About my system

I did/am doing the whole Analysis with the following Windows specifications:
```
Edition         Windows 11 Home (x64-based processor)
Version	        22H2
Installed on	‎12/‎3/‎2022
OS build	22621.963
Experience	Windows Feature Experience Pack 1000.22638.1000.0
```
My Root specifications:
```
ROOT Version: 6.26/06
Built for linuxx8664gcc on Jul 28 2022, 18:08:51
From tags/v6-26-06@v6-26-06
With c++ (Ubuntu 9.4.0-1ubuntu1~20.04.1) 9.4.0
Compiled with c++14
```
Although I have c++14 (I checked with [this](https://stackoverflow.com/questions/2324658/how-to-determine-the-version-of-the-c-standard-used-by-the-compiler)), I did not change the necessary line in the makefile. Still worked for me.

I used **WSL 2** (Windows Subsystem for Linux 2) with Ubuntu 20.04.5 installed, because Root on Windows is not optimised and I do not recommend it. Also, the WCA does not run on Windows (ok, maybe it does, but you would have to go some extra miles for that).

My processor is a AMD Ryzen 5 5500U with Radeon Graphics.