For some mimetypes, the default behavior in the application is to preserve them only and not publish or shelve. This is true of .tiff files (because we preserve those and publish .jp2 derivatives instead), but it is also true of a wide variety of formats. There is a ticket for allowing better user control of publish and shelve behaviors (see [here](https://github.com/sul-dlss/pre-assembly/issues/440) ), but until that work is done, it is likely that there will be times that you have content that simply does not go through to the PURL.

How do you fix that? Well, it's a little complicated. This will be a two-part process:
1. Re-stage the content in the /dor/workspace
2. Update contentMetadata in Argo

## For step 1. Re-stage the content in the /dor/workspace
* First, log on to the preassembly server: `ssh preassembly@sul-preassembly-prod`
* Go to the /dor/workspace folder: `cd /dor/workspace`
* Make a new directory for your content: `mkdir -p /aa/123/bb/4567/aa123bb4567/content` (replacing the path with the characters from the druid you are updating)
* Copy all of the content for your object into that directory, from wherever it is currently staged. If you no longer have access to the source content, file an [SDRGET](https://consul.stanford.edu/display/DLSSDOCS/SDRGET) to retrieve it, or use Argo item view to download the files individually
* Once the files are in the /content directory you made above, it is time to go to Argo

## For step 2. Update contentMetadata in Argo
* From the Argo item view: `https://argo.stanford.edu/view/druid:{your_druid}`
* Open a new version for the object
* Click on the contentMetadata datastream and `edit contentMetadata`
* set `publish="yes"` and `shelve="yes"` for the files you want to have on the PURL
* Close the version
* This will send the object back through accessioning and will shelve and publish the files
