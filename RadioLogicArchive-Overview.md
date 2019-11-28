# RadioLogicArchive Overview
RadioLogicArchive is the heart of the system, based on the Orthanc server and running in a Docker container on my Synology disk-station DS918+.

![diskstation](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/ds918.jpg)

Docker is a powerful solution for running software in a development or production environment. Docker is available for [Linux](https://docs.docker.com/install/linux/docker-ce/debian/), [Windows](https://docs.docker.com/docker-for-windows/), [OS X](https://docs.docker.com/docker-for-mac/), [Synology DSM](https://www.synology.com/en-global/dsm/feature/docker), [Raspberry Pi](https://dev.to/rohansawant/installing-docker-and-docker-compose-on-the-raspberry-pi-in-5-simple-steps-3mgl) and more platforms.

In the present [Wiki](https://github.com/mbarnig/Synology/wiki/2.1.--Docker-Interface) I will explain how to create a Docker image and run a Docker container for the RadioLogicArchive. 

Informations about Orthanc running in Docker are provided in the [OrthancBook](https://book.orthanc-server.com/users/docker.html). Free Docker images are hosted in the [DockerHub](https://hub.docker.com/u/jodogne/), the related DockerFiles are available on [GitHub](https://github.com/jodogne/OrthancDocker). Additional Docker images are published by [Osimis](https://osimis.atlassian.net/wiki/spaces/OKB/pages/26738689/How+to+use+osimis+orthanc+Docker+images), the commercial Orthanc partner.

You may ask why build a new Docker image if multiple Orthanc Docker images for all purposes are ready for use? One reason is that I need some specific features for the RadioLogicArchive. The main reason is however that I want to help non-technical users to better understand how to set up a complete small RadioLogic system on a Synology disk-station. Consider the present repository as a sort of tutorial. 

If you prefer to use a Windows or Mac computer or another [network-attached storage](https://en.wikipedia.org/wiki/Network-attached_storage) (NAS) instead of the Synology disk-station, you are also welcome. I will give some hints in the tutorial where you need to adapt the commands or configurations.

If you are interested, start with the [first lesson](https://github.com/mbarnig/RadioLogic/Docker-Interface). If you want to start running a RadioLogicArchive container without creating your own Docker image, you can skip the first 6 lessons and jump to [lesson 7](https://github.com/mbarnig/RadioLogic/Run-Container). 