If you followed the tutorial about the [Orthanc plugin development](https://github.com/mbarnig/RadioLogic/wiki/NanoPlugin),
you know how to build the RadioLogicCreator plugin. The building process is similar.

If your RadioLogicDevelopment Docker container is still running, you can attach it to your terminal
with the command

```sh
docker attach RadioLogicDevelopment
```

If the container was stopped, you must first restart it with the command

```sh
docker restart RadioLogicDevelopment
```
 If the container was deleted, you must create and run a new one with the command

 ```sh
 docker container run -it --name RadioLogicDevelopment clean-snapshot /bin/bash
 ```

 If you never committed the clean-snapshot Docker image, you will find in
 [lesson 6](https://github.com/mbarnig/RadioLogic/wiki/Run-Docker-Container) tips how
 to download this image from the Docker Hub.

 ```sh
 docker pull mbarnig/radiologic-development
docker container run -it --name RadioLogicDevelopment mbarnig/radiologic-development /bin/bash
 ```

 If you have successfully logged-in into your development container with your SSH-Terminal
 (see [lesson 1](https://github.com/mbarnig/RadioLogic/wiki/Docker-Interface)), you must
 first check that you are located at root in the container and enter the following commands:

```sh
cd /
mkdir RadioLogicCreator
cd RadioLogicCreator
wget https://raw.githubusercontent.com/mbarnig/RadioLogic/master/RadioLogicCreator/radiologiccreator.zip
unzip radiologiccreator.zip
rm radiologiccreator.zip
cd RadioLogicCreator
mkdir Build
cd Build
cmake -DSTATIC_BUILD=ON -DCMAKE_BUILD_TYPE=Release ../
make
```

If the build process terminates successfully, you should copy the plugin library into the */radiologicarchive/plugins/*
folder of your host.

```sh
docker cp RadioLogicDevelopment:/RadioLogicCreator/Build/libRadioLogicCreator.so /volume1/radiologicarchive/plugins/libRadioLogicCreator.so
```

You must also add the content of the */RadioLogicCreator/WebApplication/* folder into the */radiologicarchive/serve-folders/*
folder of your host. Download the file [radiologiccreatorwebapplication](https://raw.githubusercontent.com/mbarnig/RadioLogic/master/RadioLogicCreator/radiologiccreatorwebapplication.zip)
to your desktop, then upload it with the Synology File Station to your diskstation in the related folder, extract the content with
the pop-up menu in the File Station and check that all the following files are listed.

* [radiologicarchive.html](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicCreator/WebApplication/radiologiccreator.html)
* favicon.ico
* js/[radiologicarchive.js](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicCreator/WebApplication/js/radiologiccreator.js)
* js/jquery.mobile.simpledialog2.js
* css[/radiologicarchive.css](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicCreator/WebApplication/css/radiologiccreator.css)
* css/jquery.mobile.simpledialog.min.css
* images/ajax-loder.gif

Don't forget to delete the zip file from the folder after the successful extraction.

Now we can restart our [RadioLogicArchive](https://github.com/mbarnig/RadioLogic/wiki/Run-Docker-Container)
container with the RadioLogicCreator plugin. 

![RadioLogicCreator plugin](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/radiologic-plugins.jpg)
