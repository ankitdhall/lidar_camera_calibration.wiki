Make sure you have all the dependencies, where $ROS_DISTRO=noetic:

```bash
sudo apt-get install -y python3-catkin-tools python3-catkin-pkg python3-rosdep python3-wstool ros-$ROS_DISTRO-cv-bridge ros-$ROS_DISTRO-image-transport
sudo apt-get install -y ros-$ROS_DISTRO-nodelet-core
sudo apt-get install -y ros-$ROS_DISTRO-velodyne-pcl
source /opt/ros/$ROS_DISTRO/setup.bash

# Prepare rosdep to install dependencies.
sudo rosdep init
rosdep update --include-eol-distros  # Support EOL distros.
```

After cloning the `lidar_camera_calibration` repo on your disk to `$PATH_TO_CLONE_LOCATION` follow these steps:
```bash
cd ~/catkin_ws/src
ls $PATH_TO_CLONE_LOCATION # check to see all folders are present
mv $PATH_TO_CLONE_LOCATION/lidar_camera_calibration/lidar_camera_calibration/dependencies/aruco_ros aruco_ros
mv $PATH_TO_CLONE_LOCATION/lidar_camera_calibration/lidar_camera_calibration/dependencies/aruco_mapping aruco_mapping
mv $PATH_TO_CLONE_LOCATION/lidar_camera_calibration/lidar_camera_calibration lidar_camera_calibration
cd ..
rosdep install --from-paths src --ignore-src -r -y
catkin_make -DCATKIN_WHITELIST_PACKAGES="aruco;aruco_ros;aruco_msgs"
catkin_make -DCATKIN_WHITELIST_PACKAGES="aruco_mapping;lidar_camera_calibration"
catkin_make -DCATKIN_WHITELIST_PACKAGES=""
```
