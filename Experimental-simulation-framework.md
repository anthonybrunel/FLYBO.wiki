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
cd ..
rosdep install --from-paths src --ignore-src -r -y --rosdistro=noetic
catkin build
```

Please download the **datasets** [here](https://drive.google.com/file/d/1-RZQbAvwqtydrg2PHvfipUo-F8K7V27U/view?usp=sharing) and unzip it in 
FLYBO/flybo_utils/ressources/datasets

To setup where the **downstream metrics** of flybo will be save (such as mesh, volumes over time and statistics...) run:
```
./path/to/FLYBO/flybo_utils/ressources/flybo_eval/setup_directory.sh
```

# Examples

```
cd ~/WORKSPACE/src
source devel
```

In each methods package, there is a **roslaunch** for each scene such as:
```
roslaunch splatplanner splatplanner_maze.launch
```
```
roslaunch splatplanner rapid_maze.launch
```
```
roslaunch splatplanner classic_maze.launch
```
```
roslaunch splatplanner esm_maze.launch
```
```
roslaunch splatplanner esm_recon_maze.launch
```
```
roslaunch splatplanner aep_maze.launch
```
```
roslaunch splatplanner nbvp_maze.launch
```

