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
I recommend to store/copy all files related to network obtained in [Very first setp](https://github.com/UHH2/UHH2/wiki/Keras-Neural-Network-application-in-UHH2-module-with-lwtnn#prepare-trained-network) in one place and set path to it (as example here local installation of [UHH2/lwtnnExample](https://github.com/UHH2/lwtnnExample/tree/master) module is used):
```
export input_path=/nfs/dust/cms/user/karavdia/lwtnn_TEST_tmp/lwtnnExample/KerasDNNModel/
```

The next step(s) depend on type of the network you have.
###  1st case: Keras Functional API
In this case there is handy script, which helps you to prepare json file for variables:
```
python3 $lwtnn_point/converters/kerasfunc2json.py $input_path/architecture.json $input_path/weights.h5 > $input_path/variables.json
```
Now you can use this file to create NN json file, which contains network description (architecture, weights, etc):
```
python3 $lwtnn_point/converters/kerasfunc2json.py $input_path/architecture.json $input_path/weights.h5 $input_path/variables.json > neural_net.json
```
This is main input needed to apply the network in UHH2 module. Copy it in safe place! :)

To test it run
```
$lwtnn_point/bin/lwtnn-test-lightweight-graph neural_net.json
```
A basic regression test is performed with a bunch of random numbers. This test just ensures that lwtnn can in fact read your NN.

### 2nd case: Keras Sequential API
Here you have to prepare json file with variables your self. It's possible to do it in semiautomatic way, by storing variables in *.pkl format and then converting it into json file, as done in this [example](https://github.com/UHH2/lwtnnExample/blob/master/python_scripts/read_input_vars.py). The result should look something like [this](https://github.com/UHH2/lwtnnExample/blob/master/KerasDNNModel/variables.json).

Afterwards run script to prepare NN json file, which contains network description (architecture, weights, etc):
```
python3 $lwtnn_point/converters/keras2json.py $input_path/architecture.json $input_path/variables.json $input_path/weights.h5 > neural_net.json
```
This is main input needed to apply the network in UHH2 module. Copy it in safe place! :)

To test it try
```
$lwtnn_point/bin/lwtnn-test-arbitrary-net neural_net.json
```
A basic regression test is performed with a bunch of random numbers. This test just ensures that lwtnn can in fact read your NN.


# Application in UHH2 module
There is [example module](https://github.com/UHH2/lwtnnExample/), which contains minimal changes needed to apply Keras network in UHH2 module for Keras Sequential API. 

More particular:

## Add lwtnn in BuildFile
https://github.com/UHH2/lwtnnExample/blob/master/BuildFile.xml#L5
## Add it to Makefile
https://github.com/UHH2/lwtnnExample/blob/master/Makefile#L4-L7

## Modification of the module 
Include relevant hearders (note: for Keras Functional API you should use 'LightweightGraph' instead of 'LightweightNeuralNetwork'):

https://github.com/UHH2/lwtnnExample/blob/master/src/LwtnnExampleModule.cxx#L13-L17

Define network and input variables as the module variables:

https://github.com/UHH2/lwtnnExample/blob/master/src/LwtnnExampleModule.cxx#L51-L52

Set up the module constructor:

https://github.com/UHH2/lwtnnExample/blob/master/src/LwtnnExampleModule.cxx#L66-L90

In the 'process' function after updating in_vals with values from the event, get network response:

https://github.com/UHH2/lwtnnExample/blob/master/src/LwtnnExampleModule.cxx#L183-L187

