For the analysis with UHH2 framework, one needs ntuples in UHH2 format. 
Such sample can be produce following just few steps described below. The instruction is written for UHH2:RunII_102X_v1 branch.
 
# 1. Install CMSSW+UHH2+SFrame

Please follow detailed instruction:
https://github.com/UHH2/UHH2/wiki/Installing,-Compiling,-Ntuples-(RunII-2016,17,-18-datasets-in-CMSSW_10_2_X-v1)

It is recommended to fork UHH2 repository first and create copy of RunII_102X_v1 branch in your UHH2 version, instead of using copy of central repository. I.e modify install script:
https://github.com/UHH2/UHH2/blob/RunII_102X_v1/scripts/install.sh#L136
With something like this:
> git clone https://github.com/YOURGITHABNAME/UHH2.git    
                                                                                                                            
> cd UHH2                                            
                                                                                                                           
> git remote add upstreamUHH2 https://github.com/UHH2/UHH2.git    
                                                                                                              
> git fetch upstreamUHH2                                         
                                                                                                               
> git checkout upstreamUHH2/RunII_102X_v1 -b myRunII_102X_v1_production

With such set up any changes you wish to propagate to the main repository, e.g xml files of freshly produced dataset, can be easily done with Pull Request (PR).

# 2. Run local check

After successful compilation, make sure everything is working as expected, following command below:

> cd $UHH2/core/python/

> cmsRun ntuplewriter_mc_2018.py


# 3. Select sample from the list

# 4. Configure crab job

# 5. Create xml file

# 6. Count number of (weighted) events

# 7. Make xml file available for the group
Push xml file to the repository, create PR on github.