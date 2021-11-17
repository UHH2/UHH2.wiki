For analyses with the UHH2 framework, one needs ntuples in UHH2 format. Such samples can be produced following the steps described below. The instructions are written for the `RunII_106X_v2` branch, but the workflow is generally the same for older/later branches.

**Please read everything from the beginning to the end before you start!**

If there are any errors or unclear parts in these instructions, please contact Andrea, Steffen, or Christopher (or edit it yourself).

### Table of contents
1. [Install CMSSW + UHH2 + SFrame](#1-install-the-framework-cmssw-sframe-fastjet-uhh2)
1. [Run local check](#2-run-local-check)
1. [Select a sample to produce](#3-select-a-sample-to-produce)
1. [Running jobs with CRAB](#4-running-jobs-with-crab)
    1. [Job configuration](#4a-job-configuration)
    1. [Job submission and job status checks](#4b-job-submission-and-job-status-checks)
    1. [How to handle failed jobs](#4c-how-to-handle-failed-jobs)
1. [After CRAB jobs are done](#5-after-crab-jobs-are-done)
    1. [Create XML file](#5a-create-xml-file)
    1. [Count (weighted) events](#5b-count-weighted-events)
    1. [Make the XML file available to the group](#5c-make-the-xml-file-available-to-the-group)

# 1. Install the framework (CMSSW, SFrame, FastJet, UHH2)

You need to install the newest UHH2 branch :exclamation: `RunII_106X_v2`. This section lists all necessary steps. For more detailed instructions, you can have a look at the [installation instructions for the `RunII_106X_v2` branch](https://github.com/UHH2/UHH2/wiki/Installing,-Compiling,-Ntuples-(UL-2016,17,18-datasets-in-CMSSW_10_6_X-v2)).

Make sure that you have no other UHH2/CMSSW environment active (i.e. open a clean shell). Then create a new, empty directory, e.g. `/nfs/dust/cms/user/<username>/uhh2-106X-v2/`, download the installation script to the new directory, and execute it:
```
wget https://raw.githubusercontent.com/UHH2/UHH2/RunII_106X_v2/scripts/install.sh
source install.sh
```
(**For csh users**: use the `install.csh` script instead. **For zsh users**: `source install.sh` should work.)

Immediately after running the install script, assuming you are now in `CMSSW_*/src/UHH2/`:
```
cmsenv
cd ../../../SFrame
source setup.sh
make -j4
cd ../CMSSW_*/src/UHH2
make -j9
```
**NB**: each time you log back in, you need to run both `cmsenv` and `source setup.sh`.

# 2. Run local check

After successful compilation, make sure everything is working as expected with the following command:
```
cd $CMSSW_BASE/src/UHH2/core/python/
cmsRun ntuplewriter_mc_UL18.py
```
Inspect the output `Ntuple.root` file with a `TBrowser` in ROOT. Does it contain any events? Are branches filled?

⚠️ Caveat: Some of the input samples given in the `ntuplewriter_*.py` script won't be found if you do not activate your voms-proxy; see section 4 below for more details on how to activate it.

ℹ️ You can type `cmsRun ntuplewriter_mc_UL18.py help` for a list of additional command line options (e.g. number of events to process).

# 3. Select a sample to produce

Commonly used samples, which we want to produce, are listed in [this Google Spreadsheet](https://docs.google.com/spreadsheets/d/1DkIeeY35Q8RjzKNu3l-V9LHBrzx795Z_T0cJbliDxBM/edit#gid=1768447514) (see "Data" and "SM MC" pages). Please enter your name in the "Responsible person" column, but do this before submitting any jobs to prevent multiple people producing the same sample.

All samples available to us for production can be found on [DAS](https://cmsweb.cern.ch/das/). Before submitting jobs, double-check if the dataset name given in the spreadsheet is indeed correct. See the [DAS FAQ](https://cmsweb.cern.ch/das/faq) to learn about query options.

For Run II Ultra Legacy, there is [this PdmV overview page](https://twiki.cern.ch/twiki/bin/view/CMS/PdmVRun2LegacyAnalysis) that also includes information about the dataset naming scheme. We want to produce :warning: **MiniAODv2** samples. Since the naming scheme might be confusing, especially in case of MC datasets, here an overview how to read MC dataset names:

![MC_DAS_sample_name_example](https://raw.githubusercontent.com/MatthiesC/images/main/MC_DAS_sample_name_example.png)

# 4. Running jobs with CRAB

We produce our ntuples using the [CRAB3](https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideCrab) software (**C**MS **R**emote **A**nalysis **B**uilder). It takes the datasets chosen in the previous step, runs the UHH2 ntuple generator on them, using nodes of the [Worldwide LHC Computing Grid](https://twiki.cern.ch/twiki/bin/view/LCG/WebHome), and transfers the output to the Tier-2 storage at DESY ("dCache", mounted at `/pnfs/desy.de/cms/`).

Enable grid commands:
```
source /cvmfs/grid.desy.de/etc/profile.d/grid-ui-env.sh
```
Make sure you can use CRAB commands and you have a valid grid proxy:
```
source /cvmfs/cms.cern.ch/crab3/crab.sh
voms-proxy-init -voms cms --valid 79:00
```

Check you can write to the shared UHH2 group area: [Tier-2 UHH2 group space](https://github.com/UHH2/UHH2/wiki/Tier2-UHH2-group-space) (follow this link to check)

## 4a. Job configuration

A template for CRAB job configuration is stored in `UHH2/scripts/crab/crab_template.py`. Copy the template and adjust it. You **must** change / check the following:

- :warning: The DAS name of the sample(s) specified by the `inputDatasets` variable (list of strings; you can use wildcards `*` which will be resolved automatically, but be careful using those).

- :warning: If you want to run the jobs with or without storing jet constituents in the output ntuples. This is specified by the `storeJetConstituents` (boolean) variable. Have a look into the "Comments" column in the Google spreadsheet for each sample if people need the jet constituents or not.

**NB:** You do not have to modify the other parameters, they should all work fine. In particular, the `maxMemoryMB` is set larger than default on purpose, since our jobs are somewhat RAM-hungry. Nevertheless, you can find documentation on all the CRAB config parameters in the [CRAB configuration file TWiki](https://twiki.cern.ch/twiki/bin/view/CMSPublic/CRAB3ConfigurationFile).

**Optionally**, you could change the following parameters:

- The ntuplewriter config file used, specified by `config.JobType.psetName`. There are specific configs for processing UL/non-UL 16/17/18 data/MC samples in the `UHH2/core/python` directory. There are also configs for running with jet constituents stored. In the newest version of `crab_template.py`, the correct ntuplewriter is chosen automatically (the information is taken from the DAS dataset name; this so far only works for UL samples).

- The events per job, specified by `config.Data.unitsPerJob`. In general it isn't recommended to process too many events in one job. We recommend about 24000 events, although for very large samples you may want to increase this to avoid having too many jobs overall (it is more efficient to have fewer longer running jobs rather than many very short jobs, the latter tends to put you further down in the queue). As a rule of thumb, it processes ~ 4000 events/hour, plus extra time for other CRAB things. Note that CRAB has a maximum of 10K jobs per dataset.

- You can (but don't need to) modify `config.General.workArea = 'crab_Test'`. If you are using multiple crab configuration files, it probably makes sense to have an individual work area for each of them, using a more descriptive name than `crab_Test`. When submitting crab jobs (see next step), a working directory will be created with exactly that name: `UHH2/scripts/crab/crab_Test/`.

***

Please run the crab template:
```
python crab_template.py
```
This prints the so-called request names per dataset. Those request names are generated automatically by a function within the template. They are used to name work directories etc. but also they will be the default name of the XML file generated later on (see section 5 below). Please make sure that the request names look reasonable, containing enough information such that people later on can easily recognize which DAS dataset was used - albeit we will keep the "truth information" in a database (see section 5c).

## 4b. Job submission and job status checks

The default `crab` command allows only one dataset per configuration file. Since this is inefficient, we use a wrapper: `UHH2/scripts/crab/multicrab.py`. Instead of `crab <command> --<option1> --<option2> ...`, you have to write `./multicrab.py -c <command> -o <option1> -o <option2> ...` The [CRAB commands TWiki](https://twiki.cern.ch/twiki/bin/view/CMSPublic/CRAB3Commands) gives a full overview of possible commands, but stick to the commands presented here first if you are a CRAB beginner.

You could submit the jobs directly, but you should always do a dryrun beforehand:
```
./multicrab.py -c submit -o dryrun -o skip-estimates crab_template.py
```
This will usually take some minutes. After finishing, it will show you some information about how the jobs are split etc. Make sure that everything makes sense. (Using the `skip-estimates` option skips estimates of runtime and memory consumption; the CRAB client will also not run a local test job, so splitting results will be shown faster.) It also creates the working directory `UHH2/scripts/crab/crab_Test/` which you should not touch at all.

When you are sure everything is okay, start the jobs:
```
./multicrab.py -c proceed crab_template.py
```

You can now check the status of the jobs:
```
./multicrab.py -c status crab_template.py
```
This will display how many jobs are finished, still idle, have failed etc. Also, it shows you a URL of a dashboard monitoring webpage you can have a look at to get more detailed information (do not forget to click on "Sign in with CERN SSO" button when the Grafana dashboard asks for login).

You can still use the classical `crab` command to interact with the jobs of individual datasets. Get the status of dataset with request name `xxx` with:
```
crab status -d crab_Test/crab_xxx
```

## 4c. How to handle failed jobs

CRAB jobs sometimes run perfectly; sometimes they fail. Both the above status command and the dashboard gives you information why jobs have failed in the form of job exit codes. Those are documented in the [CRAB job exit codes TWiki](https://twiki.cern.ch/twiki/bin/viewauth/CMSPublic/JobExitCodes). If you have failed jobs, you should carefully check the job logs first! **Do not blindly resubmit jobs without first checking the job logs!**

You can get the job logs either by:
- looking at the Grafana monitoring page, there is a JobLog link for each job
- using `crab getlog --jobids x,y,z -d crab_Test/crab_xxx`, see [CRAB3Commands-crab getlog](https://twiki.cern.ch/twiki/bin/view/CMSPublic/CRAB3Commands#crab_getlog)

In the event of CRAB-related issues, e.g. FileReadErrors, this is often solved by `crab resubmit`.

However, errors such as MissingFileError, Segmentation Faults, too much RSS used, Wall Clock time limit, etc. hint that there are errors in our setup and must be fixed by us. **Please inform experts like Matthias, Andrea, Steffen, Christopher, etc. or open a GitHub Issue, if that happens. Those errors are not expected.**

If you run out of Wall Clock time (exit code 50664), you can resubmit with a longer time limit:
```
crab resubmit --maxjobruntime 2750 -d crab_Test/crab_xxx
```
where `2750` is the requested wall clock time in minutes (default is ca. 20 hours; the value of 2750 is the maximum one can request). Alternatively, you can use
```
./multicrab.py --extratime crab_template.py
```

If something doesn't work, please ask us first rather than posting on the Hypernews - it may be an easy fix, or something specific to our framework code.

If only part of the jobs finish, you may need to kill the task and submit a new one with only the missing events, with modifications to `unitsPerJob`, etc. More instructions here: [crab kill, follow-up tasks, duplicates](https://github.com/UHH2/UHH2/wiki/crab-kill,-follow-up-tasks,-duplicates)

# 5. After CRAB jobs are done

## 5a. Create XML file

After all jobs are successfully done, you should create an XML file for each dataset with a list of the output files:
```
./multicrab.py --xml crab_template.py
```
The resulting XML file will be called `xxx.xml`, with `xxx` being the request name. You should not rename the XML file, unless there is a specific reason to do so. As discussed earlier, the request name should be descriptive and should make clear which DAS dataset was used to avoid any confusion for other people (and for yourself).

Alternatively, you can use the pattern-matching script, which is called with the above command for all datasets behind the scenes, manually:
```
./create_dataset_xmlfile.py "/pnfs/desy.de/cms/tier2/store/group/uhh/uhh2ntuples/RunII_106X_v2/<PATH-TO-OUTPUT>/*.root" xxx.xml
```

## 5b. Count (weighted) events

You now must count the number of events in all the produced ntuples. Generally, you need to distinguish between the actual **number of events** and the **sum of event weights**. You can count with
```
cd $CMSSW_BASE/src/UHH2/scripts/crab/
python readaMCatNloEntries.py 10 xxx.xml <FAST-METHOD>
```
where 10 refers to the number of CPU threads used in parallel for the counting. :warning: Please be respectful to other users on the machine and adjust this number accordingly! Replace `<FAST-METHOD>` with either `True` or `False`:
- `True`: Opens each ntuple file and counts the **number of events** in the tree, ignoring event weights. Relatively fast.
- `False`: Opens each ntuple file and **sums the event weights**. Very slow. Depending on the dataset size and the number of workers you choose, this can take hours. You might consider using tools like `tmux` for this such that the counting doesn't interrupt due to a broken SSH pipe and you need to start all over again.

Alternatively, you can use these commands to run over all XML files and not type the above command individually:
```
./multicrab.py --readEntriesFast 10 crab_template.py
./multicrab.py --readEntries 10 crab_template.py
```

When done, it will append the XML file by one line, stating the result as XML comment.

For real data, it is enough to only do the fast method since real data events naturally have a weight of 1. Please make sure that the number of events you counted matches the number of events of the input dataset in DAS. You can get the unweighted number of events using this DAS query (you can execute it either in the DAS webinterface or in the command line like `dasgoclient -query "<query>"`):
```
dataset=/SingleMuon/Run2018A-UL2018_MiniAODv2-v2/MINIAOD | grep dataset.nevents
```
This number has already been put into the [Google Spreadsheet](https://docs.google.com/spreadsheets/d/1DkIeeY35Q8RjzKNu3l-V9LHBrzx795Z_T0cJbliDxBM/edit#gid=1768447514) for most samples, but please verify it yourself to double-check!

:warning: **For real data, you really need to make sure that the number of events matches exactly! Data is sacred! In other words: Every single CRAB job must finish!**

For MC, please do both the fast and the slow counting method. Again, the number of events counted with the fast method should match the DAS number. However, for MC, we can be a bit more relaxed: If some jobs fail and the number of missing events is 1-2%, it's fine. But please do your best with resubmitting jobs before giving up on some stubborn jobs that simply don't want to finish. As said before, please also compute the sum of weights with the slow method; the sum of event weights is needed to correctly apply MC lumi weights later on in analysis.

:warning: It can happen that you count more events in your output ntuples than shown in DAS, hinting that there is duplicate data. This is an absolute No-Go! Please check what causes this if you encounter this issue. One possible reason is described [here](https://github.com/UHH2/UHH2/wiki/crab-kill,-follow-up-tasks,-duplicates#producing-xml-for-the-original-killed-task). In the unfortunate case that you cannot trace it down, you will need to start a fresh CRAB config and restart from scratch (but ask other people beforehand in case they have an idea how to fix things in order to not waste computing resources).

## 5c. Make the XML file available to the group

Inside `UHH2/common/` you can find the `UHH2-datasets` repository. It is a git repo disconnected from the other parts of UHH2, holding all XML files of all UHH2 ntuples. Enter the directory and type
```
git remote -v
```
You will see that the remote repo `UHH2` is located at our central UHH2 GitHub: `https://github.com/UHH2/UHH2-datasets.git`. Please visit https://github.com/UHH2/UHH2-datasets and fork the repo if you haven't done so yet. Add your fork as another remote:
```
git remote add fork https://github.com/<YOUR-GITHUB-USERNAME>/UHH2-datasets.git
```
Please pull the latest changes of the central repo to your local copy:
```
git pull UHH2
```

Now place your created XML file into the directory `UHH2-datasets/RunII_106X_v2/<data/SM/BSM>/<year>/` (be careful not to overwrite existing files in the unlikely case that the same filename already exists). In addition to adding the XML files to the repo, you are also asked to update the database `UHH2-datasets/CrossSectionHelper.py` which keeps track of all the samples in the repo. The minimum information one needs to add to the database is:
- a short, descriptive name of the dataset (i.e. the key in the dictionary `__values_dict`)
- the cross section (`XSValues`, given in pb); there are different sources one can use: XSDB (a link to the respective entry is given when you query the sample in DAS), [GenXSecAnalyzer](https://twiki.cern.ch/twiki/bin/viewauth/CMS/HowToGenXSecAnalyzer), or dedicated theory calculations (most importantly for TTbar and SingleTop); for real data, please don't state a cross section
- the sum of event weights (misleadingly called `NEvents` - do not enter just the plain number of events here (except for real data))
- `XmlValues`: the path to the XML file (beginning with `RunII_106X_v2/...`) and the original DAS sample name (`XmlSource` fields)
- if applicable, also provide the branching ratio (`BRValues`) - only really needed for TTbar and SingleTop samples (for e.g. DYJetsToLL and WJetsToLNu, the branching ratio is already accounted for in the cross section)

⚠️ You can always give fields ending with `_13TeV` or `_<year>`; if a `_13TeV` field is given, that one will be used and not the year-dependent fields (so, it does not make sense to provide both).
⚠️ Please stick to the given formatting (and use spaces, not tabs)! Else, maintaining the database becomes a hassle!

Upload your changes to your fork:
```
git add CrossSectionHelper.py <THE-NEW-XML-FILES>
git commit -m '<MEANINGFUL-MESSAGE>' # e.g. 'QCD HT-binned UL18 samples'
git push fork
```
Now go to GitHub again and open a Pull Request (PR: pull the changes from your fork to the central `UHH2-datasets` repo). After the PR is merged by Matthias or another person in charge, you should do `git fetch UHH2` to update the local git log.