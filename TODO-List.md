**TODO List**

This is a place to track TODO items in case people want to pick up and work on something.

v1.0 TODO List (most will move to the issue tracker as individual items once we're past v0.3.0)
* Channel Test UI screen (nothing fancy like xLights, mainly individual and group toggles.  this will use the memory mapped block functionality using a special block that includes all channels)
* Output drivers to match xLights list (just need LOR & D-Light I believe).
* On-the-fly conversion of uploaded sequence files or ability to convert via the web UI (already have a proof of concept of this working on the Pi using one xLights/Nutcracker .cpp file and a wrapper).
* GPIO input trigger support (WiringPi makes this easy, GPIO will trigger events with major ID 0, minor ID equals input trigger ID)
* Text-on-a-matrix plugin (ability to enter text via the UI and have it display on an element) (already have a proof of concept Perl script demoed at PacNW mini, needs to be fleshed out and fppmm updates)
* Ability to trigger remote video playback on a slave Pi (needs to honor RealmID and SlaveID and have a new command added to the remote protocol to fire a video.  also needs to keep master/slave video sync in mind)
* Fix the bugs mentioned on github.
* Reclaim master branch after v0.3.0 release: Sync stage back to master, Update scripts/startup to prevent v0.1.x systems from updating anymore, Change github to show master as main branch again, then: Dev branches off master, dev merge to master, master to stage, stage to release branches
* Write up Wiki page for code branch flow (ie, described above from master to stage to release) (this is being worked on by already)

Future TODO/Feature List
* Fill in the rest of this TODO list

