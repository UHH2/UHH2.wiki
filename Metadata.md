A new feature of `UHH2` is the ability to deal with metadata, data which is valid to more than one event in a row in processing; often -- though not always -- the whole sample. The `UHH2` framework provides methods to create new metadata and to watch for metadata changes. It also saves the metadata to the output root file such that subsequent jobs can use that data. Typical applications include:
 * storing processing information to enable additional checks to avoid bugs which are otherwise hard to detect. An example is the application of jet energy resolution smearing, which should not be applied twice. Metadata is used to store that jet energy resolution smearing has already been applied and applying it twice leads to an error. In a similar way, one could also save processing information for other modules, or save which ids have been applied to make additional checks on assumptions more explicit.
 * certain sample-wide information: sample luminosity, whether the data is real data or MC, and other dataset-related information could be stored as metadata (this is currently not done, though)

Metadata can optionally be stored in the output file. This is important for many applications, but not to exlcude certain use-cases, this is optional, s.t. one can also create metadata which is only visible to other AnalysisModules in the current execution.

# Creating Metadata
Creating new metadata is done in the setup phase during the construction of the `AnalysisModule` class(es) via the `Context` object. For example, to create a metadata object of type `bool` with name `"jer_smearing_applied"`, use this in the `AnalysisModule` constructor:
```
// Context & ctx
MetadataObject<bool> jer_smearing_applied = ctx.create_metadata("jer_smearing_applied", true);
```
where the second parameter to `create_metadata` controls whether or not the data is stored in the output file. The `jer_smearing_applied` object would typically be a member variable of the `AnalysisModule`.

Setting a metadata value is *not* allowed in the construction phase but only when processing events has started, i.e. in the `AnalysisModule::process` method (this rule exists to ensure that all the right callbacks can be called, which are only completely known when setup is complete, see below). For example, to set the `jer_smearing_applied` metadata to true simply use in `AnalysisModule::process`:
```
jer_smearing_applied = true;
```

Note that each assignment to a `MetadataObject` is handled as if its value actually changes. Therefore, code should only use the assignment if the value actually does change; in many cases, the value is only set once, so one can use code like this:
```
if(first_event){
    jer_smearing_applied = true;
    first_event = false;
}
```
where `first_event` is a member variable of `AnalysisModule` of type `bool` initially set to `true`. Assigning a value to metadata will trigger the change propagated to all code watching for a change of that data, see next section.

# Reading Metadata

Metadata is announced via callbacks. So to "read" metadata, register a callback which will be called just after each assignment operation as seen in the previous item. Callback registration is done via the `Context` object and has to be done during setup phase. For example, to print the metadata value each time it is changed, use this in the constructor of `AnalysisModule`:
```
// Context & ctx
ctx.register_metadata_callback<bool>("jer_smearing_applied", [](const bool & new_value){
   cout << "new value for jer_smearing_applied: " << jer_smearing_applied << endl;
});
```

The first argument is the metadata name, the second is a callback which is a function-like object with the signature `void (const T & new_value)` where `T` is the metadata type. Once registered, the callback will be called each time the assignment is made or a new value is available from the input file.

# Metadata Persistence and Sources

Metadata can be saved to the output file. Metadata will be saved if
 * metadata was created with `true` as second argument, or
 * metadata is available in the input file and is not created again via `create_metadata`.
 * in case metadata of the same name is available in the input and is created via `create_metadata`, the option passed to `create_metadata` is used (i.e. behavior is as if it did not exist in the input file).

These rules ensure some desirable properties, in particular:
 * metadata does "round-trip": If processing events such as making event selection, the metadata associated to each event does not change and all data available in the input is stored in the output. This is important, as it allows to keep all metadata, even if the code is not available which metadata exists at all.
 * metadata can be updated: in case metadata is already available in the input, it is allowed to also create it with the same name and type and typically, the callbacks will see the new, updated value only and not the one from the input file (but: callbacks can control which values they get, see below)
 * metadata can be "deleted": as special case of "updating" metadata, metadata of the same name can be re-created, but with `false` for the second argument of `create_metadata`. By the above rules, this will effectively remove the metadata.

While the ability to create the metadata of the same name and type twice, this also poses some problems, e.g. which value should be reported to the callback: the one from the input file or the one assign to the `MetadataObject` handle? This can be decided by the caller of `register_metadata_callback` which can speicfy as third argument the "source policy" of enumeration type `Context::metadata_source_policy`. Valid source policies are
```
infile_only, handle_only, infile_then_handle, handle_then_infile
```
They behave as the same suggests: callbacks registered with `infile_only` policy will only get values available in the input file, `handle_only` callbacks only those set via a `MetadataObject` handle (possibly in another `AnalysisModule`), and so on. The default policy is `handle_then_infile`, as this corresponds to the typical desire to use the "most recent value available"; this is also the policy used to decide what to write to the output file, as discussed above.

# Notes
One might wonder why metadata are not stored in simpler way using objects shared by all `AnalysisModule`s. The reason is that some use-cases of metadata are expected to trigger expensive handling once metadata changes. If using pseudo-global objects, each `AnalysisModule` which watches for metadata changes would have to cache the current value and for each event perform a (potentially expensive) comparison between the previous (cached) value and the current one, although in most cases, there would be no change. Therefore, the data model is not the "pull" model (where each `AnalysisModule` "pulls" the current value from the pseudo-glbal object), but rather the "push" model, where the change to metadata is "pushed" to all callbacks.

If considering the various components in metadata handling, it should also be clear why the rules are needed that setup of metadata (creating metadata and registering callbacks) is only allowed during setup, and setting values is only allowed during processing: During setup, not all `AnalysisModule` constructors have been run, so setting a value would not trigger a callback of the `AnalysisModule` not yet registered and that module would not get the callback for that assignment. Conversely, if registering a callback or creating metadata in the processing phase, it would be much harder for the framework to correctly implement the source policy, as the availability of metadata could change any time.
