# (Top) Jet Collections in UHH2 Ntuples

This guide is designed to explain how we do our jet clustering, grooming, PAT-ifying, etc, since it is non-trivial.

In our ntuples, we have a variety of use cases:

- plain, ungroomed jets (e.g. `AK4 PUPPI`)
- groomed jets (typically Soft Drop)
- substructure variables (e.g. tau_i), both on ungroomed jets & groomed jets
- other jet variables (e.g. pileup ID, flavour)
- specialised jet clustering algorithms (e.g. HOTVR, XCone)

Note that because we often want the groomed and ungroomed quantities of a given jet, there is an additional requirement of matching the groomed and ungroomed jets, and combining their quantities together.

So this guide will go through

- jet clustering
- jet grooming
- PAT-ification (turning `reco::PFJet` into `pat::Jet` + embedding extra info)
- other jet variables
- handing of matching groomed + ungroomed jets

## Jet clustering

For "normal" clustering algorithms (e.g. anti-kT, Cambridge--Aachen), we use the standard `FastjetJetProducer` EDProducer in CMSSW. This can make both reco jets (using reconstructed objects), and genjets (using generator particles). Typically this looks like e.g. `process.ak8CHSJets`:

```
cms.EDProducer("FastjetJetProducer",
    Active_Area_Repeats = cms.int32(1),
    GhostArea = cms.double(0.01),
    Ghost_EtaMax = cms.double(5.0),
    Rho_EtaMax = cms.double(4.4),
    doAreaDiskApprox = cms.bool(False),
    doAreaFastjet = cms.bool(True),
    doPUOffsetCorr = cms.bool(False),
    doPVCorrection = cms.bool(False),
    doRhoFastjet = cms.bool(False),
    inputEMin = cms.double(0.0),
    inputEtMin = cms.double(0.0),
    jetAlgorithm = cms.string('AntiKt'),
    jetPtMin = cms.double(10.0),
    jetType = cms.string('PFJet'),
    maxBadEcalCells = cms.uint32(9999999),
    maxBadHcalCells = cms.uint32(9999999),
    maxProblematicEcalCells = cms.uint32(9999999),
    maxProblematicHcalCells = cms.uint32(9999999),
    maxRecoveredEcalCells = cms.uint32(9999999),
    maxRecoveredHcalCells = cms.uint32(9999999),
    minSeed = cms.uint32(14327),
    rParam = cms.double(0.8),
    src = cms.InputTag("chs"),
    srcPVs = cms.InputTag("offlineSlimmedPrimaryVertices"),
    useDeterministicSeed = cms.bool(True),
    voronoiRfact = cms.double(-0.9)
)
```
CMSSW already has a lot of these pre-defined, so often we import, clone & modify them for ourselves (e.g. `process.ak8PuppiJets`)

The most important parameters are:
 
- `jetAlgorithm`: e.g. `AntiKt` or `CambridgeAachen` 
- `jetType`: for a jet clustered on reconstructed objects (PF, CHS, PUPPI) this should be `PFJet`; for gen jets this should be `GenJet`
- `jetPtMin`: minimum pT of clustered jets
- `rParam`: e.g. 0.4 for AK4, 0.8 for AK8, 1.5 for CA15
- `src`: input collection of objects to be clustered, e.g. `packedPFCandidates`, `chs`, `puppi`, `packedGenParticlesForJetsNoNu` (for genjets)
- `doAreaFastjet`: if you want the jet area for L1FastJet jet energy corrections, however may be slower.

For a standard ungroomed configuration like the above, `FastjetJetProducer` produces a collection of `reco::PFJet` objects.

### HOTVR, XCone

For HOTVR & XCone, which are less "standard", we have our own EDProducers. See `HOTVRProducer`, `GenHOTVRProducer`, `XConeProducer`, and `GenXConeProducer` producers in `core/plugins` These call upon fastjet contribs. Whilst XCone is a standard fj contrib, HOTVR is not, and it is for this reason we must install it ourselves, which necessitates installing fastjet contrib & fastjet ourselves. (TODO: can we skip installing fastjet now we are in parity with the official CMSSW one?) Ideally, HOTVR becomes part of fj-contrib, and CMSSW uses it.

Note that these producers a bit hacky - we directly make `pat::Jet` collections, and don't store any extra info e.g. flavour.

## Jet grooming

Often, one wants to apply soft drop or some other form of grooming to the jet. For the "standard" jet algorithms (e.g. anti-kT, CA), this can easily be done in the `FastjetJetProducer` module.

Note that there are 2 ways of producing groomed jet collections. Either just a standalone set of groomed jets, or a more complex set of "compound" jets, producing both the groomed jets & their subjets.

### Just the groomed jets

First we consider just making groomed jets themselves, producing a `reco::PFJet` collection:

e.g. `process.ak8CHSJetsSoftDropforsub`

