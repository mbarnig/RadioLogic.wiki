To build the Orthanc server, we will first create a new Docker container from a basic Linux image, add all required development tools and import the Orthanc source code from the [Bitbucket Orthanc repository](https://bitbucket.org/sjodogne/orthanc/src/default/).

To start, we open our SSL client to enter the Docker environment. For this lesson I use my MacBook, but you can do the same things with PuTTY or another SSL terminal. We enter the following commands step by step.

### Login
`ssh -l myname -p xx 192.168.178.101`   

`sudo su -`  

Be aware that you must replace *myname* with *your name* and my port-number xx and IP-address with your own values.

### Docker Image
With the command

`docker pull debian`  

we download a basic Linux image from the public DockerHub to our local Docker image store on the diskstation.
  
### Docker Container
With the command    

`docker container run -i -t --name debian-container debian /bin/bash`  

we create and start (run) a new container in interactive (-i) terminal (-t) mode with the name *debian-container* from the *debian* Docker image. The flags -i and -t can be combined to -it. 
 
### Linux Libraries
With the following commands we install all required development tools into the container. These tools are free shared Linux libraries downloaded automatically from public repositories. To explain this process in simple words is out of scope of the present small tutorial. If you scroll through the messages displayed in your terminal, where you run the commands, you get however an idea of the complex and wonderful world of the Linux community. 

To download the package lists from the repositories and to get information on the newest versions of packages and their dependencies, first run the command    

`apt-get  update`   

To download and install the packages run the second command. **apt-get install -y** up to **bzip2** is a single line command. Copy the full sequence, paste it into the SSL shell and press the `Enter` key to launch the installation process.

`apt-get install -y \`    
`build-essential \`    
`cmake \`    
`mercurial \`    
`git \`    
`wget \`    
`unzip \`    
`uuid-dev \`    
`libcurl4-openssl-dev \`    
`liblua5.1-0-dev \`    
`libgtest-dev \`    
`libpng-dev \`    
`libjpeg-dev \`    
`libsqlite3-dev \`    
`libssl-dev \`    
`zlib1g-dev \`    
`libdcmtk2-dev \`    
`libboost-all-dev \`    
`libwrap0-dev \`    
`libjsoncpp-dev \`    
`libpugixml-dev \`  
`nano \`     
`bzip2`  

The installation time depends on the speed of your Internet connection. I have an Internet fiber connection [BAMBOO M](https://www.post.lu/en/particuliers/bamboo/offres) from POST Luxembourg with 500 Mbit/s download speed, which is quite comfortable.  

![scrolling](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/scrolling-through.png)

## Orthanc Source-Code
The Orthanc source code is located in a [BitBucket repository](https://bitbucket.org/sjodogne/orthanc/src/default/). In the top right corner of the BitBucket webpage is a button named `Clone` which shows the related URL.

![bitbucket](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/bitbucket.png)

The Orthanc releases are [managed with tags and branches](https://book.mercurial-scm.org/read/branch). We use the mainline version which is the default branch.

To download and configure the latest version of the Orthanc source-code, run the following commands at root, line by line:

```sh   
mkdir orthanc     
cd orthanc     
hg clone https://bitbucket.org/sjodogne/orthanc Orthanc    
mkdir OrthancBuild    
mkdir plugins   
mkdir config   
mkdir OrthancStore    
mkdir serve-folders  
```   

I hope you have learned meanwhile some stuff to understand what happened above. We created and entered a folder *orthanc*, cloned the repository  with the Orthanc source code from BitBucket inside a new folder *Orthanc* and created four folders with the same name as the folders created in [lesson 3](https://github.com/mbarnig/RadioLogic/wiki/Union-File-System). It's not required to use the same names, but it's convenient when starting later a container with the -v (or `--volume`) flags.

## Make Orthanc   
 
To compile the latest version of Orthanc, run the following commands at root, line by line:

```sh
cd OrthancBuild   
cmake -DSTATIC_BUILD=ON -DCMAKE_BUILD_TYPE=Release ../Orthanc   
make 
```  

![orthanc-cmake](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/build-cmake.png)

The second command *cmake* takes a few minutes, but the *make* process takes longer. Time for a cup of coffee.

![build-files](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/build-files.png)

![build-success](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/build-success.png)

The successful completion of the build process generates 3 targets: 

* executable **Orthanc** 
* executable **UnitTests** 
* plugin **libServeFolders.so**

## Check Results
After the successful building of the Orthanc server it's wise to look at the content of the */orthanc* directory. Hopefully we will find the following folders:    

* Orthanc
* OrthancBuild
* config
* OrthancStorage
* plugins
* serve-folders

![orthanc-folder-content](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/orthanc-folder-content.png)

The */Orthanc* folder contains the source code of the server. The */OrthancBuild* folder contains the executable **Orthanc**, the **libServeFolders.so** plugin and several system libraries and build files. 

Let's take a closer look at the Orthanc executable. It has a size of 14,4 MBytes and has no dependencies to external libraries. The cmake flag `-DSTATIC_BUILD=ON` specifies to build the target as a stand-alone program.

In the next step we will copy the *libServeFolders.so* file to the shared folder */radiologicarchive/plugins* in the Synology file-system with the `docker cp` command. To do this we must first exit the running container. This can be done with `Ctrl d`. The container confirms with an exit message. Then we run the command   

```sh
docker cp debian-container:/orthanc/OrthancBuild/libServeFolders.so.mainline /volume1/radiologicarchive/plugins/libServeFolders.so  
```  

We use the file *libServeFolders.so.mainline* as source because the *libServeFolders.so* file is an alias. We can check with the Synology File Station that the file has been copied as expected into the */RadioLogicArchive/plugins* folder.

We have now a stopped Docker container **debian-container** which contains the needed executables to launch the RadioLogicArchive. In the next lesson we will commit a [snapshot image](https://github.com/mbarnig/RadioLogic/wiki/Commit-Docker-Image) from this container.