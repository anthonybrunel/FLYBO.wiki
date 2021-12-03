# Overview

This is the rendering engine of FLYBO. The package simulate a standard depth camera using Vulkan SDK and feed ROS with depth image and points cloud of the current view.


# Install instruction
Please checkout [System Requierements & ROS Setup](https://github.com/anthonybrunel/FLYBO/wiki/System-Requierements-&-ROS-Setup)


```
cd ~/WORKSPACE/src
git@github.com:anthonybrunel/vulkan_depth_vision.git
```

```
cd ~/WORKSPACE
rosdep install --from-paths src --ignore-src -r -y --rosdistro=noetic
catkin build
```

# Example

```roslaunch vulkan_depth_vision vizualisation_demo.launch```

**Keyboard controls in Vulkan Window**

Keys  | Action
----- | ------
Z  | forward
Q  | left
S  | back
D  | right