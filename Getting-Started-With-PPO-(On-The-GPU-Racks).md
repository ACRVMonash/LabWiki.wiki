Note: This page assumes you have some knowledge of deep learning (if not, go [here](https://github.com/ACRVMonash/LabWiki/wiki/First-Steps-In-Deep-Learning)) and have access to the lab server racks (otherwise see [this guide](https://github.com/ACRVMonash/LabWiki/wiki/Creating-An-Account))

# Doing Reinforcement Learning
As a brief preamble and introduction, the best practical RL resource I've found as of this writing is OpenAIs [spinning up in deep RL program](https://spinningup.openai.com/en/latest/). It has a heap of good resources, including important papers and code implementations. All this pratical guide aims to do is show you how you can get started with some pretty advanced algorithms on the lab GPU rack with minimal hassle.

# PPO
As of this writing, PPO (Proximal Policy Optimisation) is a popular, reasonably effective algorithm used in Reinforcement Learning (RL). It's worth understanding, since it's used as the benchmark in a lot of contexts. You can read about it and the algorithms it's built on top of [here](https://spinningup.openai.com/en/latest/algorithms/ppo.html).

# Working On The GPU Racks
What follows is roughly my workflow. I like to start with a docker image with python 3.6 and most of the important deep learning libraries installed. To do this, I use an image pulled from [here](https://github.com/ufoym/deepo) - specifically the image with jupyter and python 3.6 (which seems to have better compatibility, as of this writing). The image may already be sitting on the server for you to use; you can check with `docker image ls`. 

Once you have either pulled or found the image, go on and create a container:
```
port=<SOME PORT NUMBER, e.g. 8888>
nvidia-docker run --shm-size=2g -v /etc/passwd:/etc/passwd -v /etc/group:/etc/group -v /home/<YOUR USERNAME>:/home/<YOUR USERNAME> -v /storage/<YOUR USERNAME>:/storage/<YOUR USERNAME> --user <YOUR USER NUMBER>:<YOUR USER NUMBER> --name <YOUR NAME> --ulimit memlock=-1 -it -p $port:$port --rm --ipc=host ufoym/deepo:all-jupyter-py36-cu100
```
Install 'Spinning Up' according to the instructions [here](https://spinningup.openai.com/en/latest/user/installation.html). This allows you to use the command line interface, and to import the code yourself.

*NOTE*: Make sure you test the above installation. If it does not work, try run the install command again (`pip install -e .`). You might also get an error for running it inside docker, which for me was a problem with an error message of `The value of the MCA parameter "plm_rsh_agent" was set to a paththat could not be found` or something about `MPI` not being configured properly. I seemed to be able to fix this by installing ssh (`pip install ssh`) and OpenSSH (`apt-get install -y openssh-server openssh-client` - may require root within the container: see the FAQ section at the bottom of [this page](https://github.com/ACRVMonash/LabWiki/wiki/Using-Docker)).

TBC - Gus
