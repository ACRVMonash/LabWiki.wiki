## Geting Eclipse
Eclipse is a great tool for developing C++ and with the help of ``eclipsify`` it is easy to convert your catkin packages to eclipse projects.

First check if you have eclipse with:
```
which eclipse
```
If this returns something, then it looks like you already have Eclipse! Otherwise, make sure to install java:
```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
```
Now download Eclipse, you can get it at https://www.eclipse.org/downloads/ (just get the suggested latest version). Unzip the downloaded file, the in the terminal go to wherever you downloaded the file to and run the installer with `./eclipse-inst` (or, if you hate terminals just double click on `eclipse-inst`). Choose _Eclipse IDE for C/C++ Developers_. Once you are done with installation, add a symlink of the install to /usr/local with:
```
sudo ln -s <location that you installed to>/eclipse/eclipse /usr/local/bin/eclipse
```
This will allow you to launch Eclipse with
```
eclipse&
```
Once you have launched Eclipse, it will ask you where to put the workspace directory, put that where ever you want. This is where your future projects will be located.

Download eclipse from https://eclipse.org/downloads/ . Then, run the installer `./eclipse-inst` from the unzipped folder and choose *Eclipse IDE for C/C++ Developers*. Remember where you install eclipse into (we recommend the default option). Once the installation is done, add a symlink to `/usr/local`:
```
sudo ln -s <where you installed eclipse>/eclipse/eclipse /usr/local/bin/eclipse
eclipse &
```
The defaults in C++ can be improved upon, by following [this gist](https://gist.github.com/tcies/d3f3e7892bfa827459a7) (courtesy of Titus Cieslewski).

If you would like to be able to access Eclipse from the launcher, you will need to create this file: `~/.local/share/applications/eclipse.desktop`. Open it with your favorite text editor and add:
```
[Desktop Entry]
Type=Application
Name=Eclipse
Comment=Eclipse Integrated Development Environment
Icon=<where you installed eclipse>/eclipse/icon.xpm
Exec=bash -c "<where you installed eclipse>/eclipse/eclipse"
Terminal=false
Categories=Development;IDE;
```
You should now be able to find the Eclipse software by clicking in the launcher and typing "Eclipse". Once open, you can also pin it to the start menu permanently.

## Using Eclipsify
Go to your catkin workspace and install eclipsify (assuming you called it `catkin_ws`):
```
cd ~/catkin_ws/src
git clone git@github.com:ethz-asl/eclipsify.git
catkin build eclipsify
. ~/catkin_ws/devel/setup.bash
```
You can now use eclipsify by typing
```
eclipsify <name of your package as listed in "catkin list">
```
Now in Eclipse go File > Import > Existing Projects into Workspace then choose "Select root directory" and browse to `<Path to Workspace>/catkin_ws/devel/share/<Name of your package>/eclipse`. If there is no folder called eclipse, something went wrong with eclipsify. Click finish.
You should now be able to see your package in eclipse.

Eclipse probably wont recognize all of your headers and classes, so right click on your project in the "Project Explorer" and click Index > Rebuild. This may take a small while, you'll see a progress bar at the bottom of the window. Once it's done, you should be all set!

## Tips for using Eclipse (courtesy of Titus Cieslewski)
* Keep projects that you are not working on closed. This makes eclipse faster.
* You can use `Ctrl+Tab` to switch between header and source file and `Ctrl+F6` to switch to recently open files.
* `Ctrl+click` on an entity (function/class/variable) to see its definition.
* Right-click -> `Open call hierarchy` to see where a function is called from or a variable is used from.
* While you are working on code inside a package, build in eclipse, not the command line. If the build fails, you will be able to get to the source of an error by double-clicking it. Building in eclipse also makes sure that eclipse continues to be able to resolve headers and classes. However, you should build in the command line at least after checking out or pulling in git, and before launching an executable.
* For launch file editing we recommend the *Rinzo xml editor* and for editing yaml files *Yedit*.