# Install instruction
checkout [System Requierements & ROS Setup](https://github.com/anthonybrunel/FLYBO/wiki/System-Requierements-&-ROS-Setup)

**This packages required :**

* [Depth Camera](https://github.com/anthonybrunel/FLYBO/wiki/Depth-Camera) 
> ```git clone git@github.com:anthonybrunel/vulkan_depth_vision.git```
* [Mapping System](https://github.com/anthonybrunel/FLYBO/wiki/Mapping) 
> ```git clone git@github.com:anthonybrunel/map_core.git```

```
cd ~/WORKSPACE/src
git clone git@github.com:anthonybrunel/tsdf_mapping.git
```

**Do not install python3-rosdep2, install python3-rosdep**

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


