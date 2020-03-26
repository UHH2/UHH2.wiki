## Background theory

Typically, one wishes to combine MC samples according to (a) their cross sections, (b) some overall total luminosity. In general, for a cross section `xsec` and total integrated luminosity `L`, we have by definition `N` events:

```
N = xsec * L
```

In a given MC sample with `N_gen` events (assume all events have weight = 1 for now), corresponding to a process with cross section `xsec`, to weight it to match a given integrated luminosity `L` we need to apply an overall scale factor `f` to scale the sample from `N_gen` events to `xsec * L`:

```
f = xsec * L / N_gen
```

> Aside:
> - **sample list XML file** refers to the XML file that just lists all the ntuple filenames for a given physics sample
> - **config XML file** refers to the XML file that may include several sample list XML files, as well as which AnalysisModule to run, and any other settings e.g. jet collection, output directory

## How this is done in UHH2/SFrame

1) The number of events in the MC sample is calculated after the ntuples are produced, using [readaMCatNloEntries.py](https://github.com/UHH2/UHH2/blob/RunII_102X_v1/scripts/crab/readaMCatNloEntries.py). This adds a comment to the end of the sample list XML file, e.g.

```
<!-- < NumberEntries="12345.0" Method=fast /> -->
```
This is our `N_gen`.

2) In the google sheet (see branch-specific notes), for each MC sample one has the `Cross-section [pb]`, the `Lumi [pb^-1]`, and `Number of events` columns.

The `Cross-section` column, corresponding to `xsec` in our formula, is found from McM, or GenXSecAnalyzer, or from some theory prediction.

The `Number of events` column is your `N_gen`.

This automatically calculates the `Lumi [pb^-1]` value, as `N_gen/xsec`.

3) In your config XML file, you also have various datasets of the form:

```
        <InputData Lumi="0.02193" NEventsMax="-1" Type="MC" Version="MC_PYTHIA-QCD-Pt15to30" Cacheable="False">
        ...
        <InputTree Name="AnalysisTree"/>
        </InputData>
```

Here, the `Lumi` attribute is exactly the one calculated in the google sheet (i.e. `N_gen / xsec`)

4) In your config XML file, you have the line

```
    <Cycle Name="uhh2::AnalysisModuleRunner" OutputDirectory="./" PostFix="" TargetLumi="35918" >
```

Here, `TargetLumi` is our `L` in the formula above, and is in pb. (35918 is the total 2016 integrated luminosity).


5) In your AnalysisModule, you should run the [`MCLumiWeight `](https://github.com/UHH2/UHH2/blob/RunII_102X_v1/common/src/MCWeight.cxx#L16) module. 

> If you use `CommonModules`, this is already run **automatically**, unless you have also called the `common->disable_mclumiweight()` function.

This will automatically calculate the scale factor `f` and apply it to `event.weight`. This becomes:

```
f = TargetLumi / Lumi
```

## Event-specific generator weights

Some MC samples are generated such that each event doesn't have equal weight 1, but a different weight, that we'll define as `w_i`. This is the case for e.g. NLO samples, or "flat" samples.

These weights should be used when plotting distributions to ensure they become physically sensible.

> e.g. A "flat" QCD sample is generated such that there is an equal probability of producing a jet with pT = 15 GeV or 2 TeV. This is of course not how nature produces jets, and these event weights therefore turn the uniform distribution back into the expected steeply-falling distribution.

The above formulae must be slightly modified to account for these weights.

- `N_gen` is now the sum over event weights, `sum(w_i)`. (You can imagine that previously, all our events trivially had `w_i = 1`). In `readaMCatNloEntries.py`, this is enabled by using `False` as the last option instead of `True`. The sample list XML file will then have 

```
<!-- < NumberEntries="12345.67" Method=weights /> -->
```
at the end: the `weights` indicates that it took these into account.

- There is no longer a single global scale factor `f`, but one per event, `f_i`, where

```
f_i = w_i * xsec * L / sum(w_i)
```

- Note that in SFrame, in each event `event.weight` **already** has this `w_i` applied.

- `MCLumiWeight` then applies the `xsec * L / sum(w_i)` part as before.

## Complications

As shown earlier, the `Lumi` value you use in your config XML file is used as `1/Lumi`. This has an important consequence:

❗️❗️ **VERY IMPORTANT** ❗️❗️

> Combining extension or backup samples MUST be done in the same `<InputData>` block. The `Lumi` is the **combined** event counts from those samples.

e.g. we have a `QCD-Pt600to800` sample list XML, and a separate `QCD-Pt600to800-BACKUP` sample list XML. These correspond to the same phase space and same processes. We'd like to use both in our analysis, to use as much stats as possible. 

You **MUST** set it like this in your config XML:

```
<InputData Lumi="175103.8656" NEventsMax="-1" Type="MC" Version="QCD-Pt600to800_all_2016v3" Cacheable="False">
&QCD-Pt600to800;
&QCD-Pt600to800-BACKUP;
<InputTree Name="AnalysisTree"/>
</InputData>
```

where the `Lumi` value is calculated as `( N(in QCD-Pt600to800) + N(in QCD-Pt600to800-BACKUP) ) / xsec`.

If you put them into separate `<InputData>` entries and then sum afterwards, you are essentially assuming 2 separate contributions to the same phase space. This will give you the wrong distribution.