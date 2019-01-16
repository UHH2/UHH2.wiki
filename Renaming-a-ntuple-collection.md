# Renaming a ntuple collection

In a CMSSW Ntuple config, you may wish to rename a collection: maybe it has too cumbersome a name, or for some consistency across different inputs/settings. This is possible to do by using an `EDAlias`.

**CAVEAT** you can only use an `EDAlias` in products made in the current `cms.Process`. .e.g you cannot rename the `slimmedJets` in MINIAOD

## How to: old -> new

Example: you use `updateJetCollection()` on the `slimmedJetsPuppi` collection, producing `updatedPatJetsSlimmedJetsPuppi`. You would like to rename this to `newJets`.

### 1. Determine the output collection "friendly" type name

This is **not** just the C++ class name. Use the `EventContentAnalyzer` EDAnalyzer to dump info about collections & their types:

```
process.content = cms.EDAnalyzer("EventContentAnalyzer")
process.path = (... * process.content)
```

When you now run your config, you will see a line like:

```
    45 occurrences of key patJets + "updatedPatJetsSlimmedJetsPuppi" + "" "USER"
```

From this, you can determine that the "friendly class name" is "patJets".

### 2. Add alias

You can then add in the alias. For a simple old->new rename, it has the form:

```
process.<new name> = cms.EDAlias(
    <old name> = cms.VPSet( cms.PSet(type=cms.string(<friendly class name>)) )
)
```

so in our case:

- `<new name>` = newJets
- `<old name>` = updatedPatJetsSlimmedJetsPuppi
- `<friendly class name>` = patJets

so we add:

```
process.newJets = cms.EDAlias(
    updatedPatJetsSlimmedJetsPuppi = cms.VPSet( cms.PSet(type=cms.string("patJets")) )
)
```

You don't need to add it to a Task object.

You can now use `newJets` in your config instead of `updatedPatJetsSlimmedJetsPuppi`.

## More complicated scenarios

You can have more complicated renaming setups: e.g. if you module makes several products; or you want to sum together products from 2 different modules into one collection name. See the Twiki page below for more details.

## References

https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideAboutPythonConfigFile#EDAlias