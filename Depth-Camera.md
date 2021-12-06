# Overview

This is the rendering engine of FLYBO. The package simulate a depth camera using Vulkan SDK and feed ROS topic with depth image at 20Hz and points cloud.
Basically, it loads an OBJ mesh and generates data based on the camera pose or the odometry given by Gazebo RotorS Simulator. On run the node displays a view window called Vulkan and in none autonomous exploration mode (parameters useUavOdom false) you can navigate using Keyboard and mouse controls

**The main parameters are described below:**

> The depth camera models is computed based on the desired:
> * Image width
> * Horizontal field of view
> * Vertical field of view
> * The maximum depth perception range for autonomous exploration benchmarking

> The system can simulates noise in poses and depthmaps for realism tunable with a coefficient.

> ROS topic:
> * /camera/cloud
> * /camera/z_depth
> * /camera/odom

The source code is available [here](https://github.com/anthonybrunel/vulkan_depth_vision)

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

**Keyboard controls in Vulkan window**

Keys  | Action
----- | ------
Z  | forward
Q  | left
S  | back
D  | right