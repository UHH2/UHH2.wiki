We do not keep a mapping of MINIAOD file : Ntuple file (in theory this is available in the CRAB log files, which are on the Tier2). 
However, there are ways of figuring out which MINIAOD file(s) may have your Ntuple event of interest.

We can do this by querying DAS (https://cmsweb.cern.ch/das/) using the `dasgoclient` tool.

Note that this isn't only for MINIAOD - it will work with other data tiers.

1. Get the event number, lumi section, run number from the NTuple. For example, in any method that gets a `Event event` argument (e.g. the `process()` method of an `AnalysisModule`):

```
std::cout << "-- Event: " << event.event << " : " << event.luminosityBlock << " : " << event.run << std::endl;
```

In this example, let's assume we have event number = 52108988, luminosityBlock = 34749, run = 1.

2. We will need a GRID certificate, so init it:

```
voms-proxy-init -voms cms
```

3. Now, we query DAS. I don't think it's possible to query by event number; however it is possible by luminosity block. We use the query:

```
dasgoclient --query="file,lumi dataset=<DATASET>" | grep "[^0-9]<LUMI>[^0-9]"
```

where `<DATASET>` is your MINIAOD dataset, e.g. `/QCD_HT100to200_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/RunIISummer16MiniAODv3-PUMoriond17_94X_mcRun2_asymptotic_v3-v1/MINIAODSIM`, and `<LUMI>` is your luminosity block, here 34749. You do need the `[^0-9]` parts, to ensure e.g. it won't match `33479` or `34791`.

NB: for MC, you can't select on the Run number for some reason. But for data, you should add `run=<RUN>` after `dataset=<DATASET>`, where `<RUN>` is your run number, to narrow down the results.

This should return at least one result. Each result is on a separate line, in the form `FILENAME [lumi,lumi,lumi,...]`

4. You can now run `cmsRun` over the MINIAOD files. In your CMSSW config file, add an `eventsToProcess` attribute to your `process.source` module:

```
process.source.eventsToProcess = cms.untracked.VEventRange('1:52108988')
```

The string is in the format `RUN_NUMBER:EVENT_NUMBER`.

More info: https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuidePoolInputSources#Example_6_Selecting_Input_Lumi_B


5. Running your CMSSW config should now only run over that one event.
