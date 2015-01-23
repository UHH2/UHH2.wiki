# Ntuple Format

The ROOT ntuple format is the same as for `UHHAnalysis`. However, 13TeV data analysis likely requires changes at some point. To avoid frequent changes of data formats, only few (but larger) changes are desirable, and this page documents the changes currently proposed. The branch `next-ntuple-format` includes those changes.
 * Introduce a class `Tags` which allows to store arbitrary float data to allow easier evolution of the dataformat in the future.
 * Add the `Tags` mechanism to the classes `Jet`, `TopJet`, `Electron`, `Muon`, `Tau`.
 * For electrons, use the `Tags` mechanism to store electron ids as computed by the CMSSW module.
 * For `TopJet` change subjets to have type `vector<Jet>` instead of `vector<Particle>` for saving subjet information (flavor, JEC, area, etc.) consistently.
 * For `TopJet`, remove detailed btagging variables
 * remove `PFParticle` class

Adapt `NtupleWriter` to calculate substructure information in CMSSW instead of using own interface to fastjet. So far, this is done for nsubjettiness and qjet volatility.

## Further proposals
Currently not included are these changes:
 * Consider saving triggers and isRealData as metadata, as these change rarely between events (but: requires metadata writing in CMSSW, which is currently not implemented)
