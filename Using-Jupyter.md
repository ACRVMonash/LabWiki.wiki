Say you've followed the steps detailed in the guide for [Running Code on the Server Rack](https://github.com/ACRVMonash/LabWiki/wiki/Running-Code). Now you're greeted with a screen that looks something like this:

![](https://github.com/ACRVMonash/LabWiki/blob/master/Wiki%20Resources/Images/jupyter_1.png)

So what now?

## Some context
Jupyter is a pretty handy browser based IDE. It allows you create code cells, which you can execute one-by one in any order or sequentially (top to bottom). It also supports markdown and latex cells which don't execute, which allows allowing for users to add detailed code comments (with equations) or even write guides and full textbooks with interactive code blocks. The code can be downloaded as a python file, or exported to PDF/Latex.

If you enable nbextensions before you start jupyter (see the end of this page) you even get some nice features like codefolding, a variable viewer and many other coll functionalities.

### Pros
- Jupyter is a pretty good IDE
- Lots of courses and tutorials are written in jupyter, so familiarity with it will make these resources more accessible
- Jupyter is widely used in cloud computing (e.g. google colab, beaker)
- It's easy to manage different python instances (and packages) with conda environments

### Cons
- Jupyter doesn't have sophisticated debugging or variable explorers like more traditional IDEs

## Getting Started
You can start by creating a file (

## Enabling nbextentions for even more jupyter functionality
Do all of the following **before** you run jupyter. I perform these steps in my setup script that runs when I create a docker container.
1) first install nbextensions: `pip install jupyter_contrib_nbextensions` 
2) Enable nbextensions: `jupyter contrib nbextension install --user`
3) (optional) Enable specific functionalities, e.g. `jupyter nbextension enable varInspector/main`. You can also do this step within jupyter, by navigating to the 'nbextensions' tab in the jupyter file explorer.