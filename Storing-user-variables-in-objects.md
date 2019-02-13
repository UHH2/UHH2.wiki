# Storing user variables in objects

It is possible to store a user-defined variable in an object whilst running an analysis.
This is possible when the object's class has a `Tags` member variable, e.g. `Jet` objects.

To do so, the user should append to the class enum `tag` the relevant variable names, then recompile. One can then use the tags in code like any other.

A concrete example: say we wish to store `varX` for each Jet. In `core/include/Jet.h` we would modify the `enum tags { ...` to look like:

```
enum tag {
    // Pileup ID working points
    pileup_loose,
    pileup_medium,
    pileup_tight,
    // My cool new variable
    varX
  };
```

**IMPORTANT!** You must **only append** to this list, otherwise it will ruin the ordering! Never re-order existing enum entries!

Then in your analysis module you can do:

```
...
jet.set_tag(Jet::varX, 999);
...
cout << jet.get_tag(Jet::varX) << endl;
...
```

This new variable will then automatically be stored in the output tree.

## Technical part

This is all possible because `Tags` is really a `std::map<int, float>`. When the ROOT file is opened, the number of key/value pairs is stored in the map already, so it doesn't depend on the enum. The enum is only used as a convenient way of mapping to an `int` key.