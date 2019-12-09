In the present tutorial lesson 10 we will develop our second Orthanc plugin for our RadioLogicArchive. 
The plugin scales a DICOM image to half-size when it is uploaded with a HTTP POST request. Here is the command to send a file to the archive:    

`curl -u username:password -X POST https://<orthanc-ip-address:8042>/instances/ --data-binary @test.dcm`  

![microplugin-curl](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/microplugin-curl.jpg)

When the RadioLogicArchive is run in `verbose` mode we should see the following information:   

![microplugin-logs](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/microplugin-logs.jpg)

In the **All patients** webpage two  instances have been added with the same Patient-, Study- and Series-UID.
The first instance contains the original image, the second the down-scaled image. The following figures show 
the related DICOM tags.

![original-echography](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/original-echography.jpg)

![scaled-echography](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/scaled-echography.jpg)

!!! work in progress ....

![echography](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/echography.jpg)

![microplugin-build](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/microplugin-build.jpg)

