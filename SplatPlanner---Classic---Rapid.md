# Install instruction
checkout [System Requierements & ROS Setup](https://github.com/anthonybrunel/FLYBO/wiki/System-Requierements-&-ROS-Setup)

**This packages required :**

* [Depth Camera](https://github.com/anthonybrunel/FLYBO/wiki/Depth-Camera) 
* [Mapping](https://github.com/anthonybrunel/FLYBO/wiki/Mapping) 
* [TSDF-Mapping](https://github.com/anthonybrunel/FLYBO/wiki/Mapping) 
```
cd ~/WORKSPACE/src
git clone git@github.com:anthonybrunel/splatplanner.git
wstool init . ./splatplanner/splatplanner_ssh.rosinstall or wstool merge -t if already init
wstool update
```

# Example


