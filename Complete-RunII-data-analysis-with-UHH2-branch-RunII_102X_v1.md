Analysis of 2016/2017/2018 data and MC produced with various CMSSW versions (8_0_X, 9_4_X and 10_2_X) is possible with just one CMSSW version (10_2_X). We take advantage of it and launch processing of RunII data in UHH2 format in one branch, RunII_102X_v1, for consistency and more smooth analysis of RunII dataset.

Updates in the ntuples can be found here in [Object/collection updates for 10_2_X](https://github.com/UHH2/UHH2/issues/1055), 
with a summary set of slides [here](https://indico.desy.de/indico/event/22578/contribution/0/material/slides/0.pdf) 

Samples for processing are collected in this [spreadsheet](https://docs.google.com/spreadsheets/d/19LSGDYDcXwhwowhub_-dIHpalkSmkYABOnRDSRnj38U/edit#gid=0)


Here we list changes should be done on analysis level:

**GENERAL**

* Make use of year tag to implement 2016/2017/2018 specific parts

Tag is stored per event and not visible in constructor of classes. One can add year in "Version" parameter of xml file, which is accessible via context (uhh2::Context ctx) as "dataset_version". 
Example:
`bool is2017 = (ctx.get("dataset_version").find("2017") != std::string::npos);`


**JETS** (not substructure)
* Update JEC, make sure the most up to date JEC is used for 2016/2017/2018 and all are different

  * 2016 recommendation: Summer16_03Feb2017_V11
  * 2017 recommendation: Fall17_17Nov2017_V32
  * 2018 recommendation: Autumn18_V4

* Update JetID working point. Note that working points for CHS and PUPPI are different according to [JetMET recommendation](https://twiki.cern.ch/twiki/bin/viewauth/CMS/JetID#Recommendations_for_13_TeV_data)

These are implemented as WP_LOOSE_CHS, WP_TIGHT_CHS, WP_LOOSE_PUPPI, WP_TIGHT_PUPPI, WP_TIGHT_LEPVETO. The switch between years is done automatically during event processing.

**TOP JETS**

(may be helpful: https://github.com/UHH2/UHH2/wiki/(Top)-Jet-collections-in-Ntuples)


**GEN JETS**


**GEN TOP JETS**


**MET**
* Make sure all MET filters from [JetMET recommendation](https://twiki.cern.ch/twiki/bin/view/CMS/MissingETOptionalFiltersRun2#Analysis_Recommendations_for_ana) are applied
* Note that flag for "ECAL bad calibration filter update" as recommended in Dec.18 is stored in out ntuples as separate variables. One can access it via EcalBadCalibSelection:
` metfilters_selection->add<EcalBadCalibSelection>("EcalBadCalibSelection");`
* ✅ MET filters in `CommonModules` has been updated for the various years

**MUONS**

**ELECTRONS**
* Might be useful: [EGamma summary talk at CMS week Dec18](https://indico.cern.ch/event/777545/contributions/3234587/attachments/1766655/2868714/micheli_EG_cmsweek_20181206_4.pdf)
* Make sure 2016 uses Summer16 and 2017 uses Fall17 electronID
* Note: cutBasedElectronID without isolation is not checked!


**TRIGGER**

* Add in year-specific MET filters (like extra EE one for 2017)
* Add UHH2 module to do L1Prefiring weights a la the main recipe so we can reapply them if necessary (only if we store photons. unlikely weights will change)


**GEN PARTICLES**


**HOTVR/XCONE (RECO and GEN) JETS**

**TAUS**
* Taus are removed, clean your config files. If you want/plan to use them, speak up asap
 
**PF CANDIDATES**

**GEN/EVENT INFO**

**PHOTONS**


**PAG recommendation pages for reference:**

- https://twiki.cern.ch/twiki/bin/viewauth/CMS/ExoObjectRecommendationsRun2
- https://twiki.cern.ch/twiki/bin/view/CMS/SUSRecommendationsRun2Legacy
