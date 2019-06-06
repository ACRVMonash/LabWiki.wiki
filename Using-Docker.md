This guide assumes you have followed roughly the steps outlined in the page on [Running Code on the Servers](https://github.com/ACRVMonash/LabWiki/wiki/Running-Code-on-the-Servers). You should have a vague sense of what a docker image is, what a container is, and how to create a container from an image using the command in the Quick Start section. This page explains how to manage docker containers and images.

## Docker philosophy
The idea with Docker is that we want our images to be kept up to date and our containers to be disposable. Keeping a container alive or connecting to an existing container might be important in many situations, including where we have just spent time installing a package, or where important stuff (e.g. a trained model) is in RAM. However it's not good practice to keep containers for long periods of time; you can save models to disk and update images with newly installed packages.

## Getting Information
The most important basic commands with Docker are `docker image ls` and `docker container ls`. Each of these commands simply lists the stored local images or currently running containers respectively. In each case there will be a sequence of numbers on the leftmost column of the printout. This number is the image/container ID, and will be used if we want to interact with them for any reason.

## Containers; Running and Stopped
`docker container ls` (or `docker ps`) displays the running containers. 

A docker container will only remain running as long as some process is running inside it. Any container you create will be, by default, running, since you are starting bash within it. If you exit (e.g. by running the command `exit`) then the bash instance will cease and the container will stop.

You may (accidentally or on purpose) close the bash terminal inside the container, e.g. by closing the window. In this case, bash is still running inside, so the container will remain running too.

Some useful commands:
- `docker stop <CONTAINER ID>` - Stops a running container
- `docker start <CONTAINER ID>` - Starts a stopped container
- `docker exec -it <CONTAINER ID> bash` - Connects your terminal to a **running** container
- `docker rm <CONTAINER ID>` - Deletes a **stopped** container

### Housekeeping Tip
Try not to let a huge backlog of stopped containers build up. If you stop a container and don't anticipate using it again, best to `rm` it. You can use `docker ps -a` to list all stopped containers that have not been removed. Alternatively, the command `docker container prune` conveniently allows you to remove all stopped containers. 

## Images
You can create images through a dockerfile, by pulling them from the internet, and by using `docker commit`.
### Dockerfiles
I don't understand this; maybe talk to Alan or google it if you definitely want to do this
### Pulling from the internet (`docker pull`)
This is the process described in the [guide for running code](https://github.com/ACRVMonash/LabWiki/wiki/Running-Code). Simply find some docker image you want to use, e.g. on Docker Hub, and use `docker pull <image>`. 
### Creating images from containers (`docker commit`)
This is my favorite way to create images. Say you have a running container with some new packages installed. You can create an image from this container by using `docker commit <container ID> <image name>`. If you look at the images (`docker image ls`) you should see your new image with some tag (e.g. 'latest'). You can create a new container by using the same command as outlined in the code running guide:

`nvidia-docker run --shm-size=1g -v /etc/passwd:/etc/passwd -v /etc/group:/etc/group --user <USER NUMBER>:<USER NUMBER> -v <storage location you want to use on rack>:<storage location inside the docker container> --ulimit memlock=-1 -it -p <PORT NUMBER>:<PORT NUMBER> --ipc=host <your docker image>`

*e.g.*

`nvidia-docker run --shm-size=1g -v /etc/passwd:/etc/passwd -v /etc/group:/etc/group --user 1016:1016 -v home/gus:/home/gus --ulimit memlock=-1 -it -p 8888:8888 --ipc=host gusml:latest bash ./storage/setup.sh`