This guide assumes you have followed roughly the steps outlined in the page on [Running Code on the GPU Server](https://github.com/ACRVMonash/LabWiki/wiki/Running-Code). You should have a vague sense of what a docker image is, what a container is, and how to create a container from an image using the command in the Quick Start section. This page explains how to manage docker containers and images.

## Docker philosophy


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

## Housekeeping Tip
Try not to let a huge backlog of stopped containers build up. If you stop a container and don't anticipate using it again, best to `rm` it.