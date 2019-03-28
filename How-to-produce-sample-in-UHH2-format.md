For the analysis with UHH2 framework, one needs ntuples in UHH2 format. 
Such sample can be produce following just few steps described below. The instruction is written for UHH2:RunII_102X_v1 branch, but should work for earlier/later branch too.
 
# 1. Install CMSSW+UHH2+SFrame

Please follow detailed instruction:
https://github.com/UHH2/UHH2/wiki/Installing,-Compiling,-Ntuples-(RunII-2016,17,-18-datasets-in-CMSSW_10_2_X-v1)

It is recommended to fork UHH2 repository first and create copy of RunII_102X_v1 branch in your UHH2 version, instead of using copy of central repository. i.e modify install script:
https://github.com/UHH2/UHH2/blob/RunII_102X_v1/scripts/install.sh#L136
With something like this:
```
git clone https://github.com/YOURGITHABNAME/UHH2.git                                                                                                             
cd UHH2                                                                                                                                                                    
git remote add upstreamUHH2 https://github.com/UHH2/UHH2.git
git fetch upstreamUHH2
git checkout upstreamUHH2/RunII_102X_v1 -b myRunII_102X_v1_production
```

With such set up any changes you wish to propagate to the main repository, e.g xml files of freshly produced dataset, can be easily done with Pull Request (PR).

# 2. Run local check

After successful compilation, make sure everything is working as expected, following command below:
```
cd $UHH2/core/python/
cmsRun ntuplewriter_mc_2018.py
```
Inspect output Ntuple.root file with root TBrowser. Does it contain any events? Are branches filled? 

# 3. Select sample from the list
The list of commonly used samples is collected here:
https://docs.google.com/spreadsheets/d/19LSGDYDcXwhwowhub_-dIHpalkSmkYABOnRDSRnj38U/edit#gid=0

Please mark sample you are going to process with your name in column C of the table **before** submitting jobs!

# 4. Configure crab job
The template of crab config is stored as $UHH2/scripts/crab/crab_template.py 

For sure you would like to modify DAS name of the sample(s):
https://github.com/UHH2/UHH2/blob/RunII_102X_v1/scripts/crab/crab_template.py#L15

And maybe also number of events per one job. 
In general it isn't recommended to process too many events in one job. We recommend to stay below 16000 events. This parameter can be modified here: 
https://github.com/UHH2/UHH2/blob/RunII_102X_v1/scripts/crab/crab_template.py#L50

# 5. Submission of crab jobs
The jobs are running on Grid, so before submitting them make sure voms is set, etc:
```
source /cvmfs/cms.cern.ch/crab3/crab.sh
voms-proxy-init -voms cms 79:00
export X509_USER_PROXY=/tmp/x509up_u26160
```
The next step is submittion:
```
./multicrab.py -s crab_template.py
```

# 5. Create xml file
After all jobs are successfully done, you should create xml list of the output files:
```
cd $UHH2/scripts/crab/
./create_dataset_xmlfile.py "/pnfs/desy.de/cms/tier2/store/user/YOURCERNNAME/PATHtoOUTPUT" MC_SampleNickName.xml
```

# 6. Count number of (weighted) events
```
cd $UHH2/scripts/crab/
python readaMCatNloEntries.py 10 MC_SampleNickName.xml False
```
The last parameter ensures counting of weighted events (important for Madgraph, amc@NLO, etc). 

# 7. Make xml file available for the group
We store xml files with processed datasets in $UHH2/common/datasets/RunII_102X_v1/. Please note that samples for different years are stored in folders according to year tag and move your xml file in respective folder, i.e $UHH2/common/datasets/RunII_102X_v1/2018/ for 2018 MC.

Finally you can push xml file to the repository and create PR on github. If you commit only xml files, do not forget to use `[ci skip]` in the comment of the PR to skip the detailed automated tests of the PR.