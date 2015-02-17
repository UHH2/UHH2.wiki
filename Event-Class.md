# Event Class

The `Event` class is a central class in this framework and provides access to (read and modify) the event content; it is passed to the `process` method of an `AnalysisModule`. This page explains how the `Event` class can be used.

Broadly, there are two ways how data is stored in the `Event` container: as direct data members for accessing common data and via the mechanisms provided by `GenericEvent`, the base class of `Event` (triggers are a somewhat special case which is considered a part of the "direct data members" here). The main reason for having two different mechanisms is because it allows combining the simplicity of a "simple struct" approach of the `Event` container with the power of the `GenericEvent` which allows to store data of arbitrary types. It is expected that many analyses do not need `GenericEvent` at all and it is enough to use the members of `Event`.

With this parallel structure of `Event`, however, it is good to know the rules and conventions which governs the access and how to use the `Event` class efficiently.

## Direct Data Access

The first way of accessing event data is via the data members a defined in `UHH2/core/include/Event.h`. This comprises basic event information such as runid, eventid, but also jets, electrons, muons, etc. The `AnalysisModule` can read and also modify the event content using the data members. However, there is one **important rule**: never change the data members **pointers**, only change the content pointed-to. This means code like this is forbidden:
```
event.jets = new vector<Jet>();
```
The reason is that this will break synchronization assumptions with `GenericEvent`, which are explained in the next section. Instead of the above, change the thing pointed-to instead:
```
*event.jets = vector<Jet>();
```

### Trigger Access

A special case is accessing trigger information: As the set of triggers can change from run to run, a mapping between trigger names (string "HLT_...") and trigger indices, i.e. the index into the vector of booleans which is stored for each event, has to be handled efficiently. This is done in the `Event` class by providing the `get_trigger_index`, `passes_trigger` and `lookup_trigger` methods in the `Event` class; see the documentation in the header file for usage instructions.

## Access via GenericEvent

The `GenericEvent` is the class which implements saving arbitrary data; as `GenericEvent` is the base class of `Event`, all of the below applying to `GenericEvent` also applies to `Event`.

Saving a new data member in the `GenericEvent` is a two-step process: first, the member has to be _declared_ via the `GenericEventStructure`; this is usually not called cirectly, but happens behind the scenes when using `Context::get_handle<T>`. The result of this operation is a `GenericEvent::Handle<T>`. With this `Handle`, one can get or set the value of the `GenericEvent` via `GenericEvent::get` and `GenericEvent::set`; see documentation in the header.

An example making use of this mechanism is provided in `examples/src/ExampleModuleComposing.cxx`: The `CalcHT1` method calculates HT and stores it in the `Event` using the mechanism described above, and `PrintHT1` reads that value. See comments in the `cxx` file for more information.

As a rule, `GenericEventStructure` is only accessible at time of setup, i.e. during construction of `AnalysisModule`. At this time, all event members have to be declared. Once the `Event` is created (e.g. during `process`), it is not possible to add new members.

Reading event data through a `Handle` assumes that the data is present. In general, there are two possible sources of data: another `AnalysisModule` called `GenericEvent::set` with a compatible `Handle` (=same name, same type), or the data is present in the input root file. For the former case, things work like you expect: both `AnalysisModule`s must construct a `Handle` with exactly the same name and type, which then refers to the same object stored in the `GenericEvent` container. As long as `GenericEvent::set` is called before `GenericEvent::get`, everything will work as expected and the value retrieved by `get` is the one set by `set`. (Note that trying to `get` a value before `set` will result in an exception).

If, however, you want to read the data from the input root file, you have to tell the framework to do so. There are two methods: a low-level method for full control is to call
```
ctx.declare_event_input<T>("branchname");
```
which tells the framework that it should try to read a branch called "branchname" of type `T` from the input root file. The second method is to specify in the sframe `xml` file a special setting called "additionalBranches":
```
<Item Name="additionalBranches" Value="branchname1 branchname2 branchname3" />
```
This tells the framework to read in -- and actually also write to the oputput, in case output is written at all -- the branches of the specified names. In either case, the event data is acessible via an according `Handle<T>` using the right name and type. In general, the second method is more compact and needs less code and thus is the preferred method. However, in some circumstances, you might need more control over some details, in which case you can use the first method. For example, when specifying additional branches via the xml file, they will be written to the output by default; this is *not* the case when calling `declare_event_input` (use in addition `declare_event_output` for writing output). Additionally, `declare_event_input` allows to specify a branchname which is different from the handle name; for the "additionalBranches" method, on the other hand, the branchname and `Handle` name are always the same.


### Implementation

Internally, the framework mostly deals with methods from `GenericEvent`, and then synchronizes with `Event` only when needed. In particular, this means that _all_ event input to be read from the input file and _all_ event output to be written to the output file are saved as data members in the `GenericEvent`. This also means that the very same data can be accessed in multiple ways. For example, jets can be accessed both via `Event::jets`, but also via the `GenericEvent` methods using a `Handle` constructed with the name "jets". The convention is that the name of the `Handle` is the same as the member name in the `Event` class.

The two ways of accessing data have to be synchronized. This is achieved by:
 * after reading an event from disk (into `GenericEvent`), the data is copied into `Event` as required. This is only required for plain data, as the pointers of `Event` point to the data members of `GenericEvent`. This coupling of the `Event` pointers to the `GenericEvent` content is the reason for the rule never to change the pointers directly, as this would break the coupling.
 * just before writing to disk (from `GenericEvent`), the `GenericEvent` content is set to the content of `Event`. This only affects plain data, as the pointers always point to the `GenericEvent` anyway.

This synchronization is implemented in the `EventHelper` class.