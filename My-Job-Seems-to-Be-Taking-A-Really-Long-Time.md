At the time of writing, the Pre-Assembly app is not very good at reporting failed jobs through the interface. Sometimes, jobs just seem to linger. Below is an example of such a job. Note that the only indication we have that there _might_ be a problem is the `not complete` status:

[[https://raw.githubusercontent.com/wiki/sul-dlss/pre-assembly/images/Screenshot%202019-05-28%2016.04.47.png]]

The application has a job tracking system that can provide additional information about running and failed jobs which can be accessed by visiting: https://sul-preassembly-prod.stanford.edu/resque/overview

[[https://raw.githubusercontent.com/wiki/sul-dlss/pre-assembly/images/Screenshot%202019-05-28%2016.08.11.png]]

This will tell you if there are any jobs currently running and, if there are, you can click through to see if it is your job (click on the `x minutes ago` indicator on the far right in the `Processing` column):

[[https://raw.githubusercontent.com/wiki/sul-dlss/pre-assembly/images/Screenshot%202019-05-28%2016.13.18.png]]

If your job is no longer running, then you will want to check the list of "failed" jobs: https://sul-preassembly-prod.stanford.edu/resque/failed/discovery_report_failed (if a Discovery Report) or https://sul-preassembly-prod.stanford.edu/resque/failed/preassembly_failed (if a Preassembly Job). You can then navigate through the pages until you find your failing job. There, you will usually find some information that can help you determine why your job failed:

[[https://raw.githubusercontent.com/wiki/sul-dlss/pre-assembly/images/Screenshot%202019-05-28%2016.12.17.png]]

In this case, the two failed jobs were caused by a manifest that was lacking `druid` and `object` columns and by the inclusion of a filename `rename.csv` in the `druid` column of the manifest.

File names - specifically, [unacceptable characters in SDR file names](https://consul.stanford.edu/display/chimera/Character+set+constraints+for+SDR+file+names) - are another source of errors. Looking at the list of failed jobs, you might encounter such as: undefined method `fetch' for nil:NilClass. Check your file names for single quotes or spaces, especially if you are running a job "SMPL" style, which requires a separate file manifest.  

![fetch error message](<img width="757" alt="fetch_error" src="https://user-images.githubusercontent.com/1029087/59131409-293b6900-8927-11e9-84a0-2480dec64b96.png">)
