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




The list of commonly used samples is collected here:
https://docs.google.com/spreadsheets/d/19LSGDYDcXwhwowhub_-dIHpalkSmkYABOnRDSRnj38U/edit#gid=0

Please mark the sample(s) you are going to process with your name in column C of the table **before** submitting jobs!