_This is a WiP page that will be completed later this week. If there are any comments or suggestions what to add in the meantime, let me know!_

This page documents what one needs to do in case crab jobs keep failing, and follow-up jobs are not able to fix the issue. The instructions given here are meant only as a last resort, and should only be used in case the first two steps have been tried and failed:

* [Production instruction (MiniAODv2, Summer20UL)](https://github.com/UHH2/UHH2/wiki/Production-instruction-(MiniAODv2,-Summer20UL))
* [crab kill, follow up tasks, duplicates](https://github.com/UHH2/UHH2/wiki/crab-kill,-follow-up-tasks,-duplicates)

Ideally, this will not be needed ever again, but in case another reproduction is needed at some point, this page will document the required steps. Specifically, these commands are used to handle jobs that are repeatedly killed by crab due to high runtime.

# Collecting the ingredients

To run some failed jobs locally, you will need the lumisections to run, and the corresponding files from the input dataset in which these can be found. To obtain these, we can use the `preparelocal` option of crab. First, we need a crab submitfile that only contains what we want to run. This can be obtained in the same way as for a follow-up task, as described in [crab kill, follow up tasks, duplicates](https://github.com/UHH2/UHH2/wiki/crab-kill,-follow-up-tasks,-duplicates).

You will need to submit the follow-up job (even if you know that all jobs will crash), as described in [Production instruction (MiniAODv2, Summer20UL)](https://github.com/UHH2/UHH2/wiki/Production-instruction-(MiniAODv2,-Summer20UL)). Once that is done, you can use the command

`crab preparelocal -d workdir/crab_workdir`

on the created working directory. You will find a new subfolder in there: `workdir/crab_workdir/local`. In this `local` directory, you'll find two relevant files: `input_files.tar.gz` and `run_and_lumis.tar.gz`. Using `tar -xf`, you can unpack these, and will obtain N files from each of them, where N is the number of jobs to be run offline.

# Preparing the local running

## Copying over the input files
This is assuming that you are in your CMSSW src directory, have activated the CMSSW environment (`cmsenv`) and your GRID proxy. Go into the `core/python` directory and (to keep things clean) create a workdir we'll use to work in. Next, you'll want to copy the required root file(s) to this local directory to run on. The needed file name(s) can be found in the `job_input_file_list_X.txt` file, where `X` denotes the index of the job to run. An example command for the copy is

`xrdcp "root://cmsxrootd.fnal.gov//store/data/Run2018D/EGamma/MINIAOD/UL2018_MiniAODv2-v2/2810000/819DCE6F-E39A-784F-A806-A9B3B09353B0.root"`

where we use the leading `root://cmsxrootd.fnal.gov/` redirector - if there are issues with that, `root://xrootd-cms.infn.it/` is an alternative (find more documentation [here](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookXrootdService#ReDirector)). The copying process might take a while as the files have sizes of O(20 GB).

## Preparing the CMSSW config
Next, we need to prepare the CMSSW config file we'll use to run the desired job. For this, copy the appropriate example from the `core/python` directory to your workdir - in the given example, this could be `ntuplewriter_data_UL18_leadingjetConstits.py`. A few adjustments are required in this file:

### Adjusting the input files
Adjust the input file list to run on the file(s) you copied over. An example:

```
process.source.fileNames = cms.untracked.vstring([
    'file:819DCE6F-E39A-784F-A806-A9B3B09353B0.root'
])
```

### Setting the correct lumisections
Restrict the running to the missing lumisections (obtained from the `job_lumis_X.json` from the first step). An example:

```
process.source.lumisToProcess = cms.untracked.VLuminosityBlockRange([
    "320500:327-320500:328",
    "320500:335-320500:335",
])
```

### Misc. adjustments
You need to overwrite the maximal number of events that is set by default:

```
process.maxEvents = cms.untracked.PSet(
    input = cms.untracked.int32(-1)
)
```

**Very important:** This needs to be set below the line containing `parse_apply_opts(process, options)` to overwrite the value set in that function!

Finally, you might want to adjust the frequency of status outputs while the jobs is running:

`process.MessageLogger.cerr.FwkReport.reportEvery = 1`

# Running your job
To reiterate what was written above: these instructions are supposed to be a last resort in case running the jobs in all other ways has failed. Therefore, we'll use the most brute force way imaginable here, that is not requiring any surrounding framework: just running the job on one of our login nodes. Therefore, its crucial to be mindful of other people using these nodes - please only run this over night or the weekend (or both)!

## Submission
To avoid the "broke pipe" error, start a tmux session with the command `tmux` (or use your favorite other terminal management tool). Tmux commands and instructions can be, for example, found [https://www.hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/](here).

With the tmux session open, you can run your job by executing `cmsRun your_config_file`. You should see some initialization outputs, and then an event loop will begin at some point. Detach from your tmux session (by default with `C-b d`) and note the node you have been running on (for example `naf-cms13.desy.de`). The job is now running, and you can check back in a few hours.

## Checking the status
If you want to check the job status, simply connect to your tmux session again. First, connect to the same node you submitted the job on, then run `tmux ls` to see the running sessions. If you did not set a name, they are indexed - you can connect to the Nth one using `tmux attach -t N`.

## Finishing
Should the job be finished, close the tmux session (`exit`) and check if the root file looks good (open it via `root -l outputfile.root`), was properly closed and contains events.

# Copying the result to the tier2
In the last step, you need to copy the file(s) you created to the central storage, so other people can access it. Useful commands for that can be found in [Working with DESY T2 dCache (pnfs)](https://github.com/UHH2/UHH2/wiki/Working-with-DESY-T2-dCache-(pnfs)). I recommend creating a custom directory next to the (timestamped) ones generated by crab, for example `/pnfs/desy.de/cms/tier2/store/group/uhh/uhh2ntuples/RunII_106X_v2/UL18/EGamma/crab_EGamma_Run2018D-UL2018_MiniAODv2-v2/230302_local/0000`. Make sure to add the `0000` folder to have the path have the same format as all others. Then, create your xml file (adding your custom files), count the events and proceed as usual.