In addition to the object sub-folders, every content directory must contain a _manifest.csv_ file with two columns with the column headings: druid | object . An example would be:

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