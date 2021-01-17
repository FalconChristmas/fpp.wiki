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
| setDNSInfo|PENDING | NONE|
| getFPPDUptime|PENDING | MultiSync???|
| applyInterfaceInfo|PENDING | NONE|
| getInterfaceInfo|PENDING | NONE|
| setInterfaceInfo|PENDING | NONE|
| getFPPSystems|PENDING | xLights (ALL), MultiSync (<5.0)|
| getFPPstatus|PENDING | MultiSync (<5.0)???|
| getSetting|PENDING | NONE|
| setSetting|PENDING | xLights (ALL)|
| startSequence|PENDING | NONE|
| stopSequence|PENDING | NONE|
| toggleSequencePause|PENDING | NONE|
| singleStepSequence|PENDING | NONE|
| singleStepSequenceBack|PENDING | NONE|
| getPlayListEntries|PENDING | NONE|
| getSequenceInfo|PENDING | NONE|
| getMediaDuration|PENDING | NONE|
| getFileSize|PENDING | NONE|
| copyFile|PENDING | NONE |
| renameFile|PENDING | NONE|
| getPluginSetting|PENDING | TBD|
| setPluginSetting|PENDING | TBD|
| getPluginJSON|PENDING | TBD |
| setPluginJSON|PENDING | TBD |
| saveScript|PENDING | NONE|
| setTestMode|PENDING | NONE|
| getTestMode|PENDING | NONE|
| setupExtGPIO|PENDING | NONE|
| extGPIO|PENDING | NONE|
| getSysInfo|PENDING | xLlights(ALL) |
| getHostNameInfo|PENDING | NONE|
| clearPersistentNetNames|PENDING | NONE|
| createPersistentNetNames|PENDING | NONE|
