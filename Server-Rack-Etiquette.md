# Server Rack Etiquette

Since there are many of us having to use the same resource, there are a few rules around using the server rack.

## Do not use sudo
As a general rule (and yes, occasionally this one has to be broken) do not use commands that require you to sudo. For example, installing software, etc. Obviously, once you are inside a virtual machine or a docker container, you can go nuts, but don't install things on the actual system.

## Do not interfere with others accounts
This one is obvious, don't fiddle with other's home folders.

## Check for available resources
 You can see which GPU's are in sue with the command 

`nvidia-smi`

or for an updating version:

`watch -n 5 nvidia-smi`

The argument passed to '-n' is the refresh rate in seconds. Try not to use anything lower than 2 to avoid high cpu burden. 

If you see that there are no GPUs available, you'll just have to wait or go ask someone nicely how long they still need.

## If you use docker
1) Make sure to run processes from your account so that we know who is using what resources. See [here](https://github.com/ACRVMonash/LabWiki/wiki/Running-Code) for specific instructions. To summarise, this means to add the following to your docker string when initialising a docker container `-v /etc/passwd:/etc/passwd -v /etc/group:/etc/group --user xxxx:xxxx`
2) Clean up after yourself. If you are never going to use some docker container or image again, destroy it. Adding the flag `--rm` to the docker string when initialising a docker container will ensure that a clean exit of a running docker container also removes the stopped container.