```
cms.EDProducer("FastjetJetProducer",
    Active_Area_Repeats = cms.int32(1),
    GhostArea = cms.double(0.01),
    Ghost_EtaMax = cms.double(5.0),
    R0 = cms.double(0.8),
    Rho_EtaMax = cms.double(4.4),
    beta = cms.double(0.0),
    doAreaDiskApprox = cms.bool(False),
    doAreaFastjet = cms.bool(True),
    doPUOffsetCorr = cms.bool(False),
    doPVCorrection = cms.bool(False),
    doRhoFastjet = cms.bool(False),
    inputEMin = cms.double(0.0),
    inputEtMin = cms.double(0.0),
    jetAlgorithm = cms.string('AntiKt'),
    jetPtMin = cms.double(150.0),
    jetType = cms.string('PFJet'),
    maxBadEcalCells = cms.uint32(9999999),
    maxBadHcalCells = cms.uint32(9999999),
    maxProblematicEcalCells = cms.uint32(9999999),
    maxProblematicHcalCells = cms.uint32(9999999),
    maxRecoveredEcalCells = cms.uint32(9999999),
    maxRecoveredHcalCells = cms.uint32(9999999),
    minSeed = cms.uint32(14327),
    rParam = cms.double(0.8),
    src = cms.InputTag("chs"),
    srcPVs = cms.InputTag("offlineSlimmedPrimaryVertices"),
    useDeterministicSeed = cms.bool(True),
    useExplicitGhosts = cms.bool(True),
    useSoftDrop = cms.bool(True),
    voronoiRfact = cms.double(-0.9),
    zcut = cms.double(0.1)
)
```

The new important params are:

- `useSoftDrop`: set to True to apply softdrop
- `zcut`, `beta`: Soft Drop params.

This is useful when you want to calculate quantities on the groomed jet itself.

### Groomed jets + their subjets

However, often you want access to the subjets from the softdrop procedure or similar. We do this by adding 2 extra params to the `FastjetJetProducer`.

e.g. for `process.ak8CHSJetsSoftDrop`:

```
cms.EDProducer("FastjetJetProducer",
    Active_Area_Repeats = cms.int32(1),
    GhostArea = cms.double(0.01),
    Ghost_EtaMax = cms.double(5.0),
    R0 = cms.double(0.8),
    Rho_EtaMax = cms.double(4.4),
    beta = cms.double(0.0),
    doAreaDiskApprox = cms.bool(False),
    doAreaFastjet = cms.bool(True),
    doPUOffsetCorr = cms.bool(False),
    doPVCorrection = cms.bool(False),
    doRhoFastjet = cms.bool(False),
    inputEMin = cms.double(0.0),
    inputEtMin = cms.double(0.0),
    jetAlgorithm = cms.string('AntiKt'),
    jetCollInstanceName = cms.string('SubJets'),
    jetPtMin = cms.double(150.0),
    jetType = cms.string('PFJet'),
    maxBadEcalCells = cms.uint32(9999999),
    maxBadHcalCells = cms.uint32(9999999),
    maxProblematicEcalCells = cms.uint32(9999999),
    maxProblematicHcalCells = cms.uint32(9999999),
    maxRecoveredEcalCells = cms.uint32(9999999),
    maxRecoveredHcalCells = cms.uint32(9999999),
    minSeed = cms.uint32(14327),
    rParam = cms.double(0.8),
    src = cms.InputTag("chs"),
    srcPVs = cms.InputTag("offlineSlimmedPrimaryVertices"),
    useDeterministicSeed = cms.bool(True),
    useExplicitGhosts = cms.bool(True),
    useSoftDrop = cms.bool(True),
    voronoiRfact = cms.double(-0.9),
    writeCompound = cms.bool(True),
    zcut = cms.double(0.1)
)
```

In addition to the previous `useSoftDrop`, `beta`, and `zcut` params, we now also set:

- `writeCompound` to `True`, this ensures the subjets are output as a separate collection
- `jetCollInstanceName` determines the name of the subjet collection

This produces the following jet collections:

- a `reco::BasicJet` collection of the groomed jets, accessed via e.g. `cms.InputTag("ak8CHSJetsSoftDrop", "")`. **This is always a `BasicJetCollection` irrespective of what you put in `jetType`**
- a `reco::PFJet` collection of the subjets, accessed via e.g. `cms.InputTag("ak8CHSJetsSoftDrop", "SubJets")` (type taken from `jetType`)

You might ask, why do both of these? I can't remember why, I think there is some issue using `reco::BasicJet`s later on.

## PAT-ifying jets

Jet collections are currently `reco::PFJet` collections, which carry no extra info about the jet. "PAT-ifying", i.e. turning them into `pat::Jet` collections, can add in extra variables, userFloats, etc.

