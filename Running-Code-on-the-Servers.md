## Basics

Once you've connected to the remote server using SSH, you can start running code. You have a few options here. You can:
- Write code on your local machine and run these scripts on the GPU rack
- Write code on the rack

Importantly though, you'll generally want to run your code in a way that doesn't interfere with others using the same rack. For this reason, you're going to want to run your code inside a docker container (or something similar).

## Docker Containers
### What is Docker?
Docker is a system that allows you to have separate virtual-machine-like environments running on a computer at the same time. The point is for you to be able to run whatever OS, python version and/or packages you like without interfering with anyone else on the same computer. 

#### High Level Explanation
At a high level, there are "images" which specify an OS version (e.g. Ubuntu 16.04), a CUDA version (e.g CUDA 9.0) and installed packages. From a chosen image you'll create a "container" which is an actual running environment which you can enter into, install stuff, run code, and destroy. In general, you want to keep containers reasonably disposable; if you intend to install something that you'll use over and over, save it back into the image.

#### How do I use Docker images?
You can build your own custom docker image (with a Dockerfile), or you can use existing Docker images in the local image repository. For a more in-depth tutorial on using Docker to run code on the servers, please refer [here](https://github.com/ACRVMonash/LabWiki/wiki/Using-Docker).

##### Using an existing image
To use an existing image, initialise a Docker container and specify the image that you want from the list of Docker images in the repository. You can bring up a list of the existing images using the `docker images` command:

![](https://github.com/ACRVMonash/LabWiki/blob/master/Wiki%20Resources/Images/docker_images.png)

The basic command for initialising a Docker container from the list of Docker images is the following command: `nvidia-docker run <IMAGE_ID or REPOSITORY:TAG>`. There are optional useful arguments that can be added to this string:
- `-it` creates a Docker container that acts as an interactive process (like a shell) so that you can interact with it like a standard terminal
- `-v <src>:<dst>` performs virtual mapping from a <src> location on the server to a <dst> location within the Docker container. Some useful mappings to perform would be your `home` or `storage` folders (*i.e.* `-v /storage/xxx:/storage/xxx` `-v /home/xxx:/home/xxx`, where `xxx` is your username) 

Here is a typical Docker initialisation string you might want to use:
`docker run --runtime=nvidia -it --rm --shm-size=1g -v /storage/xxx:/storage/xxx -v /home/xxx:/home/xxx -v /etc/passwd:/etc/passwd -v /etc/group:/etc/group --user yyyy:yyyy --ulimit memlock=-1`, where `xxx` is your username on the server and `yyyy` is your userid. You can find your userid by using the command `echo $UID`.

##### Building images
To build an image, you first need a Dockerfile. A Dockerfile specifies the OS version, CUDA version and installed packages in the docker image. You can find an example of a basic Dockerfile [here](https://github.com/ACRVMonash/LabWiki/blob/master/Wiki%20Resources/Images/Dockerfile.base). 

###### Creating a Dockerfile
You can customise the Dockerfile to include installations of whatever you need. 
- The `FROM` command retrieves the base image to start from (*e.g.* `FROM nvidia/cuda:9.1-cudnn7-devel-ubuntu16.04`)
- The `RUN` command allows you to run lines as you would in bash (*e.g.* `RUN pip install --upgrade pip`)

For example, to install PyTorch for Python3 to a docker image, add the following lines to the Dockerfile:
`RUN pip3 install torch torchvision`.

###### Building a Docker image
Once you are done with your Dockerfile, you need to build a Docker image from it to add to the image repository. To do this, run the following command: `docker build --file <dockerfile> --tag <repository:tag> <path>`

`<dockerfile>` should be the Dockerfile you wish to build an image from, `<repository:tag>` should be the respective repository and tag you want to give to the image. This should add your Docker image to the image repository.

###### Removing dangling Docker images
Sometimes a Docker image is not successfully built. In this case, using `docker images` will show images in the repository with the name and tag as `<none>`. In this case, you should delete these dangling images to ensure that the image repository on the server is clean using the following command: `docker rmi -f $(docker images -f "dangling=true" -q)`


## Gus' Quick Start Guide
In this section, we'll present a way you can connect to a docker environment in a way that will allow you to write and run code inside. In order to simplify the writing and running code part, we'll use a browser-based IDE called '[jupyter](https://github.com/ACRVMonash/LabWiki/wiki/Using-Jupyter)'.

![](https://github.com/ACRVMonash/LabWiki/blob/master/Wiki%20Resources/Images/running_code_1.png)

### Setup
These steps will only need to be performed once. 

1) Create an account for yourself on the GPU rack

2) Create a folder inside the GPU rack to store your code. You'll give docker access to this folder. I just create a folder in my home directory called 'storage'

3) Make sure you have some docker image. Some people create their own, but I think it's simpler to download a premade one with most of the things you'll need. One place you can obtain premade docker images for deep learning is here (https://github.com/ufoym/deepo). Note that a deepo image with ubuntu 16.04, python 3.6, jupyter, and all the main deep learning libraries should already be on the rack (ufoym/deepo:all-py36-jupyter). If you are happy to use this, there's no need to download anything!

4) Choose a port number. You'll use this to link from jupyter inside of the docker container through the GPU rack to your local machine. You can potentially use different numbers for these steps, but I find it simpler to choose one (e.g. 8888) that works for all stages. You'll need to choose one that nobody else in the lab is using on that GPU rack though. You can check what ports are used by docker containers by running the command 
`docker container ls` 
inside the GPU rack.

5) Find the number associated with your user account in `/etc/passwd` on the GPU rack. This is to link to the docker image, so that any processes you run show u as belonging to you. The easiest way to get this number is to run the following command from your home directory on the GPU rack: `grep -i '^<YOUR USERNAME>' ../../etc/passwd`. This should print any lines in the `passwd` file that begin with your username. E.g. for me this is <br/> `grep -i '^gus' ../../etc/passwd`<br/>Running this command prints out the following:<br/>`gus:x:1016:1018:,,,:/home/gus:/bin/bash`<br/>The first number following your username (1016 in my case) is the number you want. From now on we'll call this your \<USER NUMBER\>.

