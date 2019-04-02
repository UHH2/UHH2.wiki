There are a number of inescapable shortcomings in the RunII_102X_v* branch. Some have workarounds, some are only specific to certain situations:

## General/affects both data & MC

- DeepCSV, combinedSecondaryVertices, and combinedSecondaryVerticesMVA are only valid on CHS jets - BTV POG don't support PUPPI jets (as of last edit). For all jets we take those values from MiniAOD - these may or may not be sensible or valid. For 2016v2 datasets, we recalculate those values ourselves, since they were not in MiniAOD originally.

- Pileup ID in `Jet` & `TopJet` collections only makes sense for 2016v2 samples. For other years it is not the official one (since it doesn't exist yet)

- Constituents (daughters) of PUPPI jets must first have their PUPPI weight applied before being used in a calculation. This is easily done by: `pfpart.v4() * pfpart.puppiWeight()`. See [ExampleModuleJetConstituents](https://github.com/UHH2/UHH2/blob/RunII_102X_v1/examples/src/ExampleModuleJetConstituents.cxx)

- Compiles under CentOS7 on lxplus, but requires `SCRAM_ARCH=slc7_amd64_gcc700`. Also compiles on the DESY CentOS7 machine, `naf-cms-el7.desy.de`, with same change. **Important**: this machine only has 2 cores and not a lot of RAM, so compile with `make -j2`, not some large number! Otherwise you will get a `c++: internal compiler error: Killed (program cc1plus)` error.

NB CC7 = CentOS7 = CERN term, EL7 = DESY term.

## MC-specific

- In MC `GenInfo::xPDF1/2()` are not stored in 2017,18 MC (this isn't us - they simply are not in the MiniAOD). To recover this, one should run LHAPDF with the correct PDGID (`GenInfo::pdf_id1/2()`), qScale (`GenInfo::qScale()`), and momentum fractions x (`GenInfo::pdf_x1/2()`). You'll have to lookup the original card to see what PDF set was used.

- In all MC, the list of `prunedPrunedGenParticles` is not meaningful for Herwig-based MC, due to how it handles particles' status codes. It should be fine for other generators.

- 2017 MC can have the PU bug. This definitely is a problem for MiniAODv1, and sometimes is a problem for MiniAODv2. See [2017 MC samples with buggy pileup](https://github.com/UHH2/UHH2/wiki/2017-MC-samples-with-buggy-pileup)

## Data-specific

- In Data, the L1min/max trigger prescales are all 1 for 2016v2