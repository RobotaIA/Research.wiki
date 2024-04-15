## To install Docker on Ubuntu:
### "_Install using the convenience script_" from https://docs.docker.com/engine/install/ubuntu/
1. `curl -fsSL https://get.docker.com -o get-docker.sh`
2. `sudo sh ./get-docker.sh`

### Postinstall - https://docs.docker.com/engine/install/linux-postinstall/
1. `sudo groupadd docker`
2. `sudo usermod -aG docker $USER`
3. `systemclt is-enabled docker #(you can stop here if the output is "enabled". Otherwise, you must do:)`
4. `sudo systemclt enable docker.service`
5.  `sudo systemclt enable containerd.service`

Reboot your system now

## Use the Docker command line - https://docs.docker.com/engine/reference/commandline/cli/:
### Docker Images
* docker image <>           #which allows us to interact with images
>* docker image ls (or docker images)                    #lists images running
>* docker image pull (or docker images) <name>:<tag>     #to download an image from a registry
>* docker image rm (or docker rmi) <name>                #to delete an image
>* docker image rm -f (or docker rmi) <name>             #to delete an image that has a container running
>* docker image build (or docker build) -t <image_name> <dockerfile_path> #to build an image based on a docker file

### Docker Containers
* docker container <>       #which allows us to interact with container
>* docker container run (or docker run) <name>:<tag>                     #to run an image as a container, but in the background
>* docker container run --name <container_name> <image_name>             #to run an image witha pre-defined name for the container
>* docker container run -it <name>:<tag>                                 #to run an image as a container, but allowing the use of the terminal
>* docker container run -it -v <absolute_path_source>:<absolute_path_container> <image_name> #to run an image as a container, having a folder shared between the computer and the container
>* docker container run -it --user <user_name> -v <absolute_path_source>:<absolute_path_container> <image_name> #to run an image as a container, having a folder shared between the computer and the container, and with a specific user
>* docker container ls (or docker ps)                                    #to list containers
>* docker ps -a                                                          #to list all containers, even the stopped ones
>* docker container stop <container_name>                                #to stop a container
>* docker container start -i <container name>                            #to start a container that has been stopped
>* docker container rm <container_name>                                  #to remove a certain container
>* docker container prune                                                #to remove all containers
>* docker container exec (or docker exec) -it <container_name> /bin/bash #to open a new terminal for the same container

## Reference
**Docker for Robotics** by Articulated Robotics -- https://www.youtube.com/playlist?list=PLunhqkrRNRhaqt0UfFxxC_oj7jscss2qe