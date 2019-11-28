The Docker package on a Synology disk-station provides a powerful graphical user interface (GUI) with an integrated terminal to execute commands inside a container.  

![syno-docker-interface](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/syno-docker-interface.jpg)

This GUI is similar to [Kitematic](https://kitematic.com/) which is now part of the [Docker toolbox](https://docs.docker.com/toolbox/). Sometimes it can be useful to use the Docker command line instead of a GUI. This can de done with a [Secure Shell](https://en.wikipedia.org/wiki/Secure_Shell) (SSH).

For Windows we can use the free [PuTTY SSH and Telnet client](https://www.putty.org/).

![putty](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/putty.jpg)

We must enter the IP address of the disk-station in the local network and the port number for the SSH service. The default port number is 22.

To access the disk-station with an SSH client, we must first enable the SSH service in the Synology terminal configuration.

![terminal-syno](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/terminal-syno.jpg)

At the first access PuTTY displays a popup-window with a security alert.

![putty-security](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/putty-security.jpg)

Click **Yes** to trust the new key.

To enter the Docker system in the Synology disk-station manager we must enter the command 
  
`sudo su -` 

The user password must be entered a second time to confirm.   

![putty-terminal](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/putty-terminal.jpg)

We are now logged-in as **root** in the Synology OS and can enter [docker commands](https://docs.docker.com/engine/reference/commandline/docker/). A simple command to show the list of all local stored Docker images is     

`docker images`     
 
![docker-images](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/docker-images.jpg)

The same list can be viewed with the GUI.

![docker-images-gui](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/docker-images-gui.jpg)
On Mac computers a SSH client is integrated in the native terminal. To start enter the command     

`ssh -l <user-name> -p <port-number> <IP-address>`      

![mac-ssh](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/mac-ssl-security.png)

OS X displays also a security alert at the first visit, but without a simple **Yes** button to trust the service.  After settingt the correct key we can also login to the disk-station with the Mac terminal and run linux or docker commands.

![mac-terminal](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/mac-ssl-terminal-2.png)

By entering `cd /`, followed by `ls`, we can view the content of the disk-station at root.

In the [next lesson](https://github.com/mbarnig/RadioLogic/wiki/Union-File-System) we will get details about Docker images and introduce Docker volumes and shared folders.