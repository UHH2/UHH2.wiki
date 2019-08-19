It is possible to link your code to use an external package, e.g. lwtnn. Here is how:

## 1. Check your package exists in CMSSW, & find its name

(If it isn't in CMSSW then life is a bit harder. These instructions assume that it is already incorporated.)

To list all packages:

```
scram tool list | sort
```

Note that the package names are sometimes a bit odd.

You can then view more info about a given package with:

```
scram tool info yyy
```
where `yyy` is the package name, e.g. `scram tool info lwtnn`

## 2. Find the BuildFile.xml

You will need to modify the `BuildFile.xml` for the code that is using the module.

e.g. if you are using package in classes in `common/include` / `common/src`, you need to modify `common/BuildFile.xml`.

e.g. if you are using package in your analysis code, then you will need to modify `ANALYSISNAME/BuildFile.xml`

## 3. Modify BuildFile.xml

Add to the Buildfile *before* the `<export>` line:

```
<use name="xxx" />
```

(keeping quotation marks)
where `xxx` is the library name, which you can find with:

```
scram tool tag PACKAGENAME LIB
```

For example, for the lwtnn package, its LIB name is also `lwtnn`, so we add:

```
<use name="lwtnn" />
```

## 4. Modify the Makefile

In the same directory as the BuildFile.xml, there will be a `Makefile`.
You will need to modify it by

### a. Add new locations

Add lines

```
PACKAGEINC=$(shell scram tool tag yyy INCLUDE)
PACKAGELIB=$(shell scram tool tag yyy LIBDIR)
PACKAGELIBNAME=$(shell scram tool tag yyy LIB)
```

**before** the `USERCXXFLAGS:= ...` line, where `yyy` is the package name.

You should check whether `PACKAGELIBNAME` is one value or multiple: if the latter, you will need to manually add `-lXXX` to `USERLDFLAGS` for each value (where `XXX` is a given value).

### b. Add new include

Add to the `USERCXXFLAGS := ...` line:

```
-I${PACKAGEINC}
```

### c. Add new library

Add to the `USERLDFLAGS := ...` line:

```
-L${PACKAGELIB} -l${PACKAGELIBNAME}
```


#### example

e.g. for `lwtnn` I would have:

```
...
LWTNNINC=$(shell scram tool tag lwtnn INCLUDE)
LWTNNLIB=$(shell scram tool tag lwtnn LIBDIR)
LWTNNLIBNAME=$(shell scram tool tag lwtnn LIB)
...
USERCXXFLAGS := -I${LHAPDFINC} -I${LWTNNINC}
USERLDFLAGS := -lSUHH2core -lSUHH2JetMETObjects -lMinuit -lGenVector -L${LHAPDFLIB} -lLHAPDF -L${LWTNNLIB} -l${LWTNNLIBNAME}
```

(Note the bits at the end of the `USERCXXFLAGS` and `USERLDFLAGS` lines - the other bits were already there)

## 4. Use the package in your code

 - Make sure you include the necessary headers via `#include`, e.g. `#include "lwtnn/LightweightGraph.hh"`
 - Make sure you use the correct namespace, e.g. `lwt::LightweightGraph`

## 5. Compile

Run `make`. Hopefully all should compile successfully!
