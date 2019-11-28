## Docker Images
Docker images are stored as series of read-only layers. When we start a container, Docker takes the read-only image and adds a read-write layer on top. If the running container modifies an existing file, the file is copied out of the underlying read-only layer and into the top-most read-write layer where the changes are applied. The version in the read-write layer hides the underlying file, but does not destroy it;  it still exists in the underlying layer. When a Docker container is deleted, relaunching the image will start a fresh container without any of the changes made in the previously running container; those changes are lost. Docker calls this combination of read-only layers with a read-write layer on top a [Union File System](https://www.terriblecode.com/blog/how-docker-images-work-union-file-systems-for-dummies/).

## Docker Volumes
In order to be able to make data persistent and also to share data, Docker uses the concept of volumes. Volumes are directories or files that are outside of the default Union File System and exist as normal directories and files on the host file-system. The association between the container file-system and the host file-system is done during the creation of a new container from a Docker image. This can be done with the -v flag in the command line or with the GUI.

## Shared Folder
For the RadioLogicArchive container we create a shared folder *radiologicarchive* in the Synology disk-station with the Synology File Station.

![shared-folder](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/shared-folder.jpg)

![shared-folder-overview](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/shared-folder-overview.jpg)

Inside the *radiologicarchive* folder we create 4 sub-folders with the Synology File Station:   

* config
* OrthancStorage
* plugins
* serve-folders

![shared-folder-content](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/shared-folder-content.jpg) 

In the [next step](https://github.com/mbarnig/RadioLogic/wiki/Shared-Data) we will deal with shared data and explore what files and folders to upload in the above 4 sub-folders. 

## Links
* https://blog.container-solutions.com/understanding-volumes-docker
