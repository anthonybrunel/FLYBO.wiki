# System requierements:

Ubuntu (20.04) -  CMake: 3.15+ - C++14 compiler

[ROS](http://wiki.ros.org/ROS/Installation) prefered Deskto-Full

[Vulkan](https://vulkan.lunarg.com/) latest version required by [Depth Camera](https://github.com/anthonybrunel/vulkan_depth_vision)

[glm](https://github.com/g-truc/glm) version 0.9.9.8 required by [Depth Camera](https://github.com/anthonybrunel/vulkan_depth_vision) & [Mapping](https://github.com/anthonybrunel/map_core)

[glfw3](https://www.glfw.org/) required by [Depth Camera](https://github.com/anthonybrunel/vulkan_depth_vision)

[Eigen3](https://eigen.tuxfamily.org/index.php?title=Main_Page) version 3.3+

[PCL](https://pointclouds.org/downloads/#linux) ```sudo update && sudo apt install libpcl-dev```

[OpenCV](https://opencv.org/) version 4.2 ```sudo update && sudo apt install libopencv-dev python3-opencv```

[TBB](https://github.com/oneapi-src/oneTBB) version 2020.1-2 ```sudo update && sudo apt install libtbb-dev``` required by [SplatPlanner](https://github.com/anthonybrunel/splatplanner) & [Mapping](https://github.com/anthonybrunel/map_core)

[Open3D](https://github.com/isl-org/Open3D) version [0.13](https://github.com/isl-org/Open3D/releases/tag/v0.13.0) required by [TSDF Mapping](https://github.com/anthonybrunel/tsdf_mapping), build from source ([docs](http://www.open3d.org/docs/release/compilation.html)) with ```cmake .. -DBUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release -DBUILD_CUDA_MODULE=ON  -D CMAKE_C_COMPILER=gcc-8 -D CMAKE_CXX_COMPILER=g++-8 -DGLIBCXX_USE_CXX11_ABI=ON -DBUILD_JSONCPP=ON```


# Workspace setup:

```
mkdir -p ~/$WORKSPACE/src
cd ~/$WORKSPACE
catkin init
catkin config --extend /opt/ros/noetic
catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release -DPYTHON_EXECUTABLE=/usr/bin/python3
catkin config --merge-devel
```
