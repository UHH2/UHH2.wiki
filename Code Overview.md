# Important classes

The central classes in UHH2 are:
 * `Event`: The event container. Roughly corresponds to `UHHAnalysis`' `BaseCycleContainer`
 * `AnalysisModule`: Abstract base class for new modules which are called for each event. Cf. `UHHAnalysis`' AnalysisCycle
 * `Context`: passed to `AnalysisModule`; used to access configuration, create output histograms, setup input/output event data. There is no direct corresponding class in `UHHAnalysis`; it corresponds to calling method of `AnalysisCycle` or SFrame methods. (Note that it is this desgin choice to use a separate object instead of base classes which allows to run the same code within SFrame and within CMSSW unchanged.)

These classes are defined in `core/include/Event.hpp` and `core/include/analysismodule.hpp`. The details for these classes are documented in the header; here, only the "big picture" will be discussed.

Apart from the central classes just discussed, some helper classes exist to help with certain common tasks:
 * `Hists`: This is an abstract base class for filling histograms. Derived classes have to implement a `fill` method and have access to a `book` method. All histograms booked by an instance of `Hists` will be created in the same directory in the output file.
 * `Selection`: This is a base class for event selection. The `AndSelection` is a special implementation of `Selection` which also creates a cutflow histogram.
 * Finally, please implement all object ids (lepton ids, b-tagging, etc.) as functions with the signature `bool my_id(const Object & obj, const Event & event)`. This allows re-using ids at many different places. As an example, look at the ids in `common`; note that `common/ObjectIdUtils.h` contains some typedefs like `MuonId`, `JetId`, etc. which allow to save objects conforming to the above interface.

# Starting a new Analysis

To start a new analysis, choose a unique new name for the analysis, which serves both as repository name in github and as subdirectory name in `UHH2`. The name should be able to tell people what it is about; here, we use `ZPrimeToTTbar`. Using that name, you can create a (almost) minimal analysis directory by running

```
./create-new-analysis ZPrimeToTTbar
```

This will copy some of the code in `examples`, reanaming the classes and make adaptions in the new `ZPrimeToTTbar/Makefile` such that you can immediately start modifying the code in `ZPrimeToTTbar/src/ZPrimeToTTbarModule.cxx`.

One analysis typically consists of many subclasses for `AnalysisModule`s, `Hists`, and `Selection`, which implement the various components of the analysis. A good starting point for an `AnalysisModule` is to use the `CommonModules` class, which calls other `AnalysisModule` commonly used, such as jet energy corrections, jet smearing, and object filtering.

# Code Structure

This section discusses the file structure of the code.

The subdirectories of `UHH2` contain:
 * `core`: ntuple data format for dictionaries; crucial abstract base classes (such as `AnalysisModule`, `Selection`, ...); glue code to SFrame (`AnalysisModuleRunner`) and for CMSSW (`NtupleWriter` defined in  `plugins`)
 * `common`: object ids and event selection modules common to several analyses
 * `common/datasets` and subdirectories: SFrame xml files defining input data files
 * `examples`: example implementation of an `AnalysisModule`, including SFrame configuration
 * `scripts`: non-C++ code/scripts and other files (such as configuration files) required in various steps in the workflow; right now mainly a grid-control configuration example for running `NtupleWriter` at the NAF

All subdirectories containing code have the include files in `include` and the C++ source code in `src`. A special case is `NtupleWriter` which is the only package also providing code to be compiled within CMSSW only; it is located in `plugins`.

# Notes on Build System

The two-level directory structure is a result of the desire to be able to build the same code either within CMSSW via `scram` and also to build it for SFrame via `make`. It also allows to create analysis-specific subdirectories which helps to stay out of each other's way when creating new analyses and testing stuff. Within the two-level directory structure, `src`, `include` contain the C++ cource and include files, respectively; this is also to follow the CMSSW convention to allow building via `scram`. Therefore, please stick to the structure for new code, unless you want to do something special (such as creating code build only in CMSSW or only in SFrame, which should be rarely necessary).

