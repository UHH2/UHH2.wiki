# Ntuple Production with CMSSW

## 1. Setup CMSSW and git

You might not need this if you already have a recent CMSSW version with working git. This section summarizes all steps needed for completeness.

Basic environment setup:
```
source /cvmfs/cms.cern.ch/cmsset_default.sh
export SCRAM_ARCH=slc6_amd64_gcc491
export CMSSW_GIT_REFERENCE=SEE_BELOW
```
where the variable "CMSSW_GIT_REFERENCE" points to a directory where you have enough space to hold the git objects for CMSSW.

Checkout CMSSW and init environment:
```
cmsrel CMSSW_7_4_0_pre8
cd CMSSW_7_4_0_pre8/src
cmsenv
git cms-init
```

## 2. Apply POG Recipes

Now update CMSSW to implement additional recipes from the object groups. Right now, there is only one recipe to include for the electron ids, see [CutBasedElectronIdentificationRun2](https://twiki.cern.ch/twiki/bin/view/CMS/CutBasedElectronIdentificationRun2). Note that the recipe there right now (2015-02-25) boils down to
```
git cms-merge-topic ikrav:egm_id_phys14
```

However, it assumes that you have CMSSW72X. To apply the same change to CMSSW740, some more work is needed. Note that the steps will be similar to other recipes, so it is explained here in some detail:

```
# fetch the release the recipe is based on:
git fetch official-cmssw CMSSW_7_2_0
# fetch the change to merge according to the recipe:
git fetch -n https://github.com/ikrav/cmssw egm_id_phys14:egm_id_phys14
# now rebase the change between CMSSW720 and egm_id_phys14 on the current version:
git rebase --onto from-CMSSW_7_4_0_pre8 CMSSW_7_2_0 egm_id_phys14
```

The branch "egm_id_phys14" now contains the forward-ported changes by the recipe. Note that of course this only works when the code from the recipe is still compatible with the newer release.

Now sparse-checkout the affected packages:
```
echo RecoEgamma/ElectronIdentification >> .git/info/sparse-checkout
echo RecoEgamma/PhotonIdentification >> .git/info/sparse-checkout
git -mu read-tree HEAD
```

## 3. 

