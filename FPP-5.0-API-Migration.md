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
| extGPIO | POST /api/GPIO/:pin/ext/ (Mode is value) | NONE| PROPOSED  |
| getSysInfo | Enhance GET /api/fppd/status| xLights(ALL) | PROPOSED   |
| getHostNameInfo | Enhance GET /api/fppd/status | NONE| PROPOSED   |
| clearPersistentNetNames | DELETE /api/network/presisentNames| NONE| PROPOSED  |
| createPersistentNetNames | POST /api/network/presisentNames | NONE| PROPOSED  |



## fppxml.php
| Old Endpoint| New End Point | Used Externally by | Status | 
| --- | --- | --- | --- |
| changeGitBranch | POST /api/git/branch | TBD | NOT READY |
| cloneUniverse | _Move to GUI_ | TBD | NOT READY |
| deleteEffect | DELETE /api/effect/:Name | TBD | NOT READY |
| deleteEvent | DELETE /api/event/:Name | TBD | NOT READY |
| deleteFile | DELETE /api/media/:Name <br/> DELETE /api/image/:Name <br/> DELETE /api/script/:Name <br/>DELETE /api/logs/:Name| TBD | NOT READY |
| deleteUniverse | _Move to GUI_ | TBD | NOT READY |
| extGPIO | POST /api/GPIO/:pin/ext (mode is value) | TBD | NOT READY |
| getBridgeInputDelayBeforeBlack | GET /api/settings/:SettingName | TBD | NOT READY |
| getFiles | TBD | TBD | NOT READY |
| getFile | TBD | TBD | NOT READY |
| getFPPDmode | GET /api/fppd/status | TBD | NOT READY |
| getFPPstatus | GET /api/fppd/status | TBD | NOT READY |
| getGitOriginLog | TBD | TBD | NOT READY |
| getInterfaceInfo | TBD | TBD | NOT READY |
| getPixelnetDMXoutputs | TBD | TBD | NOT READY |
| getRunningEffects | TBD | TBD | NOT READY |
| getUniverseReceivedBytes | TBD | TBD | NOT READY |
| getUniverses | TBD | TBD | NOT READY |
| getVolume | TBD | TBD | NOT READY |
| getZip | TBD | TBD | NOT READY |
| gitStatus | TBD | TBD | NOT READY |
| installRemoteScript | TBD | TBD | NOT READY |
| isFPPDrunning | TBD | TBD | NOT READY |
| moveFile | TBD | TBD | NOT READY |
| playEffect | TBD | TBD | NOT READY |
| rebootPi | TBD | TBD | NOT READY |
| resetGit | TBD | TBD | NOT READY |
| restartFPPD | TBD | TBD | NOT READY |
| saveEvent | TBD | TBD | NOT READY |
| saveUSBDongle | TBD | TBD | NOT READY |
| setBridgeInputDelayBeforeBlack | TBD | TBD | NOT READY |
| setFPPDmode | TBD | TBD | NOT READY |
| setUniverseCount | TBD | TBD | NOT READY |
| setupExtGPIO | TBD | TBD | NOT READY |
| setVolume | TBD | TBD | NOT READY |
| shutdownPi | TBD | TBD | NOT READY |
| startFPPD | TBD | TBD | NOT READY |
| startPlaylist | TBD | TBD | NOT READY |
| stopEffectByName | TBD | TBD | NOT READY |
| stopEffect | TBD | TBD | NOT READY |
| stopFPPD | TBD | TBD | NOT READY |
| stopGracefullyAfterLoop | TBD | TBD | NOT READY |
| stopGracefully | TBD | TBD | NOT READY |
| stopNow | TBD | TBD | NOT READY |
| tailFile | TBD | TBD | NOT READY |
| triggerEvent | TBD | TBD | NOT READY |
| upgradeFPPVersion | TBD | TBD | NOT READY |
| viewReleaseNotes | TBD | TBD | NOT READY |
| viewRemoteScript | TBD | TBD | NOT READY |
