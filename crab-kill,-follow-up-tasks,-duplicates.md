## Creating follow-up job

If your task has trouble completing (e.g. lots of time out, stuck in IDLE), you can submit a "follow-up" task with only the data that was not processed in the original task:

1) Step 2 won’t work if you have running/transferring jobs, so if necessary do a crab kill first: `crab kill -d TASKNAME` on that task. Allow the system to process the command before proceeding to Step 2.

2) Do `crab report -d TASKNAME`. This will produce several JSON files in `TASKNAME/results`, including `notFinishedLumis.json`

3) Add to your `crab_template.py`:

```
config.Data.lumiMask = /PATH/TO/notFinishedLumis.json
```

with the path to that `notFinishedLumis.json` file produced in step 1.

3b) You can also modify other parameters, e.g. if most jobs hit WallClock limit, you should reduce `unitsPerJob` accordingly.

4) Submit your follow-up job.

## Producing XML for the original (killed) task

Follow the usual instructions: https://github.com/UHH2/UHH2/wiki/How-to-produce-sample-in-UHH2-format#6-create-xml-file

**IMPORTANT** :warning: even though a file exists on the T2 (`/pnfs`), does not mean that CRAB thought it had actually finished transferring (the `crab kill` may have interrupted it).

Therefore some of these events that were in the original task and exist on `/pnfs`, but are not considered "done" by CRAB, will appear **again** in the follow-up task. (i.e. you will have duplicate events!)

To solve this, you must produce a "cleaned" XML from the original task using the procedure below, and then combine it with the XML from the follow-up task.

### Producing "cleaned" XML

1) Produce a XML **ONLY** for ntuples from the **original** task, e.g. into `original.xml`. To do this, you **must** include the specific datetime subdirectory when you specify the file pattern:

e.g.:

- ✅ `/pnfs/desy.de/cms/tier2/store/user/xxx/QCD/crab_QCD/190607_083414/*/*.root`
- ❌ `/pnfs/desy.de/cms/tier2/store/user/xxx/QCD/crab_QCD/*/*/*.root`

otherwise you will end up with _both_ original and follow-up ntuples in the XML.

2) Locate the `crab.log` file for that task: usually in `TASKNAME/crab.log`

3) Run `scripts/crab/crabTransferXMLCheck.py`:

```
./crabTransferXMLCheck.py TASKNAME/crab.log original.xml cleaned.xml
```

where you should edit the paths to `crab.log` and `original.xml` as necessary.

This will produce `cleaned.xml` without those transferring files. It will also print info to screen about how many transferring files it found.

4) Once the follow-up task is finished, create a XML file **only** for its ntuples

5) Concatenate the `cleaned.xml` and follow-up XML files together. Then proceed as normal (e.g. run `readaMCatNloEntries.py` etc)

