# Intro

This page covers:

- creating a list of the runs/lumisections in a set of Ntuples
- getting the "reference" set of runs/lumisections for a dataset
- creating a lumi mask to process those "missing" runs/lumisections (i.e. those in the reference, that are not in the existing set of ntuples)

In particular, this method is used for the disk failure at T2 DESY (June 2020) that lost some group ntuples.

N.B. "lumilist" is used here to refer to a JSON of runs/lumisections.

N.B.2 all script referred to here are in `UHH2/scripts`, apart from `compareJSON.py` and `mergeJSON.py`, which already exist in CMSSW, and are executable from any location.

# Method

## Create list of ntuples to check

(Optional) Create a copy of the XML, excluding certain (e.g. missing) ntuples:

```
./commentOutBadXML.sh <XML filename> <list of missing ntuples>
```

where the list of missing ntuples should just be a txt file with a list of filepaths, e.g. the list from Christoph Wissing.
This script will produce the file `X_nobad.xml`.

> **NB** at this point, if you are running over MC, you may want to save yourself some trouble, by running the `readaMCatNloEntries.py` script over the new `X_nobad.xml` file. Comparing it to the number in the google sheet, you can see what fraction of events are missing, and whether it is worth processing them. e.g. if you only lose 1% of a large QCD MC, it may not be important.

1. Convert that into plain txt:

```
./xmlToTxt.sh X_nobad.xml X_nobad.txt
```

## Create lumi list from list of ntuples

We create our lumilist (`lumilist_X_nobad.json`) from the txt file (this may take a while!):

```
root -q -b 'dump_lumilist.C+("X_nobad.txt","lumilist_X_nobad.json")'
```

One can also use the `splitAndDumpLumiList.sh` script to run this in parallel:

```
./splitAndDumpLumiList.sh X_nobad.txt lumilist_X_nobad.json
```

Note that it requires you to run `mergeJSON.py` afterwards.

## Create reference lumilist JSON

Only for **data**: if not already done once, create Golden JSON per Run period:

```
./splitGoldenJSONbyRunPeriod.sh 2016
```

where you can also tell it 2017, or 2018.
This will produces files, e.g. `Golden_2016_RunA.json`

Only for **MC**: create a reference lumilist JSON for your sample:

```
./lumi_list_from_das.py <DATASET NAME> dataset_all.json
```

## Create lumi mask of missing runs/lumisections:

Diff the reference JSON & your json of "good" lumisections, 

e.g. for data:

```
compareJSON.py --sub Golden_2016_RunA.json lumilist_X_nobad.json missing.json
```

e.g. for MC:

```
compareJSON.py --sub dataset_all.json lumilist_X_nobad.json missing.json
```

You can then use `missing.json` in your `crab_template.py` in the `config.Data.lumiMask` attribute.
You may need to modify the `get_request_name()` function in `crab_template.py` if you already ran the original CRAB jobs, to avoid clashing names.

## Setting up the new XML

After your CRAB jobs have finished, and you have dumped the new files into an XML files, you can use the `crab/combineXML.py` script to combine with your `X_nobad.xml`. Then you can use `readaMCatNloEntries.py` as per usual, and commit it to the UHH2-datasets repository.