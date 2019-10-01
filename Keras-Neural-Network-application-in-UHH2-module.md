Install CMSSW 11X version (should be default for UL setup):

```
ssh naf-cms-el7
export SCRAM_ARCH=slc7_amd64_gcc700
module use -a /afs/desy.de/group/cms/modulefiles/
module load cmssw
(optional, list all CMSSW versions available) scram list CMSSW
cmsrel CMSSW_11_0_0_pre7
cd CMSSW_11_0_0_pre7/src
cmsenv
git cms-init
```