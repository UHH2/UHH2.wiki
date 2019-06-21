# Adding a new object class

Guide for when you want to add a new UHH2 object class. I will use an imaginary new class, `MyGenJet`, for the purpose of demonstration.

## 1. Write your header

Put it in `UHH2/core/include`, e.g. `UHH2/core/include/MyGenJet.h`

(NB it is also possible to put it in a different location, updating future paths accordingly. But the convention is that all such classes go into `core/include`)

Generally a wise idea to inherit from `Particle` or `FlavorParticle` if suitable, or even from other derived classes.

### Member variables

- Should be named `m_blah`
- Should have a getter (`blah()`) & setter (`set_blah(x)`)
- Should be initialised to some sensible default value in the constructor, otherwise Bad Things may happen, and the object will **not** be thread-safe.

TODO: more recommendations, thread-safety things.

## 2. Add it to the list of classes and things to get compiled

This will ensure ROOT can write & read this class to/from file.

- `core/include/NtupleObjects.h`: add `#include "UHH2/core/include/MyGenJet.h"`
- `core/include/SUHH2core_LinkDef.h`: add

```
#pragma link C++ class MyGenJet+;
#pragma link C++ class std::vector<MyGenJet>+;
```
before the `#endif`

(the 2nd line assumes you will want to store a vector of the object in the ntuple.)

- `core/src/classes.h`: add `#include "UHH2/core/include/MyGenJet.h"`, and inside the nested namespaces, a dummy instantiation of your class & vector or class:

```
MyGenJet mgj;
std::vector<MyGenJet> mgjs;
```
- `core/src/classes_def.xml`: add 

```
<class name="MyGenJet"/>
<class name="std::vector<MyGenJet>"/>
```
## 3. Setup Event collection (optional)

If you want to store the collection in the event (e.g. you have an `Event::myjets`), then in `core/src/EventHelper.cxx` add

```
IMPL_SETUP(myjets, vector<MyGenJet>)
```

## 4. Compile

You should compile **both** SFrame & UHH2, ensuring you do `make clean` and `scram build clean` beforehand to ensure you are compiling correctly.