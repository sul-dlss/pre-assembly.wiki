## Overview of Basic Workflow
1. Contact the Accessioning Manager to make sure that you have the appropriate permissions to use this application and have received training
2. Register your content in Argo before beginning work in this application [[see Argo registration instructions](https://consul.stanford.edu/display/DLSSDOCS/Argo+-+Registration+Form+User+Documentation)]
3. Stage the content on one of the storage servers available for accessioning work [[content mount paths](https://consul.stanford.edu/display/CollAcc/Content+Mount+Paths)]
4. Create a manifest for your content
5. Go to https://sul-preassembly-prod.stanford.edu
6. Run the Discovery Report
7. If errors are uncovered in the report, correct those and run the Discovery Report again (repeat until there are no errors being reported)
8. Run the preassembly job
9. Monitor to completion in Argo

## Detailed Step-By-Step Instructions
1. In order to have access to the Preassembly Application, you'll need to be a member of the appropriate Stanford workgroup. To become a member of the accessioning workgroup, please email dlss-accessioning-team@lists.stanford.edu with your name and SUNet ID, department within the library, and reason for needing access to the application. You will also need workgroup access to Argo, so if you do not already have that please specify that.

2. All content to be accessioned through this application must already be registered in Argo. There are detailed instructions for that process [[elsewhere](https://consul.stanford.edu/display/DLSSDOCS/Argo+-+Registration+Form+User+Documentation)]. 

3. Content that is going to be staged with this application needs to be made available on storage mount to which the accessioning system has access. The full list of storage mounts for accessioning can be found at [[content mount paths](https://consul.stanford.edu/display/CollAcc/Content+Mount+Paths)].

 There is only one supported method for staging of content on these storage mounts, and all projects (regardless of whether they are image, book, or media projects) should follow this pattern:
`/{stagingMount}/{projectFolder}/{content}/`

 And within each content folder, every object should have its own sub-folder (in the example below, these are named by druid - and each sub-folder can contain one or many files in a flat directory structure).

```
/{stagingMount}/{projectFolder}/{content}/
├── jh486mk1405
│   └── ErbWE.tif
├── manifest.csv
├── mw438sy2326
│   └── AkremiF.tif
├── sv928qy8859
│   └── BerrySmithJ.tif
├── vb063xr4527
│   └── RoachJM.tif
├── vz805mb3344
│   └── ShillinglawDT.tif
├── ww805gw8199
│   └── RobertsCE.tif
└── yg789dz9935
    └── RobertsCET.tif
```

4. In addition to the object sub-folders, every content directory must contain a _manifest.csv_ file with two columns with the column headings: druid | object . An example would be:

```  
  druid,object
  mw438sy2326,mw438sy2326
  sv928qy8859,sv928qy8859
  jh486mk1405,jh486mk1405
  vb063xr4527,vb063xr4527
  ww805gw8199,ww805gw8199
  yg789dz9935,yg789dz9935
  vz805mb3344,vz805mb3344
```

The druid column contains the druid for each object, while the object column contains the name of the object sub-folder associated with that druid. In this example, since the folders are named with the druid, it looks a little confusing. To be more generic about it, the model is:

```  
  druid,object
  {druid},{folderName}
  {druid},{folderName}
```
5. The application user interface:


## Advanced Uses