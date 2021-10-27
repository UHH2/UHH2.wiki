For analyses with the UHH2 framework, one needs ntuples in UHH2 format. Such samples can be produced following the steps described below. The instructions are written for the UHH2:RunII_106X_v2 branch, but the workflow is generally the same for older/later branches.

If there are any errors or unclear parts in these instructions, please contact Andrea or Christopher (or edit it yourself).

# 1. Install CMSSW + UHH2 + SFrame

# 2. Run local check

After successful compilation, make sure everything is working as expected with the following command:
```
cd UHH2/core/python/
cmsRun ntuplewriter_mc_UL18.py
```
Inspect the output Ntuple.root file with a `TBrowser` in ROOT. Does it contain any events? Are branches filled? (Caveat: Some of the input samples given in the `ntuplewriter_*.py` script won't be found if you do not activate your voms-proxy; see section 5 below for more details on how to activate it.)

# 3. Select a sample to produce

Commonly used samples, which we want to produce, are listed in [this Google Spreadsheet](https://docs.google.com/spreadsheets/d/1DkIeeY35Q8RjzKNu3l-V9LHBrzx795Z_T0cJbliDxBM/edit#gid=1768447514) (see "Data" and "SM MC" pages). Please enter your name in the "Responsible person" column, but do this before submitting any jobs to prevent multiple people producing the same sample.

All samples available to us for production can be found on [DAS](https://cmsweb.cern.ch/das/). Before submitting jobs, double-check if the dataset name given in the spreadsheet is indeed correct. See the [DAS FAQ](https://cmsweb.cern.ch/das/faq) to learn about query options.

For Run II Ultra Legacy, there is [this PdmV overview page](https://twiki.cern.ch/twiki/bin/view/CMS/PdmVRun2LegacyAnalysis) that also includes information about the dataset naming scheme. We want to produce :warning: **MiniAODv2** samples. Since the naming scheme might be confusing, especially in case of MC datasets, here an overview how to read MC dataset names:

![MC_DAS_sample_name_example](https://raw.githubusercontent.com/MatthiesC/images/main/MC_DAS_sample_name_example.png)

# 3. Running jobs with CRAB

We produce our ntuples using the [CRAB3](https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideCrab) software (**C**MS **R**emote **A**nalysis **B**uilder). It takes the datasets chosen in the previous step, runs the UHH2 ntuple generator on them, using nodes of the [Worldwide LHC Computing Grid](https://twiki.cern.ch/twiki/bin/view/LCG/WebHome), and transfers the output to the Tier-2 storage at DESY ("dCache", mounted at `/pnfs/desy.de/cms/`).

Make sure you can use CRAB commands and you have a valid grid proxy:
```
source /cvmfs/cms.cern.ch/crab3/crab.sh
voms-proxy-init -voms cms --valid 79:00
```

Check you can write to the shared UHH2 group area: [Tier-2 UHH2 group space](https://github.com/UHH2/UHH2/wiki/Tier2-UHH2-group-space)

## 3a. Job configuration

A template for CRAB job configuration is stored in `UHH2/scripts/crab/crab_template.py`. Copy the template and adjust it. You **must** change / check the following:

- the DAS name of the sample(s) specified by the `inputDatasets` variable

- the ntuplewriter config file used, specified by `config.JobType.psetName`. There should already exist specific configs for processing 16/17/18 for data/MC in the `UHH2/core/python` directory. There are also configs for running with jet constituents stored

- the events per job, specified by `config.Data.unitsPerJob`. In general it isn't recommended to process too many events in one job. We recommend about 24000 events, although for very large samples you may want to increase this to avoid having too many jobs overall (it is more efficient to have fewer longer running jobs rather than many very short jobs, the latter tends to put you further down in the queue). As a rule of thumb, it processes ~ 4000 events/hour, plus extra time for other CRAB things. Note that CRAB has a maximum of 10K jobs per dataset

**NB:** You do not have to modify the other parameters, they should all work fine. In particular, the `maxMemoryMB` is set larger than default on purpose, since our jobs are somewhat RAM-hungry. Nevertheless, you can find documentation on all the CRAB config parameters here: [CRAB configuration file](https://twiki.cern.ch/twiki/bin/view/CMSPublic/CRAB3ConfigurationFile).

## 3b. Job submission

The default `crab` command allows only one dataset per configuration file. Since this is inefficient, we use a wrapper: `UHH2/scripts/crab/multicrab.py`. Instead of `crab <command> --<option1> --<option2> ...`, you have to write `./multicrab.py -c <command> -o <option1> -o <option2> ...`

You could submit the jobs directly, but you should always do a dryrun beforehand:
```
./multicrab.py -c submit -o dryrun -o skip-estimates crab_template.py
```
This will usually take some minutes. After finishing, it will show you some information about how the jobs are split etc. Make sure that everything makes sense. (Using the `skip-estimates` option skips estimates of runtime and memory consumption; the CRAB client will also not run a local test job, so splitting results will be shown faster.)



Look at the print-out you get on the terminal. Does 

You can then check their status either via `crab status -d crab_Test/xxx`, `./multicrab.py --status xxx`, or the Dashboard webpage (see link in `crab status -d xxx`).

**DATA**: try to ensure **all** jobs are completed - data is sacred!

**MC**: 1 or 2 failed jobs (<1%) are acceptable 


