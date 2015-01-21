# Ntuple Format

The ROOT ntuple format is the same as for `UHHAnalysis`. However, 13TeV data analysis likely requires changes at some point. To avoid frequent changes of data formats, only few (but larger) changes are desirable, and this page documents these changes.

## Proposed changes

Currently proposed changes (i.e. against current master) are:
 * Change the jet data format, adding a new b-tagging discriminator value for the "classical" CSV discriminator value (currently, only CSVIVFV2 and CSVMVA are saved).
 * Change electron (lepton?) format to save other ids, specifically the PHYS14 electron ids directly as booleans / bits in ints.
 * Consider saving triggers and isRealData as metadata, as these change rarely between events (but: requires metadata writing in CMSSW)
