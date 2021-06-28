For the analysis with UHH2 framework, one needs ntuples in UHH2 format. 
Such sample can be produced following just few steps described below. The instructions are written for UHH2:RunII_102X_v1 branch, but should work for earlier/later branches too.

If there are any errors or unclear parts in these instructions please contact Robin or Anastasia (or edit it yourself)

# 1. Install CMSSW+UHH2+SFrame

Please follow detailed instruction:
[Installing, Compiling, Ntuples (RunII 2016,17,18 datasets in CMSSW_10_2_X v1)](https://github.com/UHH2/UHH2/wiki/Installing,-Compiling,-Ntuples-(RunII-2016,17,-18-datasets-in-CMSSW_10_2_X-v1))

It is recommended to fork UHH2 repository first and create copy of RunII_102X_v1 branch in your UHH2 version, instead of using copy of central repository. i.e modify install script:
[scripts/install.sh#L136](https://github.com/UHH2/UHH2/blob/RunII_102X_v1/scripts/install.sh#L136)
With something like this:
```
git clone https://github.com/YOURGITHUBNAME/UHH2.git                                                                                                             
cd UHH2                                                                                                                                                                    
git remote add upstreamUHH2 https://github.com/UHH2/UHH2.git
git fetch upstreamUHH2
git checkout upstreamUHH2/RunII_102X_v1 -b myRunII_102X_v1_production
```

With such set up any changes you wish to propagate to the main repository, e.g xml files of freshly produced dataset, can be easily done with Pull Request (PR).

## 1b. I've already got the code

If you have already checked out the repository, you should pull any recent changes from the main UHH2 remote (`upstreamUHH2` in the above instructions) and recompile - best is to first `make clean && scram b clean` then `make`.

# 2. Run local check

After successful compilation, make sure everything is working as expected with the following command:
```
cd UHH2/core/python/
cmsRun ntuplewriter_mc_2018.py
```
Inspect the output Ntuple.root file with a `TBrowser` in ROOT. Does it contain any events? Are branches filled? (Caveat: Some of the input samples given in the `ntuplewriter_*.py` script won't be found if you do not activate your voms-proxy; see section 5 below for more details on how to activate it.)

# 3. Select sample from the list
The list of commonly used samples is collected here:
https://docs.google.com/spreadsheets/d/19LSGDYDcXwhwowhub_-dIHpalkSmkYABOnRDSRnj38U/edit#gid=0

Please mark the sample(s) you are going to process with your name in column C of the table **before** submitting jobs!

# 4. Configure CRAB job
The template of crab config is stored in [`UHH2/scripts/crab/crab_template.py`](https://github.com/UHH2/UHH2/blob/RunII_102X_v1/scripts/crab/crab_template.py)

You **must** change / check the following:

- the DAS name of the sample(s) specified by `inputDatasets` variable: [scripts/crab/crab_template.py#L68](https://github.com/UHH2/UHH2/blob/RunII_102X_v1/scripts/crab/crab_template.py#L68)

- the config file used, specified by `config.JobType.psetName`. There should already exist specific configs for processing 2016/17/18 for data/MC in the `UHH2/core/python` directory. There are also configs for running with jet constituents stored. This parameter can be modified here: [scripts/crab/crab_template.py#L88](https://github.com/UHH2/UHH2/blob/RunII_102X_v1/scripts/crab/crab_template.py#L88)

- the events per job, specified by `config.Data.unitsPerJob`. In general it isn't recommended to process too many events in one job. We recommend about 24000 events, although for very large samples you may want to increase this to avoid having too many jobs overall (it is more efficient to have fewer longer running jobs rather than many very short jobs, the latter tends to put you further down in the queue). As a rule of thumb, it processes ~ 4000 events/hour, plus extra time for other CRAB things. Note that CRAB has a maximum of 10K jobs per dataset. This parameter can be modified here: 
[scripts/crab/crab_template.py#L94](https://github.com/UHH2/UHH2/blob/RunII_102X_v1/scripts/crab/crab_template.py#L94)

**NB** you do not have to modify the other parameters, they should all work fine. In particular, the `maxMemoryMB` is set larger than default on purpose, since our jobs are somewhat RAM-hungry.

## 4b. CRAB jobs for MC datasets with > 100000 lumis bug

The standard template will not work for buggy MC datasets with > 100000 lumisections in a block. Whilst it will submit, if you check for `crab status` it will say e.g.:

```
Failure message from server:	Block xxxxxxxxxxxxxxxxxxxxxxxxxx contains more than 100000 lumis.
				This blows up CRAB server memory
				CRAB can only split this by ignoring lumi information. You can do this
				using FileBased split algorithm and avoiding any additional request
				wich may cause lumi information to be looked up. See CRAB FAQ for more info:
				https://twiki.cern.ch/twiki/bin/view/CMSPublic/CRAB3FAQ
```

For reference: https://twiki.cern.ch/twiki/bin/view/CMSPublic/CRAB3FAQ#crab_submit_fails_with_Block_AN1

To solve this we need to split that dataset by # files instead. You should do this separately for each of the problematic datasets, since it requires a per-dataset configuration:

- First look at the largest number of events / file. You can do this from the commandline e.g.:

```
dasgoclient --query="file dataset=<DATASET NAME> | grep file.nevents" | sort -n
```

Note the last number, this is the largest number of events in a single file.
Also have a look at the spread of values - typically a lot of files will have similar number of events per file.
We need this to determine how many files per job we can process.

- **Is this < 70000 events?** If so, you can do at least 1 file per job, since a default job runs for maximum 22 hours, and we do ~ 4000 events / hour. Using this, you can estimate how many files per job you need.

- **Is this > 70000 events?** If so, we can only do 1 file per job, and will have to ask for longer runtime. This should be estimated as: `60 * largest events per file / 4000`. Note that CRAB can only guarantee a maximum of 2750 minutes (~46 hours) so if it's larger than this, expect some job failures. 

- Modify the `crab_template.py` script:
```
config.Data.splitting = 'FileBased'
config.Data.unitsPerJob = <files per job>
```

And if you need to ask for a longer runtime, add in:
```
config.JobType.maxJobRuntimeMin = <maximum runtime>
```

**N.B.** you should try using the standard template first! If that fails with the above error, then use this method. However, file-based splitting is very slow, and we normally have trouble processing all files within the time limit, so it is not the recommended method in general, only as a last resort. Additionally, `crab report` is broken for file-based splitting.

# 5. Submission of CRAB jobs
The jobs will be run on the Grid, so before submitting them make sure voms is set, etc:
```
source /cvmfs/cms.cern.ch/common/crab-setup.sh
voms-proxy-init -voms cms --valid 79:00
# If you have certificate difficulties, maybe worth trying: export X509_USER_PROXY=/tmp/x509up_u26160
```

If you haven't already, check you can write to the shared group area: [Tier2 UHH2 group space](https://github.com/UHH2/UHH2/wiki/Tier2-UHH2-group-space)

The next step is submission:
```
cd UHH2/scripts/crab
./multicrab.py -s crab_template.py
```

You can then check their status either via `crab status -d crab_Test/xxx`, `./multicrab.py --status xxx`, or the Dashboard webpage (see link in `crab status -d xxx`).

**DATA**: try to ensure **all** jobs are completed - data is sacred!

**MC**: 1 or 2 failed jobs (<1%) are acceptable 

## 5b. Problems with CRAB jobs

CRAB jobs sometimes run perfectly; sometimes they fail. If they fail, you should carefully check the job logs first! **Do not blindly resubmit jobs without first checking the job log**

You can get the job log either by:
- looking at the Grafana monitoring page, there is a JobLog link for each job
- using `crab getlog --jobids x,y,z -d XXXX`, see [CRAB3Commands-crab getlog](https://twiki.cern.ch/twiki/bin/view/CMSPublic/CRAB3Commands#crab_getlog)

In the event of CRAB-related issues, e.g. FileReadErrors, this is often solved by `crab resubmit`.

However, errors such as MissingFileError, Segmentation Faults, too much RSS used, Wall Clock Time Limit, etc, these are errors in our setup and must be fixed by us. **Please inform Robin or Anastasia, or log a Github Issue, if that happens - they are not expected.**

If you run out of Wall Clock time, you can resubmit with a longer time limit:
```
crab resubmit --maxjobruntime 2750 -d XXXX
```

If something doesn't work, please ask us first rather than posting on the Hypernews - it may be an easy fix, or something specific to our framework code.

If you only part of the jobs finish, you may need to kill the task and submit a new one with only the missing events, with modifications to `unitsPerJob`, etc. More instructions here: [crab kill, follow-up tasks, duplicates](https://github.com/UHH2/UHH2/wiki/crab-kill,-follow-up-tasks,-duplicates)

# 6. Create XML file
After all jobs are successfully done, you should create an XML file for each dataset with a list of the output files:
```
cd UHH2/scripts/crab/
./create_dataset_xmlfile.py "/pnfs/desy.de/cms/tier2/store/user/YOURCERNNAME/PATHtoOUTPUT/*.root" MC_SampleNickName.xml
```
SampleNickName is Short name of your choice, just do not forget to write it down in column D of the spreadsheet:
https://docs.google.com/spreadsheets/d/19LSGDYDcXwhwowhub_-dIHpalkSmkYABOnRDSRnj38U/edit#gid=0&range=D:D

Please also add in the XML filename if the sample includes jet constituents, e.g. `MC_TTbar_leadingJetConstituents.xml`

# 7. Count number of (weighted) events
```
cd UHH2/scripts/crab/
python readaMCatNloEntries.py 10 MC_SampleNickName.xml True
```
The last parameter set as `False` ensures counting of weighted events (important for amc@NLO and Poweg). If you know that all event weights are == 1, then use `True` instead for faster processing.

Please put number of (weighted) events to column G of the spreadsheet: 
https://docs.google.com/spreadsheets/d/19LSGDYDcXwhwowhub_-dIHpalkSmkYABOnRDSRnj38U/edit#gid=0&range=G:G

NB if you are using weighted events, this will take a while. In the above command, it uses 10 parallel processes to do the counting - please modify this appropriately, being respectful of other users on the machine.

# 8. Make XML file available for the group
We store XML files with processed datasets in [`UHH2/common/datasets/RunII_102X_v1/`](https://github.com/UHH2/UHH2/tree/RunII_102X_v1/common/datasets/RunII_102X_v1). Please note that samples for different years are stored in folders according to year tag: ensure your xml file is in the respective folder, e.g. `$UHH2/common/datasets/RunII_102X_v1/2018/` for 2018 MC.

Finally you can add, commit, & push your new XML file(s) to your repository, and create a Pull Request (PR) on github. If you commit only XML files, please use `[ci skip]` in the comment of the PR to skip the detailed automated tests of the PR. Please do not commit _both_ new XML files & code changes in the same PR, do them as separate PRs.

# 9. Getting MC cross sections
If you are producing a MC sample that is not BSM (e.g. a background) you should also update the cross section field in the spreadsheet. The instruction here are based on this [Twiki](https://twiki.cern.ch/twiki/bin/viewauth/CMS/HowToGenXSecAnalyzer#Automated_scripts_to_compute_the) 

Some of the steps listed there are not working/not really needed. What you need to do is:

```
voms-proxy-init -voms cms
cd CMSSW_10_2_10/src
cmsenv
cd ../../
# download the genproduction reposotory
git clone https://github.com/cms-sw/genproductions.git
cd genproductions/test/calculateXSectionAndFilterEfficiency

# input parameters:
# -f wants the input file containing the list of dataset names (default) or McM prepID (requires -m)
# -c specifies the campaign, i.e. the string to be used to search for the secondary dataset name /.../*Moriond17*/*
# -d specifies the datatier to be used, i.e.  /.../*/MINIAODSIM
# -n number of events to be used for each dataset to compute the cross section
# -m use the McM prepID instead of the dataset names

# run using list of dataset names mode
./calculateXSectionAndFilterEfficiency.sh -f datasets.txt -c Moriond17 -d MINIAODSIM -n 1000000
```
When cloning the `genproduction` repository you will get an example `datasets.txt`.

Please make sure that you are using the correct campaign.

You may need to try the last step several times before it is working. When you will succeed it will print on the terminal something like `cmsRun genXsec_cfg.py inputFiles="/store/mc/RunIIAutumn18MiniAOD/ZJetsToQQ_HT400to600_qc19_4j_TuneCP5_13TeV-madgraphMLM-pythia8/MINIAODSIM/102X_upgrade2018_realistic_v15-v1/10000/7D8C8A93-5881-B245-833F-46A35C2F674E.root" maxEvents=1000000 2>&1 | tee xsec_ZJetsToQQ_HT400to600_qc19_4j_TuneCP5_13TeV-madgraphMLM-pythia8.log` 

Copy and paste it to the terminal to obtain the cross section. The above mentioned [Twiki](https://twiki.cern.ch/twiki/bin/viewauth/CMS/HowToGenXSecAnalyzer#Automated_scripts_to_compute_the)  states that the cross section that you should use is the one `After filter`.

You may also have problem with `perl` if the `LANG` variables are not properly set. A fix for that is described in [here](https://stackoverflow.com/questions/2499794/how-to-fix-a-locale-setting-warning-from-perl)

# 10. Update the spreadsheet
Please update the [spreadsheet here](https://docs.google.com/spreadsheets/d/19LSGDYDcXwhwowhub_-dIHpalkSmkYABOnRDSRnj38U/edit#gid=0) with the number of events you got in step 7 and (for MC) with the cross section you obtained in step 9. The lumi column will automatically be updated.