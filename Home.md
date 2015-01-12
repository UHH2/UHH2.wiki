# UHH2 Analysis Framework

The UHH2 analysis framework is the successor of the [UHHAnalysis Framework](https://github.com/UHHAnalysis/), meant to be used for 13 TeV data with CMSSW7X. Like UHHAnalysis, it also uses SFrame to process data locally; however, it is not as tightly coupled to SFrame and in fact also allows to run the same code within CMSSW directly.

Note that currently, the new `UHH2` framework uses the exact same ntuple format as `UHHAnalysis`. This might change in the future, though, and proposals on how to change the format are collected [[here|NtupleFormat]].

For installing and compiling, see [[Installation|Install]].

To get a first overview of the structure of `UHH2`, read [[Code Overview|Code Overview]]. This page also explains how to start a new analysis. Some more specific documentation is on the [[Event Class|Event Class]] and the [[Metadata|Metadata]] pages.

See the [[Running|Running]] page for a step-by-step introduction how to actually run over data; it will use the example code. Here is a [[List of PHYS14 Ntuples]]. Some considerations of how to realize the data workflow for an analysis are discussed in [[Event Workflow]].

How to contribute code to the `UHH2/UHH2` repository is described in [[Committinng Code]]. Please stick to the [[Code Conventions]] for new code.

Finally, a separate page discusses [[Performance|Performance]] -- both in terms of data size and runtime -- which can help estimating the time required for certain workflows.
