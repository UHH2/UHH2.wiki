The information here is taken from this TWiki: https://twiki.cern.ch/twiki/bin/viewauth/CMS/HowToGenXSecAnalyzer

# Installation

Only tested on lxplus since some commands stated in the instructions of the above TWiki are available only on lxplus.

Login to lxplus:

```
ssh cern-username@lxplus7.cern.ch
```

⚠️ You need to make sure to have your `.pem` files for the grid proxy setup in your `.globus` directory here on lxplus as well!

Create a new empty directory, e.g. `genprod`:

```
cd ~
mkdir genprod
cd genprod
```

⚠️ Make sure that you are in a clean shell! I.e. no previous CMSSW environment is active.

Now install everything:

```
# activate McM tokens, must be done before setting cmsenv
cern-get-sso-cookie -u https://cms-pdmv-dev.cern.ch/mcm/ -o ~/private/dev-cookie.txt --krb --reprocess
cern-get-sso-cookie -u https://cms-pdmv.cern.ch/mcm/ -o ~/private/prod-cookie.txt --krb --reprocess
source /afs/cern.ch/cms/PPD/PdmV/tools/McM/getCookie.sh

# setup the grid certificate (you need to have your .pem files in your ~/.globus directory also here on lxplus!)
# grid-proxy-init -debug -verify
voms-proxy-init -voms cms

# setup cmssw release (choose the CMSSW version according to datasets)
cmsrel CMSSW_10_6_28
cd CMSSW_10_6_28/src
cmsenv

# add some modifications to display fraction of negative weights and equivalent luminosity for 1M events
git cms-addpkg GeneratorInterface/Core
scram b -j8
cd ../../

# download the genproduction repository
git clone https://github.com/cms-sw/genproductions.git
cd genproductions/Utilities/calculateXSectionAndFilterEfficiency
```

# When you log in again

(Skip this if you are still in the shell right after the installation.)

```
voms-proxy-init -voms cms
cd ~/genprod/CMSSW_10_6_28/src
cmsenv
cd ../../genproductions/Utilities/calculateXSectionAndFilterEfficiency
```

# How to use

Assuming you are now in `.../genproductions/Utilities/calculateXSectionAndFilterEfficiency`, you need to create a new textfile with one DAS dataset name string per line. E.g. create a new textfile named `ul17_QCD_EMEnriched.txt` and put these lines in it:

```
/QCD_Pt-30to50_EMEnriched_TuneCP5_13TeV-pythia8/RunIISummer20UL17MiniAODv2-106X_mc2017_realistic_v9-v2/MINIAODSIM
/QCD_Pt-50to80_EMEnriched_TuneCP5_13TeV-pythia8/RunIISummer20UL17MiniAODv2-106X_mc2017_realistic_v9-v2/MINIAODSIM
/QCD_Pt-80to120_EMEnriched_TuneCP5_13TeV-pythia8/RunIISummer20UL17MiniAODv2-106X_mc2017_realistic_v9-v2/MINIAODSIM
/QCD_Pt-120to170_EMEnriched_TuneCP5_13TeV-pythia8/RunIISummer20UL17MiniAODv2-106X_mc2017_realistic_v9-v2/MINIAODSIM
/QCD_Pt-170to300_EMEnriched_TuneCP5_13TeV-pythia8/RunIISummer20UL17MiniAODv2-106X_mc2017_realistic_v9-v2/MINIAODSIM
/QCD_Pt-300toInf_EMEnriched_TuneCP5_13TeV-pythia8/RunIISummer20UL17MiniAODv2-106X_mc2017_realistic_v9-v2/MINIAODSIM
```

Then run the GenXSecAnalyzer tool:

```
./calculateXSectionAndFilterEfficiency.sh -f ul17_QCD_EMEnriched.txt -c Summer20UL17MiniAODv2 -d MINIAODSIM -n 1000000
```

ℹ️ Command line options:

```
# input parameters:
# -f wants the input file containing the list of dataset names (default) or McM prepID (requires -m)
# -c specifies the campaign, i.e. the string to be used to search for the secondary dataset name /.../*Summer20UL17MiniAODv2*/*
# -d specifies the datatier to be used, i.e.  /.../*/MINIAODSIM
# -n number of events to be used for each dataset to compute the cross section
# -m use the McM prepID instead of the dataset names
```

The script will take some minutes per dataset. It tries to access the dataset's files on multiple sites. Please ignore messages that some files could not be opened; the script will automatically fallback to other sites. At the end, you will have a print-out with the values you are interested in. The final cross section is the one `After filter`!