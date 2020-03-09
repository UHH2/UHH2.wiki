## Links:

- https://twiki.cern.ch/twiki/bin/viewauth/CMS/HamburgWikiComputingNAF#Running_SL6_CMSSW_jobs_on_EL7
- https://confluence.desy.de/display/IS/Submitting+Jobs
- https://confluence.desy.de/display/IS/Singularity
- https://confluence.desy.de/display/IS/Singularity+support+in+BIRD

## tl;dr terminology

- **SL6**: the main version of the Linux operating system used on NAF & BIRD machines. Starting to be phased out. Can't run Singularity.
- **CentOS7**, aka **EL7**: the next version of the Linux operating system to be used on NAF & BIRD machines. Starting to be more widely used. Can run Singularity.
- **Singularity**: "container" software, used to run another packaged-up computing environment inside your current one, e.g. running SL6 on a CentOS7 machine.

## Background

There are 2 types of computing operating systems/architectures in use: 

- **SL6**: **S**cientific **L**inux **6**. Also known as slc6.

- **EL7**: Red Hat **E**nterprise **L**inux **7**. Basically the next version on from SL6. Also known as CentOS7, or slc7.

⚠️ ❗️ Code (e.g. CMSSW) compiled on one of these cannot run on the other! ❗️  ⚠️ 

In CMSSW, you have a `SCRAM_ARCH` environment variable that holds the operating system and GCC version information, e.g. `slc6_amd64_gcc700`. Older CMSSW releases (e.g. 10_2_X) are only available for use on `slc6_*` operating systems, while newer ones (10_6_X and 11_X) are for use on `slc7_*` operating systems only. You cannot do e.g. `cmsrel 10_2_10` on a `slc7` machine.

> **Which operating system version do I need for CMSS_X_Y_Z?**
>
> When you do `cmsrel CMSSW_X_Y_Z`, if you are on the wrong OS, it will say e.g.:
>
> ```ERROR: Unable to find release area for "CMSSW" version "CMSSW_10_6_0" for arch slc6_amd64_gcc700.```
>
> This means you are on a slc6 machine, but that CMSSW version is only available for a slc7 machine.

On the NAF, we have 2 types of "nodes":

- login nodes: the machines you ssh into, e.g. `naf-cms15.desy.de`

- worker nodes: the machines on BIRD that run all the thousands of jobs

For each of these nodes, there are both SL6 and EL7 machines.

#### Login nodes

- SL6 login nodes: via `ssh naf-cms.desy.de`, and `naf-uhhcms11.desy.de` and `naf-uhhcms12.desy.de`

- EL7 login nodes: via `ssh naf-cms-el7.desy.de`,  and `naf-uhhcms13.desy.de` and `naf-uhhcms14.desy.de`

#### BIRD worker nodes

Add to your htcondor job submit file:

- Require SL6 worker node: `Requirements = ( OpSysAndVer == "SL6" )`

- Require EL7 worker node: `Requirements = ( OpSysAndVer == "CentOS7" )`

- Use either: `Requirements = ( OpSysAndVer == "CentOS7" || OpSysAndVer == "SL6")`

As stated earlier, if you login to e.g. an EL7 node, you **cannot** natively compile & run your CMSSW_10_2_X environment - you can only do so on a SL6 login node. Similarly, your jobs will only run natively on a SL6 worker node.

**BUT** there is a way around this: containers / images.

## Containers / images

A container is a unit of software that packages up code and all its dependencies (e.g. an entire operating system) into what's called an "image". This means that whatever you've installed within the container can run reliably on another computing environment. 

This means you can essentially run one "machine" inside another! We can also connect volumes (e.g. `/afs`, `/nfs`) from the outer machine into our inner machine running in the container.

This means we can login to a EL7 machine, load a SL6 image, and then it is as if we are working on a SL6 machine. Similarly, on a EL7 worker node, we can tell it to first load a SL6 image, then run our SL6-specific code.

