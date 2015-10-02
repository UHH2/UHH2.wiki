* Run II Ntuples

Please sign up in the table below if you are processing a Run II sample. Enter the full sample name from DAS into the field "Sample name". If you have processed a sample, you should upload an =xml= file to =UHH2/common/datasets/RunII_50ns_v2= with a list of files belonging to this dataset. Please choose a meaningful name for the =xml= file and enter it in the table ("Short name"). Cross sections for most of these processes can be found in [[https://twiki.cern.ch/twiki/bin/view/CMS/StandardModelCrossSectionsat13TeVInclusive][SM]] and [[https://twiki.cern.ch/twiki/bin/viewauth/CMS/B2GMonteCarlo][B2G Signal]].

**** For MC the nickname has to to start with "MC_" otherwise the ntuplewriter thinks its data and no GenParticles are stored 

*Important:* If you want to process 50ns MC samples you have to change the following line in ntuplewriter.py: 

=inputLabel = cms.InputTag('HBHENoiseFilterResultProducer','HBHENoiseFilterResultRun2Loose'), #for 25ns=

to

=inputLabel = cms.InputTag('HBHENoiseFilterResultProducer','HBHENoiseFilterResult'), #for 50ns=

** Signal samples

|Sample name|Person|Short name|Cross section [pb]| Lumi weight [pb^{-1}]|
|-----------+------+----------+-------------+------------|
|/ZprimeToTT_M-500_W-5_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/RunIISpring15DR74-Asympt50ns_MCRUN2_74_V9A-v1/MINIAODSIM| marino | MC_ZprimeToTT_01w_M0500 | | |

** Background samples

|Sample name|Person|Short name|Cross section [pb]| Lumi weight [pb^{-1}]|
|-----------+------+----------+-------------+------------|
|/DYJetsToLL_M-10to50_TuneCUETP8M1_13TeV-amcatnloFXFX-pythia8/RunIISpring15DR74-Asympt50ns_MCRUN2_74_V9A-v1/MINIAODSIM|Mareike|DYJetsToLL_M-10to50.xml|18610|24012027.4|

