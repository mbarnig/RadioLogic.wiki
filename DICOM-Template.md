To embed the [Observation](https://github.com/mbarnig/RadioLogic/wiki/Observation-Picture) and [Answer](https://github.com/mbarnig/RadioLogic/wiki/Answer-Picture) pictures into DICOM instances, the straigthforward process would be to use the Orthanc REST API **/tools/create-dicom**. Unfortunately the creation of the needed private tags fails with this function. The related [Issue 140](https://bitbucket.org/sjodogne/orthanc/issues/140/modifying-private-tags-with-rest-api) was raised in May 2019 in the Orthanc Core issues tracker on Bitbucket. 

As a workaround, a system call to the **dcmodify** command of the [Offis DCM Toolkit]() was tested. Sadly inserting new private tags in a DICOM file with this tool also fails. Therefore a DICOM template with all required private tags was created and uploaded as protected study into the [RadioLogicArchive](https://github.com/mbarnig/RadioLogic/wiki/RadioLogicArchive-Overview).

![protected-template](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/protected-template.jpg)

The template consist of one study containing two series. Each series has one instance. The template name is 
RADIOLOGIC^OBSERVATION^ANSWER, the patient ID is "radiologic-4321".

The following two figures shows the metadata  and the image preview of the Observation instance:    

![observation-instance](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/observation-dicom-template.jpg)

![observation-preview](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/observation-preview2.jpg)

If we inspect the metadata of the Observation DICOM file we see the private tags starting with the *PrivateCreator* tag **(4321,0010)** named RadioLogic. Ten tags for possible diagnoses are listed after the private creator, followed by the *ScrambleKey* and the *ClinicalCaseAuthor* tags. All tags are empty. Inserting values into the existing empty private tags with the *dcmodify* command works as expected. The place-holder picture in the Observation DICOM file is replaced with the real Observation picture during the creation process. The content serves as model for the teacher editing this picture.

The next two figures shows the tags and the image preview of the Answer instance:   

![answer-instance](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/answer-dicom-template.jpg)

![answer-preview](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/answer-preview2.jpg)

In the Answer DICOM file we see also the private tags, starting with the *PrivateCreator* tag RadioLogic and followed by the *CorrectDiagnosis* and the *ClinicalcaseAuthor* tags. Again all tags are empty and will be filled later during the creation process.

In both DICOM files the SOP-, Series- and Study-InstanceUID's have the RadioLogic prefix `1.2.826.0.1.3680043.9.6278` which has been provided in June 2016 by [David Harvey](https://www.medicalconnections.co.uk/DaveHarvey), former Managing Director and founder of [Medical Connections Ltd](https://www.medicalconnections.co.uk/). The company continues to provide [free UID prefixes](https://www.medicalconnections.co.uk/FreeUID/) for for small and medium scale developers.