# Important classes

The central classes in UHH2 are:
 * `Event`: The event container. Roughly corresponds to `UHHAnalysis`' `BaseCycleContainer`
 * `AnalysisModule`: Abstract base class for new modules which are called for each event. Cf. `UHHAnalysis`' AnalysisCycle
 * `Context`: passed to `AnalysisModule`; used to access configuration, create output histograms, setup input/output event data. There is no direct corresponding class in `UHHAnalysis`; it corresponds to calling method of `AnalysisCycle` or SFrame methods. (Note that it is this desgin choice to use a separate object instead of base classes which allows to run the same code within SFrame and within CMSSW unchanged.)

These classes are defined in `core/include/Event.hpp` and `core/include/analysismodule.hpp`. The details for these classes are documented in the header; here, only the "big picture" will be discussed.

To start a new analysis, it is a good idea to start a new subdirectory. Use the `examples` as a template, but change the `Makefile` to use a unique value for `LIBRARY`, which controls the shared object file name, as discussed in the next section.

# Code Structure and Conventions

This section discusses the file structure of the code.

The subdirectories of `UHH2` contain:
 * `core`: ntuple data format for dictionaries; crucial abstract base classes (such as `AnalysisModule`, `Selection`, ...); glue code to SFrame (`AnalysisModuleRunner`) and for CMSSW (`NtupleWriter` defined in  `plugins`)
 * `common`: object ids and event selection modules common to several analyses
 * `common/datasets` and subdirectories: SFrame xml files defining input data files
 * `examples`: example implementation of an `AnalysisModule`, including SFrame configuration
 * `scripts`: non-C++ code/scripts and other files (such as configuration files) required in various steps in the workflow; right now mainly a grid-control configuration example for running `NtupleWriter` at the NAF

All subdirectories containing code have the include files in `include` and the C++ source code in `src`. A special case is `NtupleWriter` which is the only package also providing code to be compiled within CMSSW only; it is located in `plugins`.

The two-level directory structure is a result of the desire to be able to build the same code either within CMSSW via `scram` and also to build it for SFrame via `make`. It also allows to create analysis-specific subdirectories which helps to stay out of each other's way when creating new analyses and testing stuff. Within the two-level directory structure, `src`, `include` contain the C++ cource and include files, respectively; this is also to follow the CMSSW convention to allow building via `scram`. Therefore, please stick to the structure for new code, unless you want to do something special (such as creating code build only in CMSSW or only in SFrame, which should be rarely necessary).

When creating a new subdirectory, make sure to also create an appropriate `BuildFile.xml` and `Makefile`; you can use the files in the `examples` directory as template. One important thing to adapt is the `LIBRARY` variable in the `Makefile` which controls the name of the shared-object file. Please stick to the naming conventions, i.e. use `SUHH2<subdirname>` (you might notice that this is slightly different from CMSSW, which uses `UHH2<subdirname>` as library name. This difference is intentional and avoids name clashes between library names built for SFrame and built for CMSSW).
