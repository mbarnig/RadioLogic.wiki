The shared data between the host and the container is presented below:  
  
### Configuration 
The *config* folder should contain 3 files:

* [radiologicarchive.json](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicArchive/config/radiologicarchive.json)
* [radiologic-dictionary.json](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicArchive/config/radiologic-dictionary.json)
* [radiologic-metadata.json](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicArchive/config/radiologic-metadata.json)  

The following screenshot shows the the first lines of the *radiologicarchive.json* file. The comments are highlighted red because [comments in JSON are not supported](https://stackoverflow.com/questions/244777/can-comments-be-used-in-json) and therefore the code is not valid JSON. The comments are added to help users with the configuration (see thread [Orthanc Json contains comment](https://groups.google.com/forum/#!searchin/orthanc-users/configuration$20comments%7Csort:date/orthanc-users/_w0f4xd_X00/-wxOOpAbAQAJ) in the Orthanc user forum). 

![red-syntax-json](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/red-syntax-json.jpg)

The 3 files are included in the current repository in the folder */RadioLogicArchive/config*. If your platform is different from a Synology diskstation, you must eventually adapt the file *radiologicarchive.json* to your specific requirements. To upload these files to the diskstation you must first download the current repository to your computer, extract the files from the zip archive and use the File Station to upload the files in the related folder.

![file-upload](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/file-upload.jpg)

### Storage
The *OrthancStorage* folder should contain initially two DICOM files:

`radiologic-observation-template.dcm` and `radiologic-answer-template.dcm`   

To start the *RadioLogicArchive* with these two files we need the following [SQlite](https://www.sqlite.org/index.html) files and folders:   
    
* DICOM files and metadata saved in sub-folders with names formed by two hexadecimal digits
* index
* index-shm
* index-wal

These files are included in the current repository in the folder */RadioLogicArchive/storage* as zipped file [orthanc-storage.zip](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicArchive/storage/orthanc-storage.zip). Upload this file to the diskstation in the related folder and extract the content with the pop-up menu in the Synology File Station. Don't forget to delete the zip file from the folder after the successful extraction.

![file-upload](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/orthanc-storage-2.jpg)

### Plugins
The *plugins* folder should contain initially the *libServeFolders.so* file to serve the content included in the folder named `Serve-Folders`. This plugin file will be compiled during the Orthanc build process. You are free to add additional plugins from the Orthanc or Osimis websites. 

### Serve-Folders
The *serve-folders* should contain initially the following files and folders:

* [welcome.html](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicArchive/serve-folders/welcome.html)
* favicon.ico
* [welcome.js](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicArchive/serve-folders/welcome.js)
* [welcome.css](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicArchive/serve-folders/welcome.css)
* [images/ajax-loader.gif](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicArchive/serve-folders/images/ajax-loader.gif)

This welcome animation is an adaptation from [Google Instant Launch](https://www.google.com/doodles/google-instant-launch), the Google doodle displayed on September 6, 2010.

![radiologic-dots](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/radiologic-dots.jpg)

These files are included in the current repository in the folder */RadioLogicArchive/serve-folders* as zipped file [welcome.zip](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicArchive/serve-folders/welcome.zip). Upload this file to the diskstation in the related folder and extract the content with the pop-up menu in the Synology File Station. Don't forget to delete the zip file from the folder after the successful extraction.

We are now ready to [build the Orthanc server](https://github.com/mbarnig/RadioLogic/wiki/Orthanc-Build).
 