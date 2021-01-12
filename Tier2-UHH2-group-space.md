We have a group space on the DESY Tier2 dCache:  `/pnfs/desy.de/cms/tier2/store/group/uhh/uhh2ntuples/`

This is so that we can collate ntuples in one common area for better tracking, etc.

## Usage in CRAB scripts

Make sure you have:

```
config.Site.storageSite = 'T2_DE_DESY'
config.Data.outLFNDirBase = '/store/group/uhh/uhh2ntuples/RunII_102X_v2/%s/' % (year)
```

in your CRAB script

## Checking permission

Note that you may **not** have permission to write there.

To check if you do, run:

```
crab checkwrite  --site=T2_DE_DESY --lfn=/store/group/uhh/uhh2ntuples/RunII_102X_v2/dummy/
```

(making sure you have a valid voms proxy first).

It should appear to do some writing, copying, and removing, ending with:

```
Checkwrite Result:
Success: Able to write in /store/group/uhh/uhh2ntuples/RunII_102X_v2/dummy/ on site T2_DE_DESY
```

If you don't see this, you may not have permission to write to the area (it should be obvious from the output message). See https://twiki.cern.ch/twiki/bin/view/CMSPublic/CRAB3Commands#crab_checkwrite for reference

Please ask Hartmut if you need to be given permission to write to the area.

## Trade-offs

✅ Shared area for all ntuples, easier to maintain (hopefully)

✅ Doesn't get replicated, so takes up 1/2 disk space


❌ Doesn't get replicated, so no backup incase things go 💩 

❌ Harder to track ownership of files in XMLs

## Accessing ntuples from outside NAF/DESY

Although the majority of UHH2 users are working on NAF machines, and can therefore easily access the ntuples, there are outside collaborators e.g. at CERN, KIT, USA.

In order to access our ntuples in sframe, they can modify the filepaths of ROOT files in the XML files, by prepending `root://dcache-cms-xrootd.desy.de` to the filename.

e.g. 
`/pnfs/desy.de/cms/tier2/store/group/uhh/uhh2ntuples/RunII_102X_v2/2018/BulkGravToWW_narrow_M-1200_TuneCP5_PSWeights_13TeV-madgraph/crab_BulkGravToWW_narrow_M-1200_TuneCP5_PSWeights_13TeV-madgraph_Autumn18_v2/200611_135602/0000/Ntuple_1.root`

becomes

`root://dcache-cms-xrootd.desy.de/pnfs/desy.de/cms/tier2/store/group/uhh/uhh2ntuples/RunII_102X_v2/2018/BulkGravToWW_narrow_M-1200_TuneCP5_PSWeights_13TeV-madgraph/crab_BulkGravToWW_narrow_M-1200_TuneCP5_PSWeights_13TeV-madgraph_Autumn18_v2/200611_135602/0000/Ntuple_1.root`

Note that you first need a valid voms proxy: `voms-proxy-init -voms cms`

## Debugging xrootd issues

To show what xrootd is doing, you can first set `export XRD_LOGLEVEL="Debug"`, then run your command.