This is done with the `addJetCollection()` function from JetToolbox, e.g. `patJetsAk8CHSJets`:

```
addJetCollection(process,
                 labelName="ak8CHSJets",
                 jetSource=cms.InputTag("ak8CHSJets"),
                 algo="ak",
                 rParam=0.8,
                 jetCorrections=("AK8PFchs",
                                 cms.vstring(['L1FastJet', 'L2Relative', 'L3Absolute']), 
                                 'None'),
                 genJetCollection=cms.InputTag("ak8GenJets"),
                 getJetMCFlavour=True,
                 pfCandidates=cms.InputTag('packedPFCandidates'),
                 pvSource=cms.InputTag('offlineSlimmedPrimaryVertices'),
                 svSource=cms.InputTag('slimmedSecondaryVertices'),
                 muSource=cms.InputTag('slimmedMuons'),
                 elSource=cms.InputTag('slimmedElectrons'),
                 btagInfos=[
                      'pfImpactParameterTagInfos',
                      'pfSecondaryVertexTagInfos',
                      'pfInclusiveSecondaryVertexFinderTagInfos',
                      'softPFMuonsTagInfos',
                      'softPFElectronsTagInfos'
                 ],
                 btagDiscriminators=[
                     'pfJetProbabilityBJetTags',
                     'pfJetBProbabilityBJetTags',
                     'pfSimpleSecondaryVertexHighEffBJetTags',
                     'pfCombinedInclusiveSecondaryVertexV2BJetTags',
                     'pfCombinedMVAV2BJetTags',
                     'pfDeepCSVJetTags:probb',
                     'pfDeepCSVJetTags:probbb',
                     'pfBoostedDoubleSecondaryVertexAK8BJetTags',
                     'pfBoostedDoubleSecondaryVertexCA15BJetTags'
                 ]
                 )
```

This is an example for an ungroomed jet collection in MC, turning `ak8CHSJets` into `patJetsAk8CHSJets`. It will automatically add the module `patJetsAk8CHSJets` (a `PATJetProducer` EDProducer), and all the necessary Jet Energy Corrector modules, b tagging modules, etc. To see the full settings for the PAT-ifying, one should inspect the module, since not all settings can be set through the `addJetCollection()` function.

## Adding other variables

This is done in a few different ways.

e.g. `process.NjettinessAk8SoftDropCHS`:

```
process.NjettinessAk8SoftDropCHS = Njettiness.clone(
    src=cms.InputTag("ak8CHSJetsSoftDropforsub"),
    Njets=cms.vuint32(1, 2, 3, 4),          # compute 1-, 2-, 3-, 4- subjettiness
    # variables for measure definition :
    measureDefinition=cms.uint32(0),  # CMS default is normalized measure
    beta=cms.double(1.0),              # CMS default is 1
    R0=cms.double(0.8),                  # CMS default is jet cone size
    Rcutoff=cms.double(999.0),       # not used by default
    # variables for axes
    # definition :
    axesDefinition=cms.uint32(6),    # CMS default is 1-pass KT axes
    # not used by default
    nPass=cms.int32(999),
    # not used by default
    akAxesR0=cms.double(999.0)
)
```

This is then added manually in `NtupleWriterJets` via `njettiness_groomed_source`. Internally, DeltaR matching is performed to find to closest Jet, and then assign it the relevant values.
This is the same method used for all tau_i, ECFs, both groomed & ungroomed The matching is done against the jet collection specified in `substructure_variables_source` and `substructure_groomed_variables_source` (for ungroomed & groomed, respectively).

For other variables, the `userFloat` mechanism is used. 
For jet collections that are already `pat::Jet`s, once can use the `updateJetCollection()` function, similar to `addJetCollection()`, to add in extra values. e.g.

```
updateJetCollection(
            process,
            labelName = "SlimmedJetsPuppi",
            jetSource = cms.InputTag("slimmedJetsPuppi"),
        )

getattr(process, "updatedPatJetsSlimmedJetsPuppi").userData.userFloats.src = [
            'puppiMultiplicitySlimmedJetsPuppi:puppiMultiplicity'
            'puppiMultiplicitySlimmedJetsPuppi:neutralPuppiMultiplicity',
            'puppiMultiplicitySlimmedJetsPuppi:neutralHadronPuppiMultiplicity',
            'puppiMultiplicitySlimmedJetsPuppi:photonPuppiMultiplicity',
            'puppiMultiplicitySlimmedJetsPuppi:HFHadronPuppiMultiplicity',
            'puppiMultiplicitySlimmedJetsPuppi:HFEMPuppiMultiplicity'
        ]
```

Here, `puppiMultiplicitySlimmedJetsPuppi` is an example `PATPuppiJetSpecificProducer` EDProducer, that produces ValueMap of puppi multiplicities  for `slimmedJetsPuppi`. 

