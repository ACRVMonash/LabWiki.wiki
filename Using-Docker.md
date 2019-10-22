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
- `ctrl + p + q` lets you disconnect from a docker container without stopping it

### Housekeeping Tip
Try not to let a huge backlog of stopped containers build up. If you stop a container and don't anticipate using it again, best to `rm` it. You can use `docker ps -a` to list all stopped containers that have not been removed. Alternatively, the command `docker container prune` conveniently allows you to remove all stopped containers. 

## How do I use Docker images?
You can build your own custom docker image (with a Dockerfile), or you can use existing Docker images in the local image repository.

### Using an existing image
To use an existing image, initialise a Docker container and specify the image that you want from the list of Docker images in the repository. You can bring up a list of the existing images using the `docker images` command:

![](https://github.com/ACRVMonash/LabWiki/blob/master/Wiki%20Resources/Images/docker_images.png)

The basic command for initialising a Docker container from the list of Docker images is the following command: `nvidia-docker run <IMAGE_ID or REPOSITORY:TAG>`. There are optional useful arguments that can be added to this string:
- `-it` creates a Docker container that acts as an interactive process (like a shell) so that you can interact with it like a standard terminal
- `-v <src>:<dst>` performs virtual mapping from a <src> location on the server to a <dst> location within the Docker container. Some useful mappings to perform would be your `home` or `storage` folders (*i.e.* `-v /storage/<USERNAME>:/storage/<USERNAME>` `-v /home/<USERNAME>:/home/<USERNAME>`) 

Here is a typical Docker initialisation string you might want to use:
`docker run --runtime=nvidia -it --rm --shm-size=1g -v /storage/<USERNAME>:/storage/<USERNAME> -v /home/<USERNAME>:/home/<USERNAME> -v /etc/passwd:/etc/passwd -v /etc/group:/etc/group --user <USERID>:<USERID> --ulimit memlock=-1 --name <NAME FOR CONTAINER> <IMAGE ID OR NAME>`. You can query your `<USERID>` by using the command `echo $UID`.

### Building Docker Images
To build an image, you first need a Dockerfile. A Dockerfile specifies the OS version, CUDA version and installed packages in the docker image. You can find an example of a basic Dockerfile [here](https://github.com/ACRVMonash/LabWiki/blob/master/Wiki%20Resources/Images/Dockerfile.base). 

#### Creating a Dockerfile
You can customise the Dockerfile to include installations of whatever you need. 
- The `FROM` command retrieves the base image to start from (*e.g.* `FROM nvidia/cuda:9.1-cudnn7-devel-ubuntu16.04`). You can find the NVIDIA docker hub repository [here](https://hub.docker.com/u/nvidia).
- The `RUN` command allows you to run lines as you would in bash (*e.g.* `RUN pip install --upgrade pip`)

For example, to install PyTorch for Python3 to a docker image, add the following lines to the Dockerfile:
`RUN pip3 install torch torchvision`.

#### Building From a Dockerfile
Once you are done with your Dockerfile, you need to build a Docker image from it to add to the image repository. To do this, run the following command: `docker build --file <dockerfile> --tag <repository:tag> <path>`

`<dockerfile>` should be the Dockerfile you wish to build an image from, `<repository:tag>` should be the respective repository and tag you want to give to the image. This should add your Docker image to the image repository.

### Removing Docker Images
Sometimes you might create an image that you wish to remove from the local image repository. You can do this using the following command: `docker rmi <CONTAINER ID>`

#### Removing dangling Docker images
Sometimes a Docker image is not successfully built. In this case, using `docker images` will show images in the repository with the name and tag as `<none>`. In this case, you should delete these dangling images to ensure that the image repository on the server is clean using the following command: `docker rmi -f $(docker images -f "dangling=true" -q)`

### Committing an image
Each Docker container is an instance of the Docker image it is initialised from. As such, any changes you make to a Docker container will **not** be saved to its corresponding Docker image and will be discarded when the Docker container is destroyed. If you wish to commit any changes you within a Docker container, you need to commit these changes to a Docker image using the `commit` command.

Locate the container ID for the Docker container with the changes you wish to commit using the `docker ps` command. You can then commit this Docker container to an image using the following command: `docker commit <CONTAINER ID> <REPOSITORY:TAG>`

### Saving and Loading images
Docker images can also be saved and loaded from the local machine. This is useful for transferring images between servers and saves the time required for building the same Docker image from a Dockerfile. 

To save an image, use the `save` command: `docker save <IMAGE ID> > <IMAGE NAME>.tar. This will save your image as a local `.tar` file on the server.

To load an image, use the `load` command: `docker load < <IMAGEFILE>.tar.gz`, which should load the local image to the Docker image repository on the server.

## Killing a container
Should you get an error message to the tune of `docker: Error response from daemon: driver failed programming external connectivity on endpoint (some_crazy_jumble_of_random_letters): Bind for 0.0.0.0:XXXX failed: port is already allocated.`, then there is already an instance using the port that you would like to be forwarding to your local host. In this case, you should check who or what is using the port by typing `docker container ls`. If the docker on that port belongs to someone else, you must fall on your knees to them and beg them to get rid of the instance so that you can have it. Maybe offer them your kidney. Probably though, you'll see that the utter rotter hogging your port is actually just a past instance of you, in which case you can stop the container by typing `docker stop <CONTAINER ID>`. If you don't think you'll need to use the container again use `docker rm <CONTAINER ID>

## Reattaching to an existing container
Maybe you left your PC suspended overnight and now your SSH connection has dropped out. But when you look at the currently running containers, you see your instance from yesterday up and running. Just SSH back into the server rack and from there type `docker exec -it "id of running container" bash` to reconnect.

<!---## Updating your image
Recall that the philosophy of docker emphasises treating containers as disposable. If you want to "permanently" install packages and software, the best thing to do is update your image or create a new image, from which to create containers in the future. The steps for doing so can be found [here](https://github.com/ACRVMonash/LabWiki/wiki/Using-Docker).--->

# FAQ
**I need to install something in my docker container that requires root access, but I have to create the container as myself (i.e. not a root). What do I do?**<br/>
(Note: there may be better solutions, if so please update this answer). One way of getting around this is to connect with an existing container as (container) root, just for the purpose of installing what you need to install. You can do this with `docker exec -it -n root <CONTINER ID> bash`. Then you can run whatever you like (no need to sudo; you can just `apt-get install X`. Once you're done, you can exit; since there is (or should still be) a non-root connection to the container running bash, the container should remain in existence. Remember to `docker commit <CONTINER:TAG>` if you want to save the changes to the image.