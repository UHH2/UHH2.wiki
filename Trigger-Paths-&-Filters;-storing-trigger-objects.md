Finding info about the HLT triggers is not easy. One can use [ConfDB](https://cmsweb.cern.ch/confdb/) or [CMS WBM](https://cmswbm.cern.ch/cmsdb/servlet/RunSummary). However these are often slow or hard to navigate.

Instead, there is a dump of all HLT trigger paths & their modules here: https://github.com/UHH2/TriggerPaths

## `triggerObjects_sources` in NtupleWriter

The NtupleWriter has the ability to store the trigger object. To do so you need the **last** filter in the HLT path, and pass it to `triggerObjects_sources`.

You can find out the name of the filter using the repository above.

## Links

- https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideGlobalHLT
- https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideHltGetConfiguration (old)
