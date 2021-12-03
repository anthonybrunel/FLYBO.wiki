# Install instruction
checkout [System Requierements & ROS Setup](https://github.com/anthonybrunel/FLYBO/wiki/System-Requierements-&-ROS-Setup)


```
cd ~/WORKSPACE/src
git@github.com:anthonybrunel/tsdf_mapping.git
```

```
cd ~/WORKSPACE
rosdep install --from-paths src --ignore-src -r -y --rosdistro=noetic
catkin build
```

# Example


```mkdir -p path/to/tsdf_mapping/data/maze```

**Mesh will be save in maze directory**

```roslaunch tsdf_mapping tsdf_mapping.launch```

**Control in the Vulkan window**

Keys  | Action
------------- | -------------
Z  | forward
Q  | left
S  | back
D  | right


