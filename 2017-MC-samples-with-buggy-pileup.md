The first round of 2017 MC samples had a bug in the pileup mixing, causing -ve # PU, lots of 0 PU, and different PU distributions for the same PU conditions. Obviously, this is all undesired.

This was fixed for 2017 MiniAODv2 **but not all samples have the fix**. ⚠️ 

To tell if your miniaod dataset has the PU fix:

1) Find its parent in DAS: `parent dataset=/...`

2) If the **parent** dataset contains the string **PU2017** then it has the corrected PU profile.

**Important !** You cannot tell from the MiniAOD directly! Some MiniAOD has **PU2017** in its name, but still has buggy PU profile 🙀.

A list of MiniAODv2 PrepID **with** the PU bug is here: `/afs/cern.ch/user/g/gurpreet/public/Fall17_oldPU.txt`
(you can find your dataset's prepid from DAS). 

If you are using a buggy sample, you need to derive a PU profile for it, and apply cuts to only consider 10 < nVtx < ??. Do not expect all samples to look the same!

How to make your PU profile files: [Pileup reweighting for MC](https://github.com/UHH2/UHH2/wiki/Pileup-reweighting-for-MC)

References:

- https://hypernews.cern.ch/HyperNews/CMS/get/prep-ops/5479.html
- https://indico.cern.ch/event/800050/contributions/3324577/attachments/1803847/2943072/19-02-28_News_PPD.pdf