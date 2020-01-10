# DICOM File Tools
## DICOM File Validator
My preferred tool to check if a DICOM file complies to the DICOM standard is [dciodvfy](https://www.dclunie.com/dicom3tools/dciodvfy.html). This command line tool is available for Linux, Mac and Windows. It's part of the open-source [dicom3tools package](https://www.dclunie.com/dicom3tools.html) created and maintained by [David A. Clunie](http://www.dclunie.com/index.html). He is a radiologist, medical informaticist, DICOM open source software author and editor of the DICOM standard. [David A. Clunie](https://www.linkedin.com/in/dclunie/) is currently an independent consultant and proprietor of [PixelMed Pblishing LLC](https://www.pixelmed.com/).

The synopsis of the tool is

`dciodvfy [ -profile profilename ] [ -describe ] [ -dump ] [ -v|verbose ] [ -filename ]`

Here is an example of a recent real DICOM file from an hospital in Luxembourg.

![dciodvfy](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/dciodvfy-1.jpg)

## DICOM File Dump
To inspect the content of a DICOM file you can use several free tools. The [dcdump](https://manpages.debian.org/unstable/dicom3tools/dcdump.1.en.html) program from the [dicom3tools package](https://www.dclunie.com/dicom3tools.html) is a good choice. A similar command line tool is [dcmdump](https://support.dcmtk.org/docs/dcmdump.html) from the Offis DICOM Toolkit [DCMTK](https://dicom.offis.de/dcmtk.php.en).

Osimis provides an [online demo](https://www.orthanc-server.com/external/wasm-dicom-parser/) to parse a DICOM file with DCMTK using WebAssembly. 

![dicom-dump-wasm](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/dicom-dump-wasm.jpg)

My preferred tool is the [online demo](https://rawgit.com/cornerstonejs/dicomParser/master/examples/dumpWithDataDictionary/index.html) from Chris Hafeys [Cornerstone DICOM Parser](https://github.com/cornerstonejs/dicomParser) which can be used in a web browser.

![dicom-dump-cornerstone-parser-1](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/dicom-dump-cornerstone-parser-1.jpg)

![dicom-dump-cornerstone-parser-2](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/dicom-dump-cornerstone-parser-2.jpg)


## DICOM File Editor
To modify, add or delete tags in a DICOM file, we need a DICOM editor. I tried several free and commercial DICOM editors. Most of them have problems when handling private tags. My preferred DICOM editor is the [DVTk editor](https://www.dvtk.org/). The current version is 5.0.2, released in 2017.

![dvtk-editor](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/dvtk-editor.jpg)

## Links
* [Profile David Clunie](https://peerj.com/DAC/)
* [DICOM Testing with DVTk](https://www.web3.lu/dicom-testing-with-dvtk/), by Marco Barnig
