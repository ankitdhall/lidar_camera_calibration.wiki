Make sure you have all the dependencies:

```bash
sudo apt-get install -y python3-catkin-tools python3-catkin-pkg python3-rosdep python3-wstool ros-noetic-cv-bridge ros-noetic-image-transport
sudo apt-get install -y ros-noetic-nodelet-core
sudo apt-get install -y ros-noetic-velodyne-pcl
source /opt/ros/noetic/setup.bash

# Prepare rosdep to install dependencies.
sudo rosdep init
rosdep update --include-eol-distros  # Support EOL distros.
```

To clone `lidar_camera_calibration` and install follow these steps:
```bash
# go to your catkin workspace src
cd ~/catkin_ws/src
git clone https://github.com/ankitdhall/lidar_camera_calibration.git

# move out dependencies
mv lidar_camera_calibration/dependencies/aruco_ros aruco_ros
mv lidar_camera_calibration/dependencies/aruco_mapping aruco_mapping

# build
cd ../..
rosdep install --from-paths src --ignore-src -r -y
catkin_make -DCATKIN_WHITELIST_PACKAGES="aruco;aruco_ros;aruco_msgs"
catkin_make -DCATKIN_WHITELIST_PACKAGES="aruco_mapping;lidar_camera_calibration"
catkin_make -DCATKIN_WHITELIST_PACKAGES=""
```
