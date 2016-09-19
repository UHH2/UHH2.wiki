# List of Ntuples

Please sign up in the table:

https://docs.google.com/spreadsheets/d/1U1wALjqXxqZJSw-muj_zvvZSaZ2_B3CMmIID6IT1iD4/edit#gid=0

if you are processing a Run II sample. Enter the full sample name from DAS into the field "Sample name". If you have processed a sample, you should upload an =xml= file to =UHH2/common/datasets/RunII_80X_v1= with a list of files belonging to this dataset. Please choose a meaningful name for the =xml= file and enter it in the table ("Short name"). Cross sections for most of these processes can be found in [[https://twiki.cern.ch/twiki/bin/viewauth/CMS/SummaryTable1G25ns][SM]] and [[https://twiki.cern.ch/twiki/bin/viewauth/CMS/B2GMonteCarlo][B2G Signal]].

**** For MC the nickname has to to start with "MC_" otherwise the ntuplewriter thinks its data and no GenParticles are stored 


# Installation

Installing requires two steps: Installing SFrame and installing UHH2. It is assumed that a CMS environment is available on the machine.

## 1. Install and Compile SFrame

As first step, install SFrame. To start with a clean setup, it is recommended to install a new version of SFrame via

```
svn co https://svn.code.sf.net/p/sframe/code/SFrame/tags/SFrame-04-00-01/ SFrame
```

Before compiling SFrame, remember to setup CMSSW first (to build SFrame against the right root version) and source `setup.sh` in the SFrame directory (see below).


## 2. Install `UHH2`

To install `UHH2`, clone it with git into an existing CMSSW installation, e.g.:

```

export SCRAM_ARCH=slc6_amd64_gcc530
cmsrel CMSSW_8_0_20
cd CMSSW_8_0_20/src
cmsenv
git cms-init
git cms-merge-topic gkasieczka:test-httv2-8014
git cms-merge-topic ikrav:egm_id_80X-v1
scram b -j 10
git clone -b RunII_80X_v2 https://github.com/UHH2/UHH2.git
```

If this exceeds your quota, do 
```
export CMSSW_GIT_REFERENCE=<DIRECTORYWITHENOUGHSPACE>/cmssw.git
```
and try again. Please also have a look at the recommendations of the egamma POG: https://twiki.cern.ch/twiki/bin/view/CMS/CutBasedElectronIdentificationRun2.

If you want to use Puppi please look at https://twiki.cern.ch/twiki/bin/viewauth/CMS/PUPPI for the latest Puppi tune.

Note that it is important to do that within the `src` directory of a CMSSW installation; creating a symlink from `CMSSW/src` to `UHH2` is not enough.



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