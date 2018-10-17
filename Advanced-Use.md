### Advanced Use

#### Replacing Accessioned Content

The Preassembly Tool can also be used to remediate already-accessioned materials, in certain instances where *all* of the content is meant to be replaced entirely.

In order to do this: 

* prepare the content and manifest as before (making sure to match the existing druids to your content folders)
* run the Discovery Report as before
* BEFORE running the Preassembly Job, you will need to update the versionMetadata datastream of your objects as follows:
	* From the object item view in Argo, open the versionMetadata datastream [[https://raw.githubusercontent.com/wiki/sul-dlss/pre-assembly/images/Screenshot%202018-10-17%20-16.18.40.png]]. [[https://raw.githubusercontent.com/wiki/sul-dlss/pre-assembly/images/Screenshot%202018-10-17%2016.18.59.png]]
	* You will need to edit the versionMetadata datastream by adding in a new version stanza (including the incrementally next higher versionId and tag for a major version, along with an explanatory note about why you're making the change).  [[https://raw.githubusercontent.com/wiki/sul-dlss/pre-assembly/images/Screenshot%202018-10-17%2016.20.34.png]]
	* After you click `Update Datastream` your object status will change to `Unknown` like this (may require reindexing): [[https://raw.githubusercontent.com/wiki/sul-dlss/pre-assembly/images/Screenshot%202018-10-17%2016.25.35.png]]
	* At that point, you are ready to run the Preassembly Job
	* Note: do not use the `Open for Modification` and `Close Version` buttons in Argo for this task.