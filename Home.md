# UHH2 Analysis Framework 

The UHH2 analysis framework is the successor of the [UHHAnalysis Framework](https://github.com/UHHAnalysis/), meant to be used for 13 TeV data with CMSSW7X. Like UHHAnalysis, it also uses SFrame to process data locally; however, it is not as tightly coupled to SFrame and in fact also allows to run the same code within CMSSW directly.

The current `master` branch of the `UHH2` framework includes the latest developments. Stable branches exist for the production of ntuples from various versions of `MiniAOD` samples. The ntuple format is documented on the page [[NtupleFormat]]. The [[NtupleFormat]] page also contains a list of known limitations/issues of the ntuple data contents. 

In the menu on the right you can find wiki pages for installation/compiling and ntuple production summaries for various tags. Currently available tags are:

`next-ntuple-format`: based on Phys14 MiniAOD

`RunII_25ns_v1`: based on MiniAODv1 in CMSSW_74X

`RunII_25ns_v2`: based on MiniAODv2 in CMSSW_74X

`RunII_50ns`: based on MiniAODv1 in CMSSW_74X (only for 50ns bunch crossing runs)

`RunII_76X_v1`: based on MiniAODv2 in CMSSW_76X

`RunII_80X_v1`: based on MiniAODv1 in CMSSW_80X

`RunII_80X_v2`: based on MiniAODv2 in CMSSW_80X

`RunII_80X_v3`: based on MiniAODv2, Moriond17 re-reco, in CMSSW_80X

`RunII_80X_v4`: **FIXME** based on MiniAODv2, Moriond17 re-reco, in CMSSW_80X. JEC specific branch?

`RunII_80X_v5`: **FIXME** based on MiniAODv2, Moriond17 re-reco, in CMSSW_80X. Adds in HOTVR & XCone with CHS & PUPPI, move to ungroomed AK8 TopJets.

`RunII_94X_v1`: for 2017 MiniAODv1 in 94X.

`RunII_94X_v2`: like 94X_v1, but adds in L1 trigger objects for prefiring studies

`RunII_94X_v3`: for 2017 MiniAODv2. Update MET recipe for EE2017 fix, and V2 of Electron IDs.

`RunII_101_v1`: for 2018 data, Runs A-C, taken with CMSSW_10_1_X. **IN PROGRESS**

`RunII_102X_v1`: first attempt at "legacy" release that can handle 201[6|7|8] data & MC, with all their relevant conditions, IDs, etc

To get a first overview of the structure of `UHH2`, read [[Code Overview|Code Overview]]. This page also explains how to start a new analysis. Some more specific documentation is on the [[Event Class|Event Class]] and the [[Metadata|Metadata]] pages.

See the [[Running|Running]] page for a step-by-step introduction how to actually run over data; it will use the example code.

One of the goals of `UHH2` was to be able to run the same code on standalone ntuples and within CMSSW. While this goal was achieved, some limitations and differences exist, see [[CMSSW vs. SFrame]].

How to contribute code to the `UHH2/UHH2` repository is described in [[Committing Code]]. Please stick to the [[Code Conventions]] for new code.

Finally, a separate page discusses [[Performance|Performance]] -- both in terms of data size and runtime -- which can help estimating the time required for certain workflows.

# News

Latest notable changes, in reverse time order:
 * (2015-03-25,  `next-ntuple-format` only): Implemented HiggsTag class, to be used as TopJetId (e.g. in an NTopJetSelection).
 * (2015-03-25,  `next-ntuple-format` only): Modified NJetSelection and NTopJetSelection so that one can also run on a different collection by passing a handle to that function in the constructor of the object.
 * (2015-02-24, `next-ntuple-format` only): add script which creates dataset `xml` files from the grid-control configuration files. Note that this requires the latest grid-control version.
 * Greatly simplified metadata handling. Metadata is now sample-wide data (as opposed to data being valid for arbitrary event ranges). Also, metadata are now key/value pairs (both strings), not arbitrary (ROOT-serializable) value types as before. See [[Metadata|Metadata]] for details.
 * Added test (in `common/test`) for jet-lepton cleaning logic, which prints out a lot of details for suspicious events (=events in which after jet-lepton cleaning small DR appear although lepton is isolated)
 * Added more electron ids for PHYS14, also without the isolation cut, to study the impact of the isolation requirement.
 * (2015-02-18, on branch `next-ntuple-format`): Fixed bug in writing muon information for calculating dz. This entailed a change inthe Muon data format, so this is a dataformat breaking change! Also, took the opportunity to cleanup the jet container from some unused/obscure members.
 * Added `PrimaryVertexCleaner` to clean list of primary vertices, also introducing PrimaryVertexId in the process.
 * Added the "additionalBranches" option to the xml file to setup additional branches; see [[Event Class#access-via-genericevent]] for details. During this change, a few methods for `GenericEvent` have been made non-public. In particular, please use `Event::is_valid` to check whether data for a handle is available; do not use the (now non-public) `Event::get_state`.
 * Added `drmin_ptrel` function to `common/Utils.h` to calculate simultaneously DeltaR_min / ptrel w.r.t. the next jet as used in the 2D cut
 * Added `HTLepCalculator` module to calculate HTlep and store it as double in the event
 * Added NGenParticleCalculator which counts gen-level particles of certain pdgid (optionally only those with certain parent pdgid). Useful to make gen-level selections in particular for selecting according to certain decays
 * Modified AndSelection to also store Selection objects via a shared_ptr (so far: only in-place construction)
 * Added MuonId cutting on isolation

Note that this list does not include all commits; in particular, no commits fixing minor bugs or commits only adding dataset xml files are listed. To really get all changes, refer to the git commit history, e.g. via `git log --oneline --decorate`.
