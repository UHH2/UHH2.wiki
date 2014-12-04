## Event I/O, workflow

`AnalysisModules` can run in both CMSSW and standalone SFrame, but some important restrictions exist
concerning the event content:
 * jet constituent information is only available when running in CMSSW, in order to save space for the SFrame ntuple format
 * A SFrame ntuple output file (e.g. selected events) can be created by both CMSSW and SFrame; in both cases only events for which the top-level `AnalysisModule::process` method returns `true` are saved in the output file. In both cases, it is possible for an `AnalysisModule` to define additional event output via `Context::declare_event_output`.
 * For CMSSW, it is also possible to write a CMSSW output file (in addition or instead of saving the SFrame ntuple). However, only CMSSW-level content can be saved (such as miniAOD products), i.e. and no additional event data created by `AnalysisModules` is saved.
   
This suggests the following workflow: In a first step, run CMSSW to run all special clustering algorithms and write a CMSSW output (an 'extended miniAOD' with some additional jet collections). The same cmsRun job also produces SFrame ntuples. In a second step, analyses can either run standalone SFrame on the ntuples or (if they study new top taggers)
run within CMSSW on miniAOD directly, which would typically mean to run some additional CMSSW modules before running the NtupleWriter.

An implementation of the first step is available as grid-control configuration in `scripts/gc-conf`.
