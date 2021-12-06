# Install instruction
Please checkout [System Requierements & ROS Setup](https://github.com/anthonybrunel/FLYBO/wiki/System-Requierements-&-ROS-Setup)

### FLYBO Dependencies
**The following packages are required:**

* [Depth Camera](https://github.com/anthonybrunel/FLYBO/wiki/Depth-Camera) 
* [Mapping](https://github.com/anthonybrunel/FLYBO/wiki/Mapping) 
```
cd ~/WORKSPACE/src
git clone git@github.com:anthonybrunel/map_core.git
```

### ROS Dependencies
**Do not install python3-rosdep2, install python3-rosdep**

```
cd ~/WORKSPACE
rosdep install --from-paths src --ignore-src -r -y --rosdistro=noetic
catkin build
```

# Example


```roslaunch tsdf_mapping mapping_maze.launch```

**Keyboard controls in the Vulkan window**

Keys  | Action
------------- | -------------
Z  | forward
Q  | left
S  | back
D  | right


