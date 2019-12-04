To embed the [Observation](https://github.com/mbarnig/RadioLogic/wiki/Observation-Picture) and [Answer](https://github.com/mbarnig/RadioLogic/wiki/Answer-Picture) pictures into DICOM instances, the straigthforward process would be to use the Orthanc REST API **/tools/create-dicom**. Unfortunately the creation of the needed private tags fails with this function. [Issue 140](https://bitbucket.org/sjodogne/orthanc/issues/140/modifying-private-tags-with-rest-api) was raised in May 2019 in the Orthanc Core issues tracker on Bitbucket. 

As a workaround, a system call to the **dcmodify** command of the [Offis DCM Toolkit]() was tested. Sadly inserting new private tags in a DICOM file with this tool also fails. Therefore a DICOM template with all required private tags was created and uploaded as protected study into the [RadioLogicArchive](https://github.com/mbarnig/RadioLogic/wiki/RadioLogicArchive-Overview).

![protected-template](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/protected-template.jpg)

The template consist of one study containing two series. Each series has one instance. The template name is 
RADIOLOGIC^OBSERVATION^ANSWER, the patient ID is "radiologic-4321".

The following two figures shows the metadata  and the image preview of the Observation instance:    

![observation-instance](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/observation-dicom-template.jpg)

![observation-preview](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/observation-preview2.jpg)

The next two figures shows the tags and the image preview of the Answer instance:   

![answer-instance](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/answer-dicom-template.jpg)

![answer-preview](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/answer-preview2.jpg)