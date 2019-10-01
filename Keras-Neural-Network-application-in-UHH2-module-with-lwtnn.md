# Prepare trained network
First of all you need architecture and trained weights of your network stored. 
```
# get the architecture as a json string
arch = model.to_json()
# save the architecture string to a file somehow, the below will work
with open('architecture.json', 'w') as arch_file:
    arch_file.write(arch)
# now save the weights as an HDF5 file
model.save_weights('weights.h5')
```
For more detailed explanations see [Keras-Converter section in lwtnn](https://github.com/lwtnn/lwtnn/wiki/Keras-Converter).


# Convert network
lwtnn package is provided as external package in CMSSW. Unfortunately there were few issues in convertors, fixed only in CMSSW 11X releases and above. Therefore to do first step, one has to install 11X CMSSW version.  
## Install CMSSW 11X version:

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

## Convert your network into lwtnn format:
LWTNN package is already install and you can extract path to it:
```
export lwtnn_point=$(scram tool tag lwtnn LWTNN_BASE)
```
I recommend to store/copy all files related to network obtained in  in one place and set path to it (as exmaple local installation of [UHH2/lwtnnExample](https://github.com/UHH2/lwtnnExample/tree/master) module is used):
```
export input_path=/nfs/dust/cms/user/karavdia/lwtnn_TEST_tmp/lwtnnExample/KerasDNNModel/
```

The next step(s) depend on type of the network you have.
1) Keras Functional API

2) 
Depending on type of your network, ltwnn can extract json for variables itself.
```
python3 $lwtnn_point/converters/keras2json.py $input_path/architecture.json $input_path/variables.json $input_path/weights.h5 > neural_net.json
```

The step above creates "neural_net.json" file, which contains network description (architecture and weights) 