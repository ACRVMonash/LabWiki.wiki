## Basics

Once you've connected to the remote server using SSH, you can start running code. You have a few options here. You can:
- Write code on your local machine and run these scripts on the GPU rack
- Write code on the rack

Importantly though, you'll generally want to run your code in a way that doesn't interfere with others using the same rack. For this reason, you're going to want to run your code inside a docker container (or something similar). 

This guide assumes you have a vague sense of what a docker image is, what a container is, and how to create a container from an image. For a more in-depth tutorial on using Docker to run code on the servers including how to manage Docker images and containers, please refer [here](https://github.com/ACRVMonash/LabWiki/wiki/Using-Docker).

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
`nvidia-docker run --rm --shm-size=2g -v /etc/passwd:/etc/passwd -v /etc/group:/etc/group --user <USER NUMBER>:<USER NUMBER> --name <CONTAINER NAME (anything you like)> -v <storage location you want to use on rack>:<storage location inside the docker container> --ulimit memlock=-1 -it -p <PORT NUMBER>:<PORT NUMBER> --rm --ipc=host <docker image>`<br/><br/>
E.g, here's essentially what I run: <br/>
`port=8891`<br/>
`nvidia-docker run --shm-size=2g -v /etc/passwd:/etc/passwd -v /etc/group:/etc/group --user 1016:1016 -v /home/gus:/home/gus --name gus --ulimit memlock=-1 -it -p $port:$port --rm --ipc=host ufoym/deepo:all-py36-jupyter`<br/>
To be clear here, the line `home/gus:/home/gus` maps the folder `/home/gus` on the server rack to a folder `/home/gus` that lives inside the docker container. Anything you put in this folder will be visible to both your profile on the rack as well as to the docker container. <br/>*Note*: You can follow the `nvidia-docker` command by other normal shell commands you would like to run automatically. E.g. you could automatically run a shell script that starts jupyter (automates the steps below).

3) **Run Jupyter**<br/>
`jupyter notebook --no-browser --ip=0.0.0.0 --port=<port number> --allow-root --NotebookApp.token=<password> --notebook-dir=<storage location inside the docker container>`<br/>
E.g.:<br/>
`jupyter notebook --no-browser --ip=0.0.0.0 --port=8888 --allow-root --NotebookApp.token=i_love_vin_diesel --notebook-dir='/storage'`<br/>
Note: You can also just put this line inside of your setup script to make things even faster

4) Start a browser and go to `http://twd-gx1.eng.monash.edu:<port number>/`. You can even do this from home, but you'll need to be connected to the Monash VPN. 
As an aside, if you are running docker containers that are *not* on the server racks here, you can always port forward from the sever to the local machine by typing `ssh -L <port number>:0.0.0.0:<port number> <ip address>` (so for example `ssh -L 8888:0.0.0.0:8888 130.194.248.70`) into a new terminal. Then you can type `http://localhost:<port number>` into your browser for the same result as the above instructions.

<!---### This Seems Complicated!
Maybe so. You can simplify these steps using bash aliases and including the command to run jupyter in your setup script.---> 