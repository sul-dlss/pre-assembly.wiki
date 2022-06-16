### Navigating the Discovery Report and Starting Accessioning

#### The Discovery Report

* When your discovery report has completed running, the system will email with you a link. Depending on the number of objects and files in your job, the report can take minutes or many hours to generate. Please wait for a job to complete before running it again - if you have questions about how long a report is taking to complete, please contact the Accessioning Manager who can help determine if something has gone awry.

* The email you receive will look something like this: [[https://raw.githubusercontent.com/wiki/sul-dlss/pre-assembly/images/Screenshot%202018-10-16%2015.53.52.png]]

* To see the results, you can either click the link in your email or click through to the results from the `Job History` column (click the job number): 
![Screen Shot 2022-06-16 at 11 14 29 AM](https://user-images.githubusercontent.com/47137/174138474-39032543-f3f3-433f-a3b5-41a941f8c20a.png)

* After clicking, you will be on the job result view: 
![Screen Shot 2022-06-16 at 11 14 44 AM](https://user-images.githubusercontent.com/47137/174138546-f3ff94cd-101f-46dd-ad0f-417afce67ae4.png)

* From this view, you can either immediately download the report by clicking on the `Download` link next to `Discovery Report`, or you can see more details about the job: 
![Screen Shot 2022-06-16 at 11 14 55 AM](https://user-images.githubusercontent.com/47137/174138608-ffb8febe-9507-4184-9646-03776719537a.png)

* The actual Discovery Report is, currently, a json file. Once you download the file, it is probably easiest to open it directly in your browser (Chrome and Firefox both have extensions that make it easy to view json files in a nicely formatted layout): [[https://raw.githubusercontent.com/wiki/sul-dlss/pre-assembly/images/Screenshot%202018-10-16%2015.49.22.png]]

* What you'll see in the report is a series of pieces of information about every object you want to accession. Of particular interest at this stage are any reported errors, the total file count for each object, and overall size (as in the example above). The report contains a summary of all of this information at the bottom, which is a quick way to see if particularly large jobs have any errors that you need to be concerned about: [[https://raw.githubusercontent.com/wiki/sul-dlss/pre-assembly/images/Screenshot%202018-10-16%2015.49.33.png]]

* In the example above, there are no errors, and we see how many and what type of files are being included in the run. We also get a sense of overall preservation storage size.

* If there ARE errors, please correct those and re-run the Discovery Report (choose the `New Discovery Report` option to re-run the report on the same project): 
![Screen Shot 2022-06-16 at 11 14 55 AM](https://user-images.githubusercontent.com/47137/174138608-ffb8febe-9507-4184-9646-03776719537a.png)

#### Starting Accessioning

* When you get to a point where the Discovery Report shows zero errors, it is time to `Run Preassembly`. Simply click the `Run Preassembly` button, which will start a background job which can take anywhere from minutes to days to complete, depending on the amount of content you're accessioning.

* As with the discovery report, you will get a system email when the Preassembly job is complete. It will look something like this: [[https://raw.githubusercontent.com/wiki/sul-dlss/pre-assembly/images/Screenshot%202018-10-16%2016.09.32.png]]

* You will be able to click through and view the log for the Preassembly job run as you did with the Discovery Report above. The report is fairly minimal: [[https://raw.githubusercontent.com/wiki/sul-dlss/pre-assembly/images/Screenshot%202018-10-16%2016.11.31.png]]

* But it does show you if there are any errors in a job. If you see any errors, please contact the Accessioning Manager to troubleshoot further.

* However, the easiest way to track the progress of your content at this point is in [Argo](https://argo.stanford.edu)

### More advanced monitoring

The system has background workers that are doing the jobs of discovery and pre-assembly for you. If you ever wonder why a job is taking a particularly long time you can visit: [https://sul-preassembly-prod.stanford.edu/resque/overview](https://sul-preassembly-prod.stanford.edu/resque/overview) . This page will show you how many workers are working, which jobs are in queue, and a long list of failed jobs as well.  The pre-assembly user interface will show the result of each job run, including if it has failed for some reason, so typically you will not have any need for this advanced monitoring. 