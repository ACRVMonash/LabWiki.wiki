Say you've followed the steps detailed in the guide for [Running Code on the Server Rack](https://github.com/ACRVMonash/LabWiki/wiki/Running-Code). Now you're greeted with a screen that looks something like this:

![](https://github.com/ACRVMonash/LabWiki/blob/master/Wiki%20Resources/Images/jupyter_1.png)

So what now?

A great detailed guide to jupyter can be found [here](https://lectures.quantecon.org/py/getting_started.html#Jupyter-Notebooks). What follows is a quick-and-dirty guide.

## Some context
Jupyter is a pretty handy browser based IDE. It allows you create code cells, which you can execute one-by one in any order or sequentially (top to bottom). It also supports markdown cells (which can include Latex!) which don't execute. This makes it very well suited to pedagogical code or presentations, since you can use markdown cells to add detailed code comments (with equations) or even write guides and full textbooks with interactive code blocks. The code can be downloaded as a python file, or exported to PDF/Latex.

If you enable nbextensions before you start jupyter (see the end of this page) you even get some nice features like codefolding, a variable viewer and many other coll functionalities.

### Pros
- Jupyter is a pretty good IDE
- Lots of courses and tutorials are written in jupyter, so familiarity with it will make these resources more accessible
- Jupyter is widely used as a front end in cloud computing (e.g. google colab, beaker)
- It's easy to manage different python instances (and packages) with conda environments

### Cons
- Jupyter doesn't have sophisticated debugging or variable explorers like more traditional IDEs

## Getting Started
You can start by creating a file (New -> Python 3). You should see a new page bunch of controls at the top and a single code cell.

### Modes
Very basically, there are two different "modes" in jupyter, 'edit mode' and 'control mode'. If you select a cell, if the border is green you're in edit mode, or if it's blue you're in command mode. 

Edit mode just means that what you type will appear as text in the cell. You can switch to edit mode by either clicking inside a cell or pressing `Enter`. 

Command mode means that your keystrokes will be interpreted ads hotkeys. You can enter command mode by pressing `Esc`.

If you click on the inside of the cell, you'll enter 'edit mode' and you can type some python code. Press `Shift + Enter` to run the cell (and create a new cell underneath). Any plots or prints will appear below the cell that executed the code. Also, if the last line in a cell returns a some value that is not stored, this will automatically get printed. E.g. try typing this into a cell:
```
a = "blah blah"
a
```
The string `"blah blah" should appear below the cell, like so.

![](https://github.com/ACRVMonash/LabWiki/blob/master/Wiki%20Resources/Images/jupyter_2.png)

### Useful Command Mode Hotkeys
You can view all hotkeys in 'Help -> Keyboard Shortcuts'. Here are the most common ones I use.
- `Enter` - Switch to edit mode
- `Shift + Enter` - Run cell and select cell below, creating new cell if none exists. Note, you can also use this in edit mode.
- `m` - Change cell to markdown
- `y` - change cell to code
- `a`/`b` - create new cell above / below current cell

## Additional cool stuff:
- You can run bash commands by starting the command with an explamation mark. E.g. `!pip install <package>`
- You can use [cell magics](https://ipython.readthedocs.io/en/stable/interactive/magics.html) to perform high-level commands, like saving the code in a cell into a python file (`%%save <file name>` in the top line of a cell) or loading python code into a cell (`%load <file name>`)
- You can even use other kernels (e.g. [R](https://github.com/IRkernel/IRkernel))

## Enabling nbextentions for even more jupyter functionality
Do all of the following **before** you run jupyter. I perform these steps in my setup script that runs when I create a docker container.
1) first install nbextensions: `pip install jupyter_contrib_nbextensions` 
2) Enable nbextensions: `jupyter contrib nbextension install --user`
3) (optional) Enable specific functionalities, e.g. `jupyter nbextension enable varInspector/main`. You can also do this step within jupyter, by navigating to the 'nbextensions' tab in the jupyter file explorer.