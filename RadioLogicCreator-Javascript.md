[JavaScript](https://www.w3schools.com/js/) is the programming language of HTML and the Web. 

The [radiologiccreator.html](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicCreator/WebApplication/radiologiccreator.html) document uses four javascript files:

* jquery-1.11.1.min.js
* jquery.mobile-1.4.5.min.js
* jquery.mobile.simpledialog2.js
* [radiologiccreator.js](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicCreator/WebApplication/js/radiologiccreator.js)

All four files are located in the folder */RadioLogicCreator/WebApplication/js/*.

The file jquery-1.11.1.min.js is a minimized system file provided by [jQuery](https://jquery.com). The files *jquery.mobile-1.4.5.min.js* and *jquery.mobile.simpledialog2.js* are system files provided by [jQuery Mobile](https://jquerymobile.com). The first two files are downloaded from the jQuery websites with the HTML code lines

`<script src="https://code.jquery.com/jquery-1.11.1.min.js"></script>`      
 
`<script src="https://code.jquery.com/mobile/1.4.5/jquery.mobile-1.4.5.min.js"></script>`    

The [radiologiccreator.js](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicCreator/WebApplication/js/radiologiccreator.js) is located in the folder */RadioLogicCreator/WebApplication/js/*.

The Javascript code is divided in the following parts:

* Initilization & Navigation
* Observation picture functions
* Answer picture functions
* DICOM files functions
* Validation
* Submission
* StartJob
* Logging

### Initialization & Navigation

* definition of global variables
* jQuery document settings
* check of window.location.hash
* function clearInputFields()
* function updateMessagePanel(message)
* function showjobs()
* function orthanc()
* function yyyymmdd()

### Observation picture functions

* $('#chooseObservationFile').click(function()
* $('#observationImage').change(function() 
* async function createObservationDicomFile(patientName)
* function displayAsImage3(file, containerid)
* function b64EncodeUnicode(str)

### Answer picture functions

* $('#chooseAnswerFile').click(function()
* $('#answerImage').change(function()
* async function createAnswerDicomFile(patientName)
* function scrambleAnswerImage(canvas, key)
* function displayAsImage3(file, containerid)
* var LCG = (function()
* var ImageScrambler = (function()
* function b64EncodeUnicode(str)

### DICOM files functions

* $('#chooseDicomFolder').click(function()
* $('#dicom-files-stored').click(function()
* $('#dicom-files-upload').click(function() 
* async function getDicomInstancesListFromServer(dicomType, dicomId)
* readAndUploadDicomFiles(file)
* makeDicomFileList()
* function fillDicomInstancesList(item, index)
* async function scanFiles(item, container)
* async function getFile(fileEntry)
* dropzone.addEventListener("dragover", function(event)
* dropzone.addEventListener("drop", function(event)

### Validation

* function validation()

### Submission

* function enableSubmission()
* function submission()

### StartJob

* async function startRadioLogicCreationJob()
* function startFailure()

### Logging

* function UserException(message) 

The code has been tested with [jshint esversion: 8](https://jshint.com). The open-source code taken from other authors is marked with comments inside the script [radiologiccreator.js](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicCreator/WebApplication/js/radiologiccreator.js). 

In the [next chapter](https://github.com/mbarnig/RadioLogic/wiki/Build-&-Run-RadioLogicCreator) we will see how to put all these files together and how to build and run the RadioLogicCreator.


