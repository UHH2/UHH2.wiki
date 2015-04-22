# Ntuple Production with CMSSW

## 1. Setup CMSSW and git

You might not need this if you already have a recent CMSSW version with working git. This section summarizes all steps needed for completeness.

Basic environment setup:
```
source /cvmfs/cms.cern.ch/cmsset_default.sh
export SCRAM_ARCH=slc6_amd64_gcc491
export CMSSW_GIT_REFERENCE=<DIRECTORYWITHENOUGHSPACE>/cmssw.git 
(last line is not needed if you have less than 90% used of your afs quota at desy)
```
where the variable "CMSSW_GIT_REFERENCE" points to a directory where you have enough space to hold the git objects for CMSSW.

Checkout CMSSW and init environment:
```
cmsrel CMSSW_7_4_0_pre6
cd CMSSW_7_4_0_pre6/src
cmsenv
git cms-init
```

## 2. Apply POG Recipes

Now update CMSSW to implement additional recipes from the object groups. Right now, there is only one recipe to include for the electron ids, see [CutBasedElectronIdentificationRun2](https://twiki.cern.ch/twiki/bin/view/CMS/CutBasedElectronIdentificationRun2). Note that the recipe there right now (2015-02-25) boils down to
"git cms-merge-topic ikrav:egm_id_phys14" (do not type this command!).


However, it assumes that you have CMSSW72X. To apply the same change to CMSSW740, some more work is needed. Note that the steps will be similar to other recipes, so it is explained here in some detail:

```
# fetch the release the recipe is based on:
git fetch official-cmssw CMSSW_7_2_0
# fetch the change to merge according to the recipe:
git fetch -n https://github.com/ikrav/cmssw egm_id_phys14:egm_id_phys14
# now rebase the change between CMSSW720 and egm_id_phys14 on the current version:
git rebase -i --onto from-CMSSW_7_4_0_pre6 CMSSW_7_2_0 egm_id_phys14
```

Note that the interactive rebasing will let you pick the commits to use. Only use the two commites for electron id (fc09a2a, 0d9227c), not the ones for photon id (f729f8e, a5841dd, ...), as the photon id changes do not compile in the new release and we do not use it anyway. (To find out which commit to pick, use gitk before the rebase and inspect the changed files).

The branch "egm_id_phys14" now contains the forward-ported changes by the recipe. Note that of course this only works when the code from the recipe is still compatible with the newer release.

Now sparse-checkout the affected packages (=the directories which have been created by the above commands) and compile
```
echo RecoEgamma/ElectronIdentification >> .git/info/sparse-checkout
git read-tree -mu HEAD
scram b -j 8
```

## 3. Get UHH2

```
git clone https://github.com/UHH2/UHH2.git
```

Get the `next-ntuple-format` branch and switch to it:
```
# use 'git branch -a' if unsure about the remote branchname
git checkout -b next-ntuple-format #remotes/origin/next-ntuple-format
cd UHH2
git checkout next-ntuple-format
cd ..
```

Compile and test run:
```
scram b -j 8
cmsRun UHH2/core/python/ntuplewriter.py
```

This should ntupelize some events. 

## 4. Known Issues

For CMSSW740pre8, fastjet 3.1.0 is shipped which is known to have a bug, which -- in extremely rare cases -- makes cmsRun go in an infinite loop or crash (this will be fixed in fastjet 3.1.2). The currently known affected events are:
```
entry 15027 of /store/mc/Phys14DR/TTJets_MSDecaysCKM_central_Tune4C_13TeV-madgraph-tauola/MINIAODSIM/PU20bx25_PHYS14_25_V1-v1/10000/4451D0A5-6F76-E411-86CD-002590DB91C6.root
entry 44074 of /store/mc/Phys14DR/DYJetsToLL_M-50_HT-200to400_Tune4C_13TeV-madgraph-tauola/MINIAODSIM/PU20bx25_PHYS14_25_V1-v1/00000/D884CBD4-B66F-E411-A47A-20CF305B050D.root
```

Possible workarounds:
 * skip these events
 * install fastjet 3.1.2. and make cmsRun use that by adding it early to LD_LIBRARY_PATH. Note that CMSSW required de-inlining some (very few!) methods to link successfully
 * checkout `RecoJets/JetProducers` and edit `VirtualJetProducer.cc` to use other random seeds for these events.
 * (untested:) Change the `minSeed` for the affected jet producers (`ak4CHS` and `ca8CHS`)


