# FPP 5.0 API Migration Documentation
With FPP 5.0, the FPP will be deprecating the fppjson.php and fppxml.php APIs.  Relevant end points will be ported to the REST api which is already documented on every FPP instance using /apihelp.php page. This document is being used to track progress.  Where known, this also describes where external systems like xLights or older multi-sync interfaces depend on the legacy end point. Going forward, the follow conventions will be used for the REST API
* **GET** - Fetch value
* **PUT** - Update a value
* **POST** - Create new (or replace full)
* **DELETE** - Remove record 

## Conversion Status
* **NOT READY** : Will be replaced by not designed yet
* **PROPOSED** : New Endpoint Proposed
* **DESIGNED** : End point agreed to by dev team but not yet implemented.
* **API READY** : End point implemented, but UI not updated to use it everywhere.
* **COMPLETE** : New Endpoint in Master and FPP Endpoint updated to use it.


## fppjson.php
| Old Endpoint| New End Point | Used Externally by | Status | 
| --- | --- | --- | --- |
| getOutputProcessors | GET /api/outputProcessors| NONE | PROPOSED|
| setOutputProcessors | POST /api/outputProcessors (still full JSON) | NONE | PROPOSED |
| getChannelOutputs | GET /api/channelOutputs | xLights (ALL) | PROPOSED |
| setChannelOutputs | POST /api/channelOutputs (still full JSON) | xLights (ALL) | PROPOSED |
| setUniverses | Remove? Not sure why this can't be UI only| NONE | PROPOSED |
| getDNSInfo | GET /api/network/dns | NONE | PROPOSED  |
| setDNSInfo | POST /api/network/dns | NONE| PROPOSED |
| getFPPDUptime | Add to existing GET api/fppd/status | NONE | PROPOSED |
| applyInterfaceInfo | Remove - Force reboot instead | NONE| PROPOSED |
| getInterfaceInfo| GET /api/network/interface/:interface | NONE| PROPOSED  |
| setInterfaceInfo| POST /api/network/interface/:interface | NONE| PROPOSED  |
| getFPPSystems | Merge with Existing GET /api/fppd/multiSyncSystems | xLights (ALL), MultiSync (<5.0)| PROPOSED |
| getFPPstatus | GET /api/fppd/status | MultiSync (<5.0)???| API READY |
| getSetting|GET /api/settings/:SettingName| NONE| API READY |
| setSetting| POST /api/settings/:SettingName| xLights (ALL)| PROPOSED |
| startSequence | GET /api/sequence/:SequenceName/start/repeat <br/>(repeat is optional) | NONE| PROPOSED |
| stopSequence | GET /api/sequence/:SequenceName/stop | NONE| PROPOSED |
| toggleSequencePause | GET /api/sequence/:SequenceName/pause (also /resume) | NONE| PROPOSED |
| singleStepSequence| GET /api/sequence/:SequenceName/step <br/>(only valid when paused) | NONE| PROPOSED |
| singleStepSequenceBack| GET /api/sequence/:SequenceName/stepback <br/>(only valid when paused)| NONE| PROPOSED |
| getPlayListEntries | Enhance Existing GET /api/playlist/:PlaylistName/mergeSubs/fromMemory <br/> (mergeSubs and fromMemory are optional)| NONE| PROPOSED  |
| getSequenceInfo | Enhance GET /api/sequence/:SequenceName/meta | NONE| PROPOSED  |
| getMediaDuration | Existing GET /media/:MediaName/duration | NONE| PROPOSED  |
| getFileSize|GET /api/media/:MediaName/meta<br/>GET /api/sequence/:Name/meta (enhanced)<br/>GET /api/effect/:Name/meta| NONE| PROPOSED |
| copyFile|Depreciated (Only supported on Scripts Today)| NONE | PROPOSED |
| renameFile|GET /api/media/:MediaName/rename/:newName<br/>GET /api/sequence/:Name/rename/:newName (enhanced)<br/>GET /api/effect/:Name/rename/:newName <br/>GET /api/script/:Name/rename/:newName| NONE| PROPOSED |
| getPluginSetting | GET /api/plugin/:plugin/setting/:key | Plugins | PROPOSED  |
| setPluginSetting | POST /api/plugin/:plugin/setting/:key| Plugins | PROPOSED |
| getPluginJSON | GET /api/plugin/:plugin/json | Plugins | PROPOSED  |
| setPluginJSON | POST /api/plugin/:plugin/json | Plugins | PROPOSED  |
| saveScript | POST /api/script/:Name| NONE | PROPOSED |
| setTestMode | POST /api/testmode | NONE| PROPOSED  |
| getTestMode | GET /api/testmode | NONE| PROPOSED  |
| setupExtGPIO | POST /api/GPIO/:pin/mode | NONE| PROPOSED |
| extGPIO | POST /api/GPIO/:pin/ext/:mode | NONE| PROPOSED  |
| getSysInfo | Enhance GET /api/fppd/status| xLights(ALL) | PROPOSED   |
| getHostNameInfo | Enhance GET /api/fppd/status | NONE| PROPOSED   |
| clearPersistentNetNames | DELETE /api/network/presisentNames| NONE| PROPOSED  |
| createPersistentNetNames | POST /api/network/presisentNames | NONE| PROPOSED  |