6) (Optional) Create a setup bash shell script that you'll run inside your container. This is a good way to temporarily install things that aren't included in the image, or to run other commands automatically. You'll need to create it inside the storage folder on the GPU rack that you intend to point the docker container to. 

### Steps

1) **SSH into the GPU rack**

2) **Run the following command (inside the rack):**<br/>
`nvidia-docker run --rm --shm-size=1g  -v /etc/passwd:/etc/passwd -v /etc/group:/etc/group --user <USER NUMBER>:<USER NUMBER> -v <storage location you want to use on rack>:<storage location inside the docker container> --ulimit memlock=-1 -it -p <PORT NUMBER>:<PORT NUMBER> --ipc=host <docker image>

, e.g. ufoym/deepo:all-py36-jupyter> [Optional] bash <your bash shell script>`<br/><br/>
**Note**:You can get an example `setup.sh` file [here](https://github.com/ACRVMonash/LabWiki/blob/master/Wiki%20Resources/Scripts/setup.sh))<br/><br/>
E.g.:<br/>
`nvidia-docker run --shm-size=128g  -v /etc/passwd:/etc/passwd -v /etc/group:/etc/group --user 1016:1016 -v home/gus:/home/gus --ulimit memlock=-1 -it -p 8888:8888 --ipc=host ufoym/deepo:all-py36-jupyter bash ./storage/setup.sh`<br/><br/>
To be clear here, the line `home/gus:/home/gus` maps the folder `/home/gus` on the server rack to a folder `/home/gus` that lives inside the docker container. Anything you put in this folder will be visible to both your profile on the rack as well as to the docker container.

3) **Run Jupyter**<br/>
`jupyter notebook --no-browser --ip=0.0.0.0 --port=<port number> --allow-root --NotebookApp.token=<password> --notebook-dir=<storage location inside the docker container>`<br/>
E.g.:<br/>
`jupyter notebook --no-browser --ip=0.0.0.0 --port=8888 --allow-root --NotebookApp.token=i_love_vin_diesel --notebook-dir='/storage'`<br/>
Note: You can also just put this line inside of your setup script to make things even faster

4) Start a browser and go to `http://twd-gx1.eng.monash.edu:<port number>/`. You can even do this from home, but you'll need to be connected to the Monash VPN. 
As an aside, if you are running docker containers that are *not* on the server racks here, you can always port forward from the sever to the local machine by typing `ssh -L <port number>:0.0.0.0:<port number> <ip address>` (so for example `ssh -L 8888:0.0.0.0:8888 130.194.248.70`) into a new terminal. Then you can type `http://localhost:<port number>` into your browser for the same result as the above instructions.

## Killing a container
Should you get an error message to the tune of `docker: Error response from daemon: driver failed programming external connectivity on endpoint (some_crazy_jumble_of_random_letters): Bind for 0.0.0.0:XXXX failed: port is already allocated.`, then there is already an instance using the port that you would like to be forwarding to your local host. In this case, you should check who or what is using the port by typing `docker container ls`. If the docker on that port belongs to someone else, you must fall on your knees to them and beg them to get rid of the instance so that you can have it. Maybe offer them your kidney. Probably though, you'll see that the utter rotter hogging your port is actually just a past instance of you, in which case you can stop the container by typing `docker stop <CONTAINER ID>`. If you don't think you'll need to use the container again use `docker rm <CONTAINER ID>

## Opening an existing container
Maybe you left your PC suspended overnight and now your SSH connection has dropped out. But when you look at the currently running containers, you see your instance from yesterday up and running. Just SSH back into the server rack and from there type `docker exec -it "id of running container" bash` to reconnect.

## Updating your image
Recall that the philosophy of docker emphasises treating containers as disposable. If you want to "permanently" install packages and software, the best thing to do is update your image or create a new image, from which to create containers in the future. The steps for doing so can be found [here](https://github.com/ACRVMonash/LabWiki/wiki/Using-Docker).

### This Seems Complicated!
Maybe so. You can simplify these steps using bash aliases and including the command to run jupyter in your setup script.