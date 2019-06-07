<!---This guide assumes you have followed roughly the steps outlined in the page on [Running Code on the Servers](https://github.com/ACRVMonash/LabWiki/wiki/Running-Code-on-the-Servers). You should have a vague sense of what a docker image is, what a container is, and how to create a container from an image using the command in the Quick Start section. This page explains how to manage Docker containers and images.--->

## What is Docker?
Docker is a system that allows you to have separate virtual-machine-like environments running on a computer at the same time. The point is for you to be able to run whatever OS, python version and/or packages you like without interfering with anyone else on the same computer. 

## Docker Philosophy
The idea with Docker is that we want our images to be kept up to date and our containers to be disposable. Keeping a container alive or connecting to an existing container might be important in many situations, including where we have just spent time installing a package, or where important stuff (e.g. a trained model) is in RAM. However, it's not good practice to keep containers for long periods of time; you can save models to disk and update images with newly installed packages.

## Getting Information
The most important basic commands with Docker are `docker image ls` (or `docker images`) and `docker container ls` (or `docker ps`). Each of these commands lists the images in the server's local repository or currently running containers respectively. In each case, there will be a sequence of numbers on the leftmost column of the printout. This number is the image/container ID, and will be used if we want to interact with them for any reason.

## Docker Containers: Running and Stopped
`docker container ls` (or `docker ps`) displays the running containers. 

A Docker container will only remain running as long as some process is running inside it. Any container you create will be, by default, running, since you are starting bash within it. If you exit (e.g. by running the command `exit`) then the bash instance will cease and the container will stop.

You may (accidentally or on purpose) close the bash terminal inside the container, e.g. by closing the window. In this case, bash is still running inside, so the container will remain running too.

Some useful commands:
- `docker stop <CONTAINER ID>` - Stops a running container
- `docker start <CONTAINER ID>` - Starts a stopped container
- `docker exec -it <CONTAINER ID> bash` - Connects your terminal to a **running** container
- `docker rm <CONTAINER ID>` - Deletes a **stopped** container

### Housekeeping Tip
Try not to let a huge backlog of stopped containers build up. If you stop a container and don't anticipate using it again, best to `rm` it. You can use `docker ps -a` to list all stopped containers that have not been removed. Alternatively, the command `docker container prune` conveniently allows you to remove all stopped containers. 

