## Catkin
Catkin is a build systems that ostensibly simplifies the process of building ros packages ([see here](http://wiki.ros.org/catkin/conceptual_overview) for more details).

## Build commands
The usual command is:
```
catkin build <name of your package>
```
If you are already in the directory of the package you would like to build, you can also use
```
catkin build --this
```
A useful flags is `--no-deps`, which speeds everything up _considerably_, since it stops catkin from re-building all of the dependencies your package might have. Another nice one is `--force-cmake`, which actually forces catkin to recompile your project (sometimes it may think nothing has changed when in fact it has).