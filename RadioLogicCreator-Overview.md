To introduce the plugin lets have a look at the user interface which is a HTML5/javascript webpage in the colors and style of the Orthanc explorer.

![radiologiccreator-home](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/radiologiccreator-home.jpg)

There is a a close similarity with the [RadioLogicCreator OS X tool](https://github.com/mbarnig/RadioLogic/wiki/RadioLogicCreator-for-Mac). The main difference is that all data is entered in one step.
 
By clicking the validation button, a quick check is done if all required informations have been provided. For example setting the name for the clinical case is mandatory, whereas the description for the case is optional. The validation function checks also if the entered data are relevant and plausible. When setting the correct diagnosis to 3 while the possible diagnosis field 3 is empty, an error is raised. When the validation is successful and the enabled Submit button is clicked, the Observation and Answer images are uploaded to the server with the REST API `/tools/create-dicom`  and the entered data is uploaded as JSON body to the server with the new registrated REST API `/ralo/startjob`.

To select the DICOM files to be part of the new clinical case, the recommended procedure is to do it with the standard Orthanc interface. The Orthanc exlorer javascript code is extended to add buttons in the webpages related to the different levels of the DICOM data model. A clinical case can be created with all instances associated to a patient, a study or a series, respectively with a single instance.

![create-clinical-case-patient](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/create-clinical-case-patient.jpg)

![create-clinical-case-series](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/create-clinical-case-series.jpg)

A second possibility is to upload the DICOM file from an external source. A recursive upload of files from a nested folder can be done by dragging and dropping the folder to the "drop zone" in the interface webpage.

![clinical-case-creation](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/clinical-case-creation.jpg)

A second difference between the old and new RadioLogicCreator interface is the removal of all checkboxes and radiobuttons to simplify the user interface. One new radiobutton has been added to switch between the source of the DICOM instances (stored or uploaded files).

When the HTTP POST request to start a job is successful, the user is redirected to the Orthanc jobs webpage to view the running job. The job can be paused or canceled. The user must not wait the completion of the job before creating an additional clinical case or launching another tasks, because jobs are executed asynchronously.

![running-job](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/running-radiologic-creator-job.jpg)

If we view the list of patients, we see that the original DICOM instances are unchanged. A new patient is created with the name specified for the clinical case and with a unique PatientID, prefixed with the term "radiologic-".

![patient-list](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/patient-list.jpg)

In the next chapter we will explore the C++ [plugin code](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicCreator/Plugin/Plugin.cpp).