# List of Ntuples

Please sign up in the table:

https://docs.google.com/spreadsheets/d/1f_3-lPmxO6T-fu0MZr-CoiWz5YwsAsU1UGCVeNs7gaI/edit#gid=2063034921

The list is color coded (red, yellow, green, teal) from "very urgent" (red) to "needed at some point" (teal). Please sign up for samples in the red/yellow category first. The samples that are not colored are currently not requested but may be useful at some point.
 
If you are processing a sample.
ntuplewriter.py settings: 
Default at the moment: data = true !!!
reHLT is not found correctly by crab. If using crab check sample and set it to true.



# Installation

Installing requires two steps: Installing SFrame and installing UHH2. It is assumed that a CMS environment is available on the machine.

## 1. Install and Compile SFrame

As first step, install SFrame. To start with a clean setup, it is recommended to install a new version of SFrame via

```
git clone https://github.com/UHH2/SFrame.git
```

Before compiling SFrame, remember to setup CMSSW first (to build SFrame against the right root version) and source `setup.sh` in the SFrame directory (see below).


## 2. Install `UHH2`

To install `UHH2`, download the installation script from github and execute it:

```
wget https://raw.githubusercontent.com/UHH2/UHH2/RunII_80X_v5/scripts/install.sh
source install.sh
```

If this exceeds your quota, do 
```
export CMSSW_GIT_REFERENCE=<DIRECTORYWITHENOUGHSPACE>/cmssw.git
```
and try again. 

Alternativally, execute all the steps given in the `install.sh` script one after the other. Sometimes, the compilation with `cmsRun` fails. In this case, start a new installation in a clean shell.


## 3. Compiling

Before compiling, make sure to set up CMSSW (via `cmsenv`) and SFrame (via `source setup.sh`), if not already done before. Now you can compile the core SFrame package (with the same ROOT version as used in CMSSW). Go to the SFrame installation directory and type `make`.

Before goind on, it is important to realize that the UHH2 code has -- in general -- to be compiled twice: once for CMSSW and once for SFrame execution. This is because both packages have different dependencies and naming conventions; for example, the SFrame binaries will be placed in `$SFRAME_LIB_DIR`, while the CMSSW binaries are in `$CMSSW_BASE/lib/$SCRAM_ARCH`.

Usually, all you need to do is go to the `UHH2` directory and type `make`. This will build both the code for SFrame and for CMSSW. To only build the code for SFrame use, execute
```
make sframe
```
and to only build code for CMSSW, execute
```
make scram
```
This will actually run `scram b` in the whole CMSSW installation and thus also compile other CMSSW packages (if this is not what you want only run `make sframe` and run `scram b` manually).

### 3.a. Notes on SFrame compilation

For the SFrame compilation, as default, only the directories from the `UHH2/UHH2` repository are compiled (see `UHH2/Makefile` for details). To enable compilation of _additional_ analysis directories, create `UHH2/Makefile.local` with the contents such as
```
dirs += MyAnalysis1 MyAnalysis2
```

This will trigger the build also in the directories named `MyAnalysis1` and `MyAnalysis2`. (The reason for using `Makefile.local` is to avoid getting in each other's way: everyone can have their own `Makefile.local`, which is ignored by git).

For cleaning up, use `make clean`. Cleaning up manually can be done by removing all files in the `obj` subdirectory (which is the location used by all auto-generated files) and the SFrame libraries, i.e. `$SFRAME_DIR/lib/libSUHH2*`.

### 3.b. Notes on CMSSW compilation

You can also compile the CMSSW part by executing
```
scram b
```
in the CMSSW directory yourself instead of using `make scram` (the main purpose of the latter command is to prevent accidentally forgetting to build the CMSSW part by making the `scram` the default).

For cleaning u the CMSSW build, run
```
scram b clean
```
(as is usual for CMSSW); note that `make clean` only cleans up the SFrame compilation, not the CMSSW one.


## Transition Notes

In general, try to do all of the above in a clean environment, i.e. without other things installed that might interfere with compiling or executing UHH2.

In particular, you might have your own installation of fastjet from a previous installation of UHHAnalysis. This can be a problem when trying to run CMSSW, as CMSSW also depends on fastjet, but has some specific fastjet plugins your installation does not provide (in this case, starting CMSSW via `cmsRun` will fail with a symbol error mentioning fastjet). Therefore, it's best to not install fastjet or setup your environment such that the fastjet library of CMSSW is used when running `cmsRun`.