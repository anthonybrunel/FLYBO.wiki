# Overview

...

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