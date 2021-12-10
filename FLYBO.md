# Containt
* Depth Camera
* Voxel Grid Mapping
* TSDF Mapping
* FLYBO Utils package

# Instructions

## Pull required git repository in the ROS workspace
```
cd ~/WORKSPACE/src
git clone git@github.com:anthonybrunel/FLYBO.git
wstool init . ./FLYBO/flybo_utils/flybo_ssh.rosinstall or wstool merge -t if already init
wstool update
```