`updateJetCollection()` adds a `PATJetUpdater` named `updatedPatJetsSlimmedJetsPuppi`, and we then add in our own `userFloats` from the ValueMap.

(In future it would be good to converge to only one method...)

## Packing groomed jets + their subjets

We have both groomed jets, and their subjets jets. To combine the two, we use a `BoostedJetMerger` EDProducer, e.g. `process.patJetsAk8CHSJetsSoftDropPacked`:

```
cms.EDProducer("BoostedJetMerger",
    jetSrc = cms.InputTag("patJetsAk8CHSJetsSoftDrop"),
    subjetSrc = cms.InputTag("patJetsAk8CHSJetsSoftDropSubjets")
)
```

which takes a source collection of `pat::Jet`s (`patJetsAk8CHSJetsSoftDrop`), and a collection of subjet `pat::Jet`s (`patJetsAk8CHSJetsSoftDropSubjets`). Note that the latter has been setup with:

```
addJetCollection(...
	jetSource=cms.InputTag(patJetsAk8CHSJetsSoftDrop, 'SubJets'),
	...	
)
```

## Groomed + Ungroomed jet matching

To do this, we use a `JetSubstructurePacker` EDProducer.

e.g. `process.packedPatJetsAk8CHSJets`:

```
cms.EDProducer("JetSubstructurePacker",
    algoLabels = cms.vstring('SoftDropCHS'),
    algoTags = cms.VInputTag(cms.InputTag("patJetsAk8CHSJetsSoftDropPacked")),
    distMax = cms.double(0.8),
    fixDaughters = cms.bool(False),
    jetSrc = cms.InputTag("patJetsAk8CHSJets")
)
```

This uses the ungroomed jets `patJetsAk8CHSJets`, and packs in the **subjets** from the `patJetsAk8CHSJetsSoftDropPacked` collection. They are stored under the `algoLabels` label e.g. if you want to access them for the above collection you must call `pat::Jet::subjets("SoftDropCHS")`.

The module does matching based on closest by DeltaR, within a distance of `distMax`.

## Bringing it all together

In the UHH2 code, we use the `add_fatjets_subjets()` function, which takes in ungroomed and groomed jet collections (from `FastjetJetProducer`s) to automatically add:

- genjets (for ungroomed & ungroomed)
- pat-ify fat jets (for ungroomed & groomed)
- pat-ify subjets
- merged fatjet+subjet collection (using a `BoostedJetMerger`)

It also does thing like setup b tagging, etc.

Then in the NtupleWriter, we setup a TopJet like:

```
cms.PSet(
    topjet_source=cms.string("packedPatJetsAk8CHSJets"),  # store ungroomed vars
    subjet_source=cms.string("SoftDropCHS"),
    do_subjet_taginfo=cms.bool(True),
    higgstag_source=cms.string("patJetsAk8CHSJets"),
    higgstag_name=cms.string("pfBoostedDoubleSecondaryVertexAK8BJetTags"),
    higgstaginfo_source=cms.string("pfBoostedDoubleSVTagInfos"),
    njettiness_source=cms.string("NjettinessAk8CHS"),
    substructure_variables_source=cms.string("ak8CHSJets"),
    njettiness_groomed_source=cms.string("NjettinessAk8SoftDropCHS"),
    substructure_groomed_variables_source=cms.string("ak8CHSJetsSoftDropforsub"),
    prunedmass_source=cms.string("patJetsAk8CHSJetsPrunedPacked"),
    softdropmass_source=cms.string("patJetsAk8CHSJetsSoftDropPacked"),
    ecf_beta1_source=cms.string("ECFNbeta1Ak8SoftDropCHS"),
    ecf_beta2_source=cms.string("ECFNbeta2Ak8SoftDropCHS")
),
```

**TODO** update this with comments

## Diagram

Because this is all complicated, here is a diagram/cheatsheet to remind how these modules fit into place:

![jetdiagram 001](https://user-images.githubusercontent.com/3728382/50839630-02214100-1361-11e9-8251-1af1d4e67b32.jpeg)

(needs some clarification)

## Helpful sw links

- `FastjetJetProducer` plugin: [https://github.com/cms-sw/cmssw/blob/CMSSW\_10\_2\_6/RecoJets/JetProducers/plugins/FastjetJetProducer.cc](https://github.com/cms-sw/cmssw/blob/CMSSW_10_2_6/RecoJets/JetProducers/plugins/FastjetJetProducer.cc)
- But really, all the interesting stuff is in `VirtualJetProducer` class: [https://github.com/cms-sw/cmssw/blob/CMSSW\_10\_2\_6/RecoJets/JetProducers/plugins/VirtualJetProducer.cc](https://github.com/cms-sw/cmssw/blob/CMSSW_10_2_6/RecoJets/JetProducers/plugins/VirtualJetProducer.cc)
