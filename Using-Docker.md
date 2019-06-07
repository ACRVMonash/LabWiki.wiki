<!---This guide assumes you have followed roughly the steps outlined in the page on [Running Code on the Servers](https://github.com/ACRVMonash/LabWiki/wiki/Running-Code-on-the-Servers). You should have a vague sense of what a docker image is, what a container is, and how to create a container from an image using the command in the Quick Start section. This page explains how to manage Docker containers and images.--->

## Docker Containers
### What is Docker?
Docker is a system that allows you to have separate virtual-machine-like environments running on a computer at the same time. The point is for you to be able to run whatever OS, python version and/or packages you like without interfering with anyone else on the same computer. 

## Docker philosophy
The idea with Docker is that we want our images to be kept up to date and our containers to be disposable. Keeping a container alive or connecting to an existing container might be important in many situations, including where we have just spent time installing a package, or where important stuff (e.g. a trained model) is in RAM. However, it's not good practice to keep containers for long periods of time; you can save models to disk and update images with newly installed packages.

## Getting Information
The most important basic commands with Docker are `docker image ls` and `docker container ls`. Each of these commands simply lists the stored local images or currently running containers respectively. In each case there will be a sequence of numbers on the leftmost column of the printout. This number is the image/container ID, and will be used if we want to interact with them for any reason.

