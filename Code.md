# Code Structure and Conventions

The subdirectories of `UHH2` contain:
 * `core`: ntuple data format for dictionaries; crucial abstract base classes (such as `AnalysisModule`, `Selection`, ...); glue code to SFrame (`AnalysisModuleRunner`) and for CMSSW (`NtupleWriter` defined in  `plugins`)
 * `common`: object ids and event selection modules common to several analyses
 * `common/datasets` and subdirectories: SFrame xml files defining input data files
 * `examples`: example implementation of an `AnalysisModule`, including SFrame configuration
 * `scripts`: non-C++ code/scripts and other files (such as configuration files) required in various steps in the workflow; right now mainly a grid-control configuration example for running `NtupleWriter` at the NAF

All subdirectories containing code have the include files in `include` and the C++ source code in `src`. A special
case is `NtupleWriter` which is the only package also providing code to be compiled within CMSSW only; it is located in `plugins`.

The two-level directory structure is a result of the desire to be able to build the same code either within CMSSW via `scram` and also to build it for SFrame via `make`. It also allows to create analysis-specific subdirectories which helps to stay out of each other's way when creating new analyses and testing stuff. Within the two-level directory structure, `src`, `include` contain the C++ cource and include files, respectively; this is also to follow the CMSSW convention to allow building via `scram`. Therefore, please stick to the structure for new code, unless you want to do something special (such as creating code build only in CMSSW or only in SFrame, which should be rarely necessary).

When creating a new subdirectory, make sure to also create an appropriate `BuildFile.xml` and `Makefile`; you can use the files in the `examples` directory as template. One important thing to adapt is the `LIBRARY` variable in the `Makefile` which controls the name of the shared-object file. Please stick to the naming conventions, i.e. use `SUHH2<subdirname>` (you might notice that this is slightly different from CMSSW, which uses `UHH2<subdirname>` as library name. This difference is intentional and avoids name clashes between library names built for SFrame and built for CMSSW).
