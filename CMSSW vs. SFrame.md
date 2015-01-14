While the goal of the `UHH2` framework is to be able to run the same code (the same `AnalysisModule`) both within SFrame and within CMSSW, some restrictions exist.

# Event content

The available event content is different:
 * jet constituent information is only available when running in CMSSW, in order to save space for the SFrame ntuple format
 * A SFrame ntuple output file (e.g. selected events) can be created by both CMSSW and SFrame; in both cases only events for which the top-level `AnalysisModule::process` method returns `true` are saved in the output file. In both cases, it is possible for an `AnalysisModule` to define additional event output via `Context::declare_event_output`.
 * For CMSSW, it is also possible to write a CMSSW output file (in addition or instead of saving the SFrame ntuple). However, only CMSSW-level content can be saved (such as miniAOD products), i.e. and no additional event data created by `AnalysisModules` is saved.
   
This suggests the following workflow: In a first step, run CMSSW to run all special clustering algorithms and write a CMSSW output (an 'extended miniAOD' with some additional jet collections). The same cmsRun job also produces SFrame ntuples. In a second step, analyses can either run standalone SFrame on the ntuples or (if they study new top taggers) run CMSSW on miniAOD directly and run the top-taggers (assumed to be CMSSW modules) before running the NtupleWriter.

An implementation of the first step is available as grid-control configuration in `scripts/gc-conf`.

# Event weight

The event weight (stored in `Event::weight`) is handled differently per default: If running via SFrame, the event weight as calculated by SFrame is set per default (by `AnalysisModuleRunner`). This default can be changed by setting "use_sframe_weight" to "false" in the configuration; this will set the event weight to 1.0. To perform the lumi reweighting, one can use the module `MCLumiWeight` (see `common/src/MCWeight.cxx`), which is also run as part of `CommonModules`. `MCLumiWeight` uses the ratio of "dataset_lumi" and "target_lumi" from the configuration to set the weight. These configuration settings are automatically set to the according values from the SFrame xml file, such that running `MCLumiWeight` works "out-of-the-box" after setting "use_sframe_weight" to "false" (as a precaution, `MCLumiWeight` will not change the weight, unless "use_sframe_weight" is set to "false" explicitly).

To use event weights in CMSSW, you can use `MCLumiWeight`. However, the settings "use_sframe_weight", "target_lumi", and "dataset_lumi" have to be set explicitly in the CMSSW configuration.


