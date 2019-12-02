Starting with the `RunII_102_v1` branch, the framework now supports handling datasets from 2016/7/8. These will naturally have different configurations, both in the ntuplewriter, and when it comes to analysis.

To this end, we now store `year` string branch in the AnalysisTree.
(It's a string and not an enum, because this allow flexibility over an enum, for little cost in size/performance).

Here are some notes about how it is handled, and how developers can add more years, etc.

## In NtupleWriter

In the function `generate_process()` in [ntuple_generator.py](core/python/ntuple_generator.py), there is a `year` argument that must be used. This takes in a string, that is not only stored in the tree, but determines how the whole configuration is configured: e.g. determines GlobalTag, trainings for IDs, extra modules that must be run.

Note that this `year` argument is checked for validity. Also note that we have the most fine-grained choices, e.g. `2016v2` and `2016v3` (corresponding to the different MINIAODs). This is because these were made differently, and hence may require different modules, etc - **it isn't enough to simply classify them as "2016"**.


## In Analysis

In an AnalysisModule, the user may wish to change settings, etc, based on the year of the dataset they are analysing, without constructing multiple almost-identical copies of the same module. One difficulty is that such logic is performed in the AnalysisModule constructor, before it can read an event from the tree (and hence the `year` branch). The only thing it has access to is the `Context` object.

To this end, we now require users to include the corresponding year string in that dataset's `InputData` XML tag, e.g.:

```
<InputData Lumi="1" NEventsMax="-1" Type="MC" Version="TTbar_2018" Cacheable="False">
```

This way, we can access the `Version` value and parse it.

For the user, this is easily done with `Year year = extract_year(ctx);` from [common/include/Utils.h](common/include/Utils.h). This returns an enum, which the user can then use for logic, etc.

Again, note that the enums are defined with maximum flexibility, e.g. `2016v2`, `2016v3`.

To handle setups where the user has one module per year, and analyses multiple years, we also have the `YearSwitcher` and `RunSwitcher` classes: [common/include/YearRunSwitchers.h](common/include/YearRunSwitchers.h). These can be configured with a module per year/run, and then automatically handles the logic of switching between them depending on the event. Note that in the `YearSwitcher`, we now have generic `setup2016` methods, which enables either 2016v2 or 2016v3 to trigger the same module to be processed.

## For developers / adding an extra year

- This is fairly self-explanatory in the ntuple_generator. You should also add example configs that use that year, for both data & MC (where applicable).

- You must also add it to `enum class Year` in [common/include/Utils.h](common/include/Utils.h).

- You must also add it to the `year_str_map` in [common/include/Utils.h](common/include/Utils.h). **Caveat** for now, the order of the entries matters, since it may match e.g. "2018" before "2018UL".

- You must also add appropriate methods to the `YearSwitcher`: add `setupX()` method, add private member variable for that year (`moduleX_`), add necessary logic to `process()` method.

- Check that `RunSwitcher` still work appropriately: it tries to get the basic year from the version string, e.g. "2016", since run periods are static.













