## Links:

- https://twiki.cern.ch/twiki/bin/viewauth/CMS/HamburgWikiComputingNAF#Running_SL6_CMSSW_jobs_on_EL7
- https://confluence.desy.de/display/IS/Submitting+Jobs
- https://confluence.desy.de/display/IS/Singularity
- https://confluence.desy.de/display/IS/Singularity+support+in+BIRD

## Background

There are 2 types of computing operating systems/architectures in use: 

- **SL6**: **S**cientific **L**inux **6**. Also known as slc6.

- **EL7**: Red Hat **E**nterprise **L**inux **7**. Basically the next version on from SL6. Also known as CentOS7, slc7.

⚠️ Code (e.g. CMSSW) compiled on one of these cannot run on the other! ⚠️ 

In CMSSW, you have a `SCRAM_ARCH` environment variable that holds the operating system and GCC version information, e.g. `slc6_amd64_gcc700`. Older CMSSW releases (e.g. 10_2_X) are only available for use on `slc6_*` operating systems, while newer ones (10_6_X and 11_X) are for use on `slc7_*` operating systems only. You cannot do e.g. `cmsrel 10_2_10` on a `slc7` machine.

On the NAF, we have 2 types of "nodes":

- login nodes: the machines you ssh into, e.g. `naf-cms15.desy.de`

- worker nodes: the machines on BIRD that run all the thousands of jobs

For each of these nodes, there are both SL6 and EL7 machines.

> SL6 login nodes: via `ssh naf-cms.desy.de`, and `naf-uhhcms11.desy.de` and `naf-uhhcms12.desy.de`

> EL7 login nodes: via `ssh naf-cms-el7.desy.de`,  and `naf-uhhcms13.desy.de` and `naf-uhhcms14.desy.de`

As stated earlier, if you login to e.g. an EL7 node, you cannot natively compile & run your CMSSW_10_2_X environment - you can only do so on a SL6 login node. Similarly, your jobs will only run natively on a SL6 worker node.

**BUT** there is a way around this: containers / images.

## Containers / images

A container is a unit of software that packages up code and all its dependencies (e.g. an entire operating system) into what's called an "image". This means that whatever you've installed within the container can run reliably on another computing environment. 

This means you can essentially run one "machine" inside another! We can also connect volumes (e.g. `/afs`, `/nfs`) from the outer machine into our inner machine running in the container.

This means we can login to a EL7 machine, load a SL6 image, and then it is as if we are working on a SL6 machine. Similarly, on a EL7 worker node, we can tell it to first load a SL6 image, then run our SL6-specific code.

The software we use for this is called [singularity](https://sylabs.io/guides/3.5/user-guide/).

Note that it is only available on EL7 machine.

## A Very Simple Diagram

![diagram of singularity inside a machine](https://user-images.githubusercontent.com/3728382/76084843-1d153280-5fb1-11ea-87c6-9ed29e8b9e5b.png)

## Using SL6 via singularity

### (1st time only) Download an image to your NFS

It is best to copy the SL6 image to your NFS area first.
