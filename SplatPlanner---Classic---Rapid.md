# Overview

This package propose 3 autonomous exploration planners, our ICRA contribution SplatPlanner and our an implementation of Classic and Rapid which is two frontiers based exploration strategies.

# Install instruction
checkout [System Requierements & ROS Setup](https://github.com/anthonybrunel/FLYBO/wiki/System-Requierements-&-ROS-Setup)

**This packages required :**

* [Depth Camera](https://github.com/anthonybrunel/FLYBO/wiki/Depth-Camera) 
* [Mapping](https://github.com/anthonybrunel/FLYBO/wiki/Mapping) 
* [TSDF-Mapping](https://github.com/anthonybrunel/FLYBO/wiki/Mapping) 
```
cd ~/WORKSPACE/src
git clone git@github.com:anthonybrunel/splatplanner.git
wstool init . ./splatplanner/splatplanner_ssh.rosinstall or wstool merge -t if already init
wstool update
```


**Do not install python3-rosdep2, install python3-rosdep instead**

```
cd ~/WORKSPACE
rosdep install --from-paths src --ignore-src -r -y --rosdistro=noetic
catkin build
```



# Examples

**SplatPlanner**
```
roslaunch splatplanner splatplanner_maze.launch
```

**Classic**
```
roslaunch splatplanner nf_maze.launch
```

**Rapid**
```
roslaunch splatplanner rapid_frontier_maze.launch
```




