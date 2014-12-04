# Installation

Installing requires two steps: Installing SFrame and installing UHH2. It is assumed that CMSSW is available on the machine.

## Install SFrame

As first step, install SFrame. To start with a clean setup, it is recommended to install a new version of SFrame via

```
svn co https://svn.code.sf.net/p/sframe/code/SFrame/tags/SFrame-04-00-01/ SFramePhys14
```

Before compiling SFrame, remember to setup CMSSW first and source `setup.sh` in the SFrame directory (see below).


## Install `UHH2`

To install `UHH2`, clone it with git into an existing CMSSW installation, e.g.:

```
cmsrel CMSSW_7_2_1_patch4
cd CMSSW_7_2_1_patch4/src
git clone https://github.com/UHH2/UHH2.git
```

Note that it is important to do that within the `src` directory of a CMSSW installation; creating a symlink from `CMSSW/src` to `UHH2` is not enough.

## Compiling

After the installation, compile the SFrame core by executing `make` in the directory you used to checkout SFrame into. This has only to be done once.

To compile `UHH2` code, change to the `UHH2` directory and execute `make`. If you also want to run the CMSSW part (i.e. `NtupleWriter` or execute `AnalysisModules` within CMSSW), you also have to run `scram b`.

Note that per default, only the directories from the `UHH2` repository are compiled (see `UHH2/Makefile` for details). To enable compilation of _additional_ analysis directories, create `UHH2/Makefile.local` with the contents such as
```
dirs += MyAnalysis1 MyAnalysis2
```

This will trigger the build also in the directories named `MyAnalysis1` and `MyAnalysis2`. (The reason for using `Makefile.local` is to avoid getting in each other's way: everyone can have their own `Makefile.local`, which is ignored by git).

For cleaning up, use `make clean` or `scram b clean` / `scram b distclean`. Cleaning up manually can be done by removing all files in the `obj` subdirectory (which is the location used by all auto-generated files) and the SFrame libraries, i.e. `$SFRAME_DIR/lib/libSUHH2*`.

# Environment

Concerning the environment, it is important to make sure you always use a consistent setup when compiling and running the code.
A good thing to do is to always first set up CMSSW, then set up sframe, i.e. execute an analogue of these commands for every new shell:

```
cd CMSSW_7_2_1_patch4
cmsenv
cd ~/SFramePhys14
source setup.sh
```

## Notes

In general, try to do all of the above in a clean environment, i.e. without other things installed that might interfere with compiling or executing UHH2.

In particular, you might have your own installation of fastjet from a previous installation of UHHAnalysis. This can be a problem when trying to run CMSSW, as CMSSW also depends on fastjet, but has some specific fastjet plugins your installation does not provide (in this case, starting CMSSW via `cmsRun` will fail with a symbol error mentioning fastjet). Therefore, it's best to not install fastjet or setup your environment such that the fastjet library of CMSSW is used when running `cmsRun`.