The software we use for this is called [singularity](https://sylabs.io/guides/3.5/user-guide/).

Note that it is only available on EL7 machines.

## A Very Simple Diagram

Picture = 1000 words

![diagram of singularity inside a machine](https://user-images.githubusercontent.com/3728382/76084843-1d153280-5fb1-11ea-87c6-9ed29e8b9e5b.png)

## Using SL6 via singularity

### (1st time only) Download an image to your NFS

It is best to copy the SL6 image to your NFS area first:

```
SINGULARITY_CACHEDIR="/nfs/dust/cms/user/$USER/singularity" singularity pull /nfs/dust/cms/user/$USER/slc6_latest.sif docker://cmssw/slc6:latest
```

Your image is now at `/nfs/dust/cms/user/$USER/slc6_latest.sif`.

You don't need to set `SINGULARITY_CACHEDIR` in future.

### Opening a shell into your image: e.g. to compile, or run interactively

```
singularity shell --cleanenv --contain --bind /afs:/afs --bind /nfs:/nfs --bind /pnfs:/pnfs --bind /cvmfs:/cvmfs /nfs/dust/cms/user/$USER/slc6_latest.sif
```

You can now e.g. `make` your code, or run with `sframe_main`.

You can leave the image with Ctrl+D or by typing `exit`.

An explanation of the arguments used:

- `shell`: open a shell into the image

- `--cleanenv`: this "cleans" your environment before running container (i.e. doesn't carry through changes to `PATH` etc)

- `--contain`: empty other directories (e.g. `/tmp` and `$HOME`) instead of sharing filesystems from your host

- `--bind /afs:/afs`, and the other `--bind`s: this maps `/afs` in the outer machine to `/afs` inside the container. Similarly for other directories. This means that the drives you use are setup as if you were on a standard NAF login node.

- `/nfs/dust/cms/user/$USER/slc6_latest.sif`: the path to the image. Could also be on `/cvmfs`, but would avoid one on `/afs` for technical reasons.

**Caveats**:

- You will need to redo `source $HOME/.bash_profile` or `source $HOME/.bashrc` (whichever you use), and re-setup your environment (CMSSW, SFrame, UHH2).

- `module` doesn't appear to work

- ❗️ **You cannot submit jobs to BIRD from within a Singularity image. You must instead open another terminal, login to a node, and submit from there.**

### Using your singularity image on EL7 worker on BIRD

#### SFrameBatch

SFrameBatch will default to requesting a worker that matches the operating system in `SCRAM_ARCH`.
However, if you want to enforce using an EL7 worker, add 

```
--el7worker
```

when you call `sframe_batch.py` for (re)submission of jobs.

❗️ This relies on your SLC6 image being located in `/nfs/dust/cms/user/$USER/slc6_latest.sif`, will give an error otherwise.

#### In grid-control

Add
 
```
 +MySingularityImage="/nfs/dust/cms/user/$USER/slc6_latest.sif"
```

to your GC config file

#### Generic htcondor job submit file

In your htcondor job submit file, you need to tell it (a) to require an EL7 worker node, (b) to use your singularity image:

```
+MySingularityImage = "/nfs/dust/cms/user/$USER/slc6_latest.sif" # path to your singularity image
Requirements = ( OpSysAndVer == "CentOS7" )
```

If you need to pass singularity-specific arguments to the job, you can via:

```
+MySingularityArgs = "--my-args"
```

Note that in the job on the worker node, you may need to setup `LD_LIBRARY_PATH` and `PATH` again; using `environment = MY_LD_LIBRARY_PATH=...` and then e.g. `export LD_LIBRARY_PATH=$MY_LD_LIBRARY_PATH` in your job executable

### How to tell you're in a singularity image

You may get lost in nested machines; if you are in a singularity image, doing

```
echo $SINGULARITY_NAME
```

should produce a non-empty string.

(And no, you can't currently open a singularity image within a singularity image...)