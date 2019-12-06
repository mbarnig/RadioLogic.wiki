The [RadioLogicTools.cpp](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicCreator/Plugin/RadioLogicTools.cpp) file is located in the folder */RadioLogicCreator/Plugin/*, together with its associated header file [RadioLogicTools.h](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicCreator/Plugin/RadioLogicTools.cpp).

The RadioLogicTools code contains two small functions    

* void ParseJsonBody()
* bool LookupStringValue()

and a rather complex function 

`bool CompressAndScaleDicomImage()`.   

### CompressAndScaleDicomImage()
The function CompressAndScaleDicomImage() is called by the function [RadioLogicCreator::CustomizeClinicalCaseInstances()](https://github.com/mbarnig/RadioLogic/wiki/RadioLogicCreator.cpp) if the DICOM image is uncompressed. Otherwise the image is not scaled. The CompressAndScaleDicomImage() function does what its name says. If the width or height of the image exceeds 1024 pixels, the image is scaled with a system call to the Offis DCMTK tool `dcmscale`. Next the image is lossless compressed with a system call to Mathieu Malaterre's GDCM tool `gdcmconv --j2k` (JPEG2000 format). The compressed file is then stored to the Orthanc server and the CompressAndScaleDicomImage() function returns "true" if no error happened.

The binary versions of the DCMTK and GDCM tools are installed into the Docker container. It would be more elegant to compile the needed executables `dcmscale` and `gdcmconv` from the DCMTK and GDCM source code and embed them into the C++ RadioLogic code, instead of doing system calls, but this exceeds the goals of the project.

If an experienced C++ developer enjoys to take this challenge, he will be welcome.

Now it's time to see how to build the ugly C++ code to a workable Orthanc plugin. The instructions are in the [CMakeLists.txt](https://github.com/mbarnig/RadioLogic/wiki/RadioLogicCreator-CMakeLists.txt) file described in the next chapter.
