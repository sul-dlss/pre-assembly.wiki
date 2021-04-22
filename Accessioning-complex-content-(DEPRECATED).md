# THIS IS DEPRECATED.  SEE https://github.com/sul-dlss/pre-assembly/wiki/Accessioning-complex-content

### Accessioning complex content

The default settings for content types such as "book", "image", and "file" are appropriate for a large percentage of the content accessioned into SDR, but some content requires special handling. Complex content refers to any content where you need more granular control over how your files are organized within each object. 

To accession complex content, an additional manifest must be submitted along with the generic preassembly manifest.csv file. This manifest makes it possible to control:

- how files are grouped into resources*
- whether each file should be accessible from the Purl or only stored in preservation
- how resources are labeled
- the order in which resources appear in the viewer

\* definition of a resource: a resource is a grouping of files that all fill the same purpose. All files in an object must be part of at least one resource. Examples of resources are: 

- a single "video" resource in a media object may contain: the high-quality archival copy of a video plus the web-accessible streaming copy of the same video
- a single "page" resource in a book object may contain: the high-quality archival scan of a page, the web-accessible JP2 version of that scan, the OCR text from that page, and a PDF of a page


#### The media content type and media manifest

Currently, the only complex content type that Preassembly fully supports is the media content type, which is designed for audio and video content. Media content files must be grouped in a particular way in order to stream in Stanford's embed player:

- video files must be grouped into video resources
- audio files must be grouped into audio resources
- still image files, if not being used as video or audio thumbnails, must be grouped into image resources
- additional file types, such as PDFs, must be part of file resources

To accession media files with the appropriate content metadata to enable streaming, you must submit a file called the "media manifest": this file must be called `media_manifest.csv` and it must be located in the same folder as your general "manifest.csv".

The `media_manifest.csv` must be formatted as follows:

```csv
source_id,filename,label,sequence,publish,preserve,shelve,resource_type
[optional],filename,human-readable label,number,yes/no,yes/no,yes/no,video/audio/image/file/object
```

Please note that the second line of the CSV above is only providing a description of what data goes in which field. It should be taken out before submitting the CSV.

The fields are defined as follows

- **source_id**: the source id given at registration (this value is optional)
- **filename**: the name of the file. This filename must start with the druid (example: `bb001cc1234_filename.mp4`)
- **label**: a human-readable label for the resource: All files in the same resource must have the same label
- **sequence**: a number indicating the sequence in which the resources should be listed on the Purl, starting from 1
- **publish**: whether the filename should be listed on the Purl (yes/no)
- **preserve**: whether the file should be stored in preservation (yes/no)
- **shelve**: whether the file should be stored on the digital Stacks (yes/no)
- **resource_type**: the type that should be given to the resource: all files in the same resource must have the same resource_type


#### Example

A real-world example of a media_manifest matching https://purl.stanford.edu/mp830rp2787 is:

```csv
source_id,filename,label,sequence,publish,preserve,shelve,resource_type
,mp830rp2787_SC1473_s2_Hayman_Warren_Video_pm.mov,"Video file",1,no,yes,no,video
,mp830rp2787_SC1473_s2_Hayman_Warren_Video_sl.mp4,"Video file",1,yes,yes,yes,video
,mp830rp2787_SC1473_s2_Hayman_Warren_Video_thumb.jp2,"Video file",1,yes,yes,yes,video
,mp830rp2787_SC1473_s2_Hayman_Warren_Audio_pm.wav,"Audio file",2,no,yes,no,audio
,mp830rp2787_SC1473_s2_Hayman_Warren_Audio_sl.m4a,"Audio file",2,yes,yes,yes,audio
,mp830rp2787_SC1473_s2_Hayman_Warren_Release.pdf,"Release",3,no,yes,no,file
,mp830rp2787_SC1473_s2_Hayman_Warren_Transcript.pdf,"Transcript",4,yes,yes,yes,file
```

In this example you can see that:

- for the resource labeled "Video file"
  - its resource type is "video"
  - its sequence number is 1
  - it has three files
  - the MOV file is the high-quality archival copy and is stored only in preservation
  - the MP4 file is the streaming copy and is available on the Purl and stored in preservation
  - the JP2 file is the thumbnail that appears over the video player as the default image when the player loads
- for the resource labeled "Audio file"
  - its resource type is "audio"
  - its sequence number is 2
  - it has two files
  - the WAV file is the high-quality archival copy and is stored only in preservation
  - the M4A file is the streaming copy and is available on the Purl and stored in preservation
- for the resource labeled "Release"
  - its resource type is "file"
  - its sequence number is 3
  - it has only one file
  - this PDF is the release form and is stored only in preservation and so is not available to the public on the Purl
- for the resource labeled "Transcript"
  - its resource type is "file"
  - its sequence number is 4
  - it has only one file
  - this PDF is the transcript and is available on the Purl and stored in preservation

Note that this is only an example to describe how media accessioning works. Many combinations are possible, depending on the nature of your content. The media player requires at least one video or one audio resource but objects can be only video or only audio, and there can be more than one resource for each.

#### Accessioning media in batches

Media can be accessioned in batches. For a batch of druids, the media_manifest.csv must have a line for each file to be accessioned. This list must correspond to the list of druids in the manifest.csv

#### Discovery reports

Please run a discovery report before accessioning any media. The discovery report will help identify possible mismatches between the manifest CSVs and the files to be accessioned.
