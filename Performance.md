# Performance

## Event sizes

 * plain miniAOD: 40-60kB/event, depending on sample and pileup scenario
 * old SFrame ntuple (with all jet constituents): around 10% less than plain miniAOD
 * miniAOD+topjets: around 80kB/event for high-pileup --> adds around 30% to plain miniAOD (main culprit: patJetCA8CHS, so could be trimmed down a little)
 * small version of SFrame ntuple (=without jet constituents): around 5kB/event


## Runtime

 * running ntuplewriter only (on miniAOD+topjets sample), writing the small ntuple: 300 events/sec. This is the "baseline performance" to be expected when running AnalysisModules within CMSSW.
 * running ntuplewriter only, but writing large ntuple: 6 events/sec
 * running on miniAOD and writing both, miniAOD+topjets file AND small ntuple: 2 events/sec (for large ntuple: 1.5 events/s)
 