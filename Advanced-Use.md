### Advanced Use

#### Replacing Accessioned Content

The Preassembly Tool can also be used to remediate already-accessioned materials, in certain instances where *all* of the content is meant to be replaced entirely.

In order to do this: 

* prepare the content and manifest as before (making sure to match the existing druids to your content folders)
* run the Discovery Report as before
* BEFORE running the Preassembly Job, make sure that each druid to be reaccessioned is in a state where it has already been accessioned cleanly and is NOT already opened for versioning.
	* Pre-assembly will handle the versioning automatically when you reaccession content, so you should not use Argo to open the versions yourself.
	* If any of the objects you are reaccessioning are already open, you will need to close them before reaccessioning.
* If all these checks have passed, you are ready to run the Preassembly Job