# FPP 5.0 API Migration Documentation
With FPP 5.0, the FPP will be deprecating the fppjson.php and fppxml.php APIs.  Relevant end points will be ported to the REST api which is already documented on every FPP instance using /apihelp.php page. This document is being used to track progress.  Where known, this also describes where external systems like xLights or older multi-sync interfaces depend on the legacy end point.


## fppjson.php
| Old Endpoint| New End Point | Used Externally by |
| --- | --- | --- |
| getOutputProcessors | PENDING| NONE |
| setOutputProcessors | PENDING | NONE |
| getChannelOutputs | PENDING | xLights (ALL) |
| setChannelOutputs | PENDING | xLights (ALL) | 
| setUniverses | PENDING | NONE |
| getDNSInfo | PENDING | NONE |
| setDNSInfo|PENDING | TBD |
| getFPPDUptime|PENDING | TBD |
| applyInterfaceInfo|PENDING | TBD |
| getInterfaceInfo|PENDING | TBD |
| setInterfaceInfo|PENDING | TBD |
| getFPPSystems|PENDING | TBD |
| getFPPstatus|PENDING | TBD |
| getSetting|PENDING | TBD |
| setSetting|PENDING | TBD |
| startSequence|PENDING | TBD |
| stopSequence|PENDING | TBD |
| toggleSequencePause|PENDING | TBD |
| singleStepSequence|PENDING | TBD |
| singleStepSequenceBack|PENDING | TBD |
| getPlayListEntries|PENDING | TBD |
| getSequenceInfo|PENDING | TBD |
| getMediaDuration|PENDING | TBD |
| getFileSize|PENDING | TBD |
| copyFile|PENDING | TBD |
| renameFile|PENDING | TBD |
| getPluginSetting|PENDING | TBD |
| setPluginSetting|PENDING | TBD |
| getPluginJSON|PENDING | TBD |
| setPluginJSON|PENDING | TBD |
| saveScript|PENDING | TBD |
| setTestMode|PENDING | TBD |
| getTestMode|PENDING | TBD |
| setupExtGPIO|PENDING | TBD |
| extGPIO|PENDING | TBD |
| getSysInfo|PENDING | TBD |
| getHostNameInfo|PENDING | TBD |
| clearPersistentNetNames|PENDING | TBD |
| createPersistentNetNames|PENDING | TBD |
