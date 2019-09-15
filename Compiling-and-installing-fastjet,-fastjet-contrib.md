Since we require HOTVR (which is not in the fastjet-contribs included with CMSSW), we need to install fastjet, fastjet-contrib, and HOTVR ourselves, and tell CMSSW to use them.

(In future: if HOTVR ever makes it into fj-contrib, or we do not need it, then time to drop compiling fastjet ourselves?)

Here are some notes about this.
The general installation instructions are in the `setup.sh` script.

## Versions of fastjet, fj-contrib

Typically it's a good idea to use the same version as in the target CMSSW version. You can see this with `scram tool info fastjet/fastjet-contrib`.

The other benefit is that you can use the CMS versions of these packages from https://github.com/cms-externals/fastjet, https://github.com/cms-externals/fastjet-contrib/

These are essentially the same as the official versions, but typically (i) turns off the extra banners, (ii) adds in changes to make code multithread-safe. The latter is useful to have, and a necessity if you plan on running the ntuple writer with multiple threads.

Note that we have forks of the cms-external versions of fastjet, fj-contrib: 
https://github.com/UHH2/fastjet
https://github.com/UHH2/fastjet-contrib

## HOTVR contrib

Public unregistered access to Hepforge svn is broken, so now we have the HOTVR contrib in a repo: https://github.com/UHH2/HOTVRContrib

This has the advantage that any developments can be made there as well.

## Central or distributed installation?

In the past (80X + before) we had one central installation of fastjet on AFS, to which everyone else linked.
However, this suffers from the issue that if that directory is (re)moved due to user error, or the person leaving. 
The alternative is a distributed installation (i.e. per-UHH2 instance installation). This also has the advantage that the user can modify fastjet or its contribs and use them without fear of conflicting with other users, or other instances of UHH2.

The disadvantage is that it adds to deployment time and complexity.

## Installation notes

Should have done `cmsenv` first to get right `SCRAM_ARCH`, gcc, etc

### fastjet

- Running `./configure` can give many warnings/errors about `'aclocal-1.15' is missing on your system`. To avoid this, one must run `autoreconf -f -i` before `./configure`

- The CXXFLAGS should be the same ones a used by CMSSW installation. To show these: 

```
$(scram tool tag fastjet FASTJET_BASE)/bin/fastjet-config --config
```

- `-O3` flag has large effect - definitely use! (or is it the others that help?)

- You do need the various plugins

- Enable the python extension if available: `--enable-pyext`

- For fastjet, it's a relatively simple `./configure xxxx`, `make`, `make install`

- The installation dir should be a different dir to the cloned fastjet dir

### fastjet-contrib

- Need to clone HOTVR inside the fastjet-contrib directory before `./configure`

- Use same CXXFLAGs as for fastjet

- Due to odd bug, need to explicitly specify location of fastjet-contrib (via `--fastjet-config`)

- Should see HOTVR under the list of contribs when you run `./configure`

- Not only do you have to do the standard `./configure`, `make`, `make install`, you must also run especially for CMSSW: `make fragile-shared; make fragile-shared-install`

## Telling CMSSW to use your fastjet

This is done in the toolbox XML files:

```
$CMSSW_BASE/config/toolbox/$SCRAM_ARCH/tools/selected/fastjet.xml
$CMSSW_BASE/config/toolbox/$SCRAM_ARCH/tools/selected/fastjet-contrib.xml
$CMSSW_BASE/config/toolbox/$SCRAM_ARCH/tools/selected/fastjet-contrib-archive.xml
```

(last one may not be used?)

You need to only update the version number, and the `FASTJET_BASE` / `FASTJET_CONTRIB_BASE` variables within

You then need to run 

```
scram setup fastjet
scram setup fastjet-contrib
scram setup fastjet-contrib-archive
```

and check it uses your fastjet installation

Also note that you now need to recompile your CMSSW, and you also need to checkout and recompile `RecoJets/JetProducers`


## Using fastjet

You can now use it like any other CMSSW package: see [Using an external package](https://github.com/UHH2/UHH2/wiki/Using-an-external-package) for more details. Essentially:

- Add `<use name="fastjet"/>` (and `<use name="fastjet-contrib"/>` if necessary) to your `BuildFile.xml`

- Update `Makefile` with includes & libs