## Using the Preassembly web form

Once your content is staged and ready for deposit, it's time to fill out [the Preassembly web form](https://sul-preassembly-prod.stanford.edu). The web form is how you start the actual deposit process. The information on the form tells the Preassembly application:

- what kind of content is being deposited
- how to process the files
- where to go to find the files (i.e. the staging location)

Accessioning is a two step process:

1. Fill out the form and start what's called a "discovery report" job.
    * This runs a set of checks with the goal of identifying potential problems with your accession.
    * The discovery report will flag errors that would cause problems in processing.
    * You should address any errors before moving on to run Preassembly.
2. After receiving an error-free discovery report, run a Preassembly job.
    * The Preassembly job is the job that actually sends files into the SDR.

Small Preassembly jobs, consisting of a few items and less than 1 GB of content, can finish in a matter of minutes. Large Preassembly jobs, consisting of hundreds or thousands of items and multiple terabytes of content, will run for days. You do not need to keep the application window open while discovery report and Preassembly jobs are running. Preassembly will email you when your jobs are complete.

***

## The Job Form

To prepare a job, supply the following information.

### Project name
* This must be unique for a specific user, but does not need to be universally unique. You will get an error if you have already submitted a job with an identical name.
* Project names cannot include spaces. The allowable characters are: A-Z, a-z, 0-9, hyphen and underscore.
* Hint: It's often easiest to use the accessioning ticket number for the Project Name. This makes it easier for the accessioning manager to track your job.

### Job type
* You must always start with the `Discovery Report` job type in order to make sure that your job is valid and able to be accessioned.
* Do not choose `Preassembly Run` without first running a discovery report. In most cases, you will not need to fill out the form again to run a Preassembly job. Instead, you will run it directly from the page where you view your discovery report.

