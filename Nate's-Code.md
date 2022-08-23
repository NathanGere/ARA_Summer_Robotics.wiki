# Nate's Code
## Directory Contents
```bash
ls
```
mapping_and_navigation , nate_robot_gui_bridge , nates_rviz_config.rviz , nate_stretch_movement , pcl_n_lidar , README.md

## Mapping and Navigation

This package is mostly a collection of launch files that launch mapping and navigation functions for Stretch. 

The files with gazebo in the name launch Gazebo simulations, Rviz, Mapping, and some kind of movement (either teleoperation or autonomous navigation) all simultaneously. The files with robot in the name launch Stretch's drivers, and work on the actual robot.

### Primary Launch Files
```bash
roslaunch mapping_and_navigation autonomous_mapping_gazebo.launch
```
This will allow the robot to autonomously map in simulation with a very primitive form of autonomous navigation, in which Stretch will simply just avoid walls. This program only utilizes lidar.
```bash
roslaunch wall_follower_mapping.launch
```
This file will launch Gazebo, Rviz, and GMapping. It will also launch two files from another one of Nate's packages. The first file will downsample Stretch's head camera's point cloud, and the second file will run the wall follower.
## Nate Robot GUI Bridge
This package is just a launch file that opens a rosbridge websocket and a file for a simple joystick interface that can teleoperate the robot.
## Nates Rviz Config
This is a simple Rviz config that displays Stretch's robot model, it's laser scan, and it's point cloud.
## Nate Stretch Movement
This is the package containing all files that move Stretch in any way, and some files that publish values that the other files need. 
```bash
ls
```
bash , CMakeLists.txt , html_files , include , launch , package.xml , params , scripts , src , tf_trees

_include, CMakeLists.txt, and package.xml are nothing special really_
### bash
This directory contains a few shell scripts. They are called by some of the python scripts in this package, and two of them move Stretch's head camera in some way. They are not much of a concern.
### html_files
This directory contains a few html files for different interfaces that are currently still in development and are not yet functional.
### launch
This directory contains launch files for all of the c++ files in the package. Most have self explanatory names.
### params
This directory contains all the _.yaml_ files for the parameters of different files. Most of the wall following files use the _right_wall_hugger_params.yaml_
### scripts
This directory contains all of the Python scripts. An important one to note _everything_wall_follower.py_, which will perform most important wall following functions in simulation, including the repositioning of Stretch's head camera.
### src 
This directory contains all of the C++ files. An important file to take note of is _pcl_for_nav.cpp_, which will subscribe to Stretch's head camera and downsample the point cloud so its not so computationally taxing. This file needs to be running for _everything_wall_follower.py_ and other wall follower programs using the point cloud to work.
### tf_trees
This directory just has Stretch's tf_tree for reference.
