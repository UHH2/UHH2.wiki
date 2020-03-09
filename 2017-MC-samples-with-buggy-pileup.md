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

## Plots

Here are plots of the buggy PU (blue), fixed (red), and what they should be (black dashed) according to python config, both in linear & log y scale.

![pu_comparison](https://user-images.githubusercontent.com/3728382/76212097-03215d00-6208-11ea-9373-954f2367106f.png)
![pu_comparison_logY](https://user-images.githubusercontent.com/3728382/76212106-061c4d80-6208-11ea-9167-d003b2309bcd.png)

Here are all the individual QCD Pt binned samples. So you can see they fall into 2 distinct groups of fixed, and buggy. Again both linear & log Y scales.

![pu_comparison_qcd](https://user-images.githubusercontent.com/3728382/76212112-074d7a80-6208-11ea-8b83-7559d314ab44.png)
![pu_comparison_qcd_logY](https://user-images.githubusercontent.com/3728382/76212115-09173e00-6208-11ea-9a98-811268ba7347.png)

References:

- https://hypernews.cern.ch/HyperNews/CMS/get/prep-ops/5479.html
- https://indico.cern.ch/event/800050/contributions/3324577/attachments/1803847/2943072/19-02-28_News_PPD.pdf