### Content type
* `Image` is for any non-book-like image materials. Preassembly allows you to generate OCR for image items.
* `Book` is for book-like image materials. If you choose this option, the default viewer settings will show pairs of images side-by-side, instead of just one image at a time. Preassembly allows you to generate OCR for book items.
* `Document` is for PDF files. Preassembly allows you to generate OCR for PDF items, although the functionality is slightly different than for book/image (see "Document/PDF-specific fields" below).
* `File` is for a mix of file types, or for anything that should be displayed as a flat or hierarchical list of files.
* `Media` is for material that should be presented in the embedded streaming viewer (audio or video). Note that if you use the media content type, you must supply a [file manifest](https://github.com/sul-dlss/pre-assembly/wiki/Accessioning-complex-content).
* `3d` is for 3d objects.
* `Map` is for map objects and is essentially the same type as `image`, but without OCR options.
* `Webarchive Seed` is for web archive seed objects.

If your content doesn't easily fit into one of these categories, please consult with the SDR team before accessioning the content, either by posting in the #dlss-aaas Slack channel or by [emailing the Argo team](mailto:argo-feedback@lists.stanford.edu). You can also [read more about SDR content types](https://consul.stanford.edu/spaces/SDRdocs/pages/1614024576/Content+types+and+resource+types+in+SDR).

### Document/PDF-specific fields
If you have chosen `Document/PDF` as the content type, these questions will appear.

#### Do the PDF documents comply with accessibility standards? More info: [PDF accessibility](https://uit.stanford.edu/accessibility/guides/pdf).
Only answer Yes if the PDF has been remediated for accessibility using a tool such as Equidox or Adobe Acrobat. Otherwise, or if you are not sure, answer No.

#### Do you want to auto-generate OCR files for the PDF documents?
If you answered No to the previous question, this question will appear. Answer Yes if:
* You would like SDR to automatically perform OCR on the PDF.
* Your PDF contains typed or printed text.
* Your PDF does not already contain highlightable and searchable text (most PDFs created from websites or using word processing software will already contain this).

Note: PDF OCR is not currently searchable via the embedded viewer on purl and SearchWorks pages. In order to use the viewer search functionality, the PDF must be converted to images prior to Preassembly and accessioned using the Image or Book content type. Otherwise, users will be able to search only by using ctrl+F or by downloading the PDF first.

### Image- and Book-specific fields
If you have chosen `Image` or `Book` as the content type, these questions will appear:

#### Do you have OCR files for the images?
Only answer Yes if ALTO XML transcript files are present in your folder, and either:
* The files are enumerated in a file manifest with the `transcription` role, or
* There is one ALTO XML file per image, and each ALTO XML filename matches each image filename exactly. For example, if the image filename is `hr166dz6659_0001.tif`, the ALTO filename must be `hr166dz6659_0001.xml`.

#### Do the OCR files comply with accessibility standards?
If you have answered Yes to “Do you have OCR files for the images?”, this question will appear.
* Only answer Yes if the transcript files have been manually reviewed and corrected. If you answer Yes, the transcript files will not be overwritten in future cycles of OCR enhancement.
* Answer No if the files were automatically generated and not manually corrected.

#### Do you want to auto-generate OCR files for the images?
If you have answered No to “Do you have OCR files for the images?”, this question will appear. Answer Yes if:
* You would like SDR to automatically extract text from the images. 
* Your content contains a significant amount of typed or printed text. (See [more information about SDR OCR](https://consul.stanford.edu/spaces/SDR/pages/159318236/Enabling+full-text+search+with+OCR).)

**Note: Contact the SDR team if you have a batch of more than 100 items or 3 GB that you want to OCR.**

#### Content language
If you have answered Yes to “Do you want to auto-generate OCR files for the images?”, this question will appear.
* Choose up to eight languages for the printed or typed text in the images. 
* If you do not choose any languages, default settings of English, French, Spanish, German and Russian will be applied.
* Languages that are not currently supported include Arabic, Chinese, Hebrew, Japanese, Korean, and Persian. Please contact the SDR team if you have content in these languages that you would like to OCR.

### Staging location
The staging directory is the location where you put your files and manifest. (See [instructions for content staging](https://github.com/sul-dlss/pre-assembly/wiki/Content-Staging).) This location can be either a Globus link or a directory path to a shared mount.
* If your location is a directory path:
    * This will always take the form `/{storageMount}/{path to location of files and manifest}`.
    * Your `{storageMount}` value **must** be in the pre-approved list ([see Consul](https://consul.stanford.edu/spaces/SDR/pages/139636526/Content+mount+paths)).
* If your location is a Globus link:
    * Paste the link directly into the box.
    * If you are not sure how to find your link, [follow the instructions for copying a Globus link](https://github.com/sul-dlss/pre-assembly/wiki/Using-Globus-to-stage-files#copying-your-globus-link).

### Do you have a file manifest?
Answer Yes if you are supplying a [file manifest](https://github.com/sul-dlss/pre-assembly/wiki/Accessioning-complex-content) for complex items or for updates to existing items. **This question will not appear for media content, because you must always supply a file manifest for media content.**

### Preserve, Shelve, Publish settings
* `Default` uses the publish, shelve, and preserve settings that are appropriate to most Preassembly projects. These settings generally distinguish "access" files from "preservation master" files based on file type and only make the access files available on the Purl. Note that if using the media content type, you should use this setting; it will not affect the settings in your file_manifest.csv file.
* `Preserve=Yes, Shelve=Yes, Publish=Yes` will make all files in your Preassembly job available from the Purl as well as send them to preservation storage. Only use this setting if you know that the default settings will not be appropriate for your Preassembly job, and that all files in the job should be made available online. If in doubt about whether to use this setting, please contact the SDR team, either by posting in the #dlss-aaas Slack channel or by [emailing the team](mailto:argo-feedback@lists.stanford.edu).

### Submitting the form
Once you have filled out the form and clicked the Submit button to start a Discovery report job, the job will begin to run and will appear on the list in the right-hand `Recent jobs` column. Preassembly will send you an email when your job is complete. You can also return to the Preassembly application and check the status of your job by clicking on the link to the job. It is not necessary to keep the browser window open while the job runs.

The duration of a discovery report job depends largely on the total number of files in the job: a job with fewer than one thousand files should finish within minutes. Jobs with many thousands of files will take longer to complete.

## Typical settings for common types of content
See Consul for more detailed descriptions of [SDR content types](https://consul.stanford.edu/spaces/SDR/pages/1614024576/Content+types+and+resource+types+in+SDR).

### Book
`Book` accepts image files, which will be shown in the two-up image viewer.
* Content type: Book
* Do you have OCR files for the images?: No
* Do you want to auto-generate OCR files for the images?: Yes
* Content language: English
* Do you have a file manifest?: No unless you created a file_manifest.csv
* Preserve, Shelve, Publish settings: Default

### Document/PDF
`Document` accepts PDF files only.
* Content type: Document/PDF
* Do you have a file manifest? No unless you created a file_manifest.csv
* Preserve, Shelve, Publish settings: Default

### File
`File` accepts all files, which will be shown as a file list.
* Content type: File
* Do you have a file manifest? No unless you created a file_manifest.csv
* Preserve, Shelve, Publish settings: Default

### Image
`Image` accepts image files, which will be shown in the one-up image viewer.
* Content type: Image
* Do you have OCR files for the images?: No
* Do you want to auto-generate OCR files for the images?: Yes
* Content language: English, Spanish
* Do you have a file manifest? No unless you created a file_manifest.csv
* Preserve, Shelve, Publish settings: Default

### Map
`Map` accepts image files, which will be shown in the one-up image viewer.
* Content type: Map
* Do you have a file manifest? No unless you created a file_manifest.csv
* Preserve, Shelve, Publish settings: Default

### Media
`Media` is for streaming media, specifically audio and video, which will be shown in the media player. Image files may also be accessioned as part of a media object along with streaming media.
* Content type: Media
* Preserve, Shelve, Publish settings: Default
Note: there is no question about file manifests for media, but a file manifest is required.
