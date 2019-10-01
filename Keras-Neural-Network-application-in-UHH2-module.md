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
scram b -j 10
```

Convert your network into lwtnn format:
LWTNN package is already install, you can extract path ot it automaticly
```
export lwtnn_point=$(scram tool tag lwtnn LWTNN_BASE)
```
I recommend to store all files related to network in one place and set path to it (as exmaple local installation of [UHH2/lwtnnExample](https://github.com/UHH2/lwtnnExample/tree/master) module is used):
```
export input_path=/nfs/dust/cms/user/karavdia/lwtnn_TEST_tmp/lwtnnExample/KerasDNNModel/
```

Depending on type of your network, ltwnn can extract json for variables itself.
```
python3 $lwtnn_point/converters/keras2json.py $input_path/architecture.json $input_path/variables.json $input_path/weights.h5 > neural_net.json
```

The step above creates "neural_net.json" file, which contains network description (architecture and weights) 