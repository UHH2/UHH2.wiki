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
