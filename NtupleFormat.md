# Ntuple Format

The ROOT ntuple format is the same as for `UHHAnalysis`. However, 13TeV data analysis likely requires changes at some point. To avoid frequent changes of data formats, only few (but larger) changes are desirable, and this page documents these changes.

## Proposed changes

Currently proposed changes (i.e. against current master) are:
 * Change the jet data format, adding a new b-tagging discriminator value for the "classical" CSV discriminator value (currently, only CSVIVFV2 and CSVMVA are saved).
 * Change electron (lepton?) format to save other ids, specifically the PHYS14 electron ids directly as booleans / bits in ints.
 * For topjets could change subjets to have type `vector<Jet>` instead of `vector<Particle>` for saving subjet information (flavor, JEC, area, etc.) consistently.
 * For topjets, remove detailed btagging variables, given that detailed tagging studies directly use miniaod
 * For topjets, allow saving arbitrarily many additional floats without changing the data format (useful to store variables for not-yet-invented taggers). Could e.g. store `map<int, float>` (or `vector<pair<int, float>>` which is probably better performance-wise) where the key is an enum value which can be extended later. (Alternatively, can save `vector<float>` and use metadata to make mapping between indices and actual content).
 * Consider saving triggers and isRealData as metadata, as these change rarely between events (but: requires metadata writing in CMSSW, which is currently not implemented)
