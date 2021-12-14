# Contents
* Depth Camera
* Voxel Grid Mapping
* TSDF Mapping
* FLYBO Utils package

# Instructions

**required git repository**
```
cd ~/WORKSPACE/src
git clone git@github.com:anthonybrunel/FLYBO.git
wstool init . ./FLYBO/flybo_utils/flybo_ssh.rosinstall or wstool merge -t if already init
wstool update
rosdep install --from-paths src --ignore-src -r -y --rosdistro=noetic
cd ..
catkin build
```