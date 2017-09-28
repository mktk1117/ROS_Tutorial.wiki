## Install ZED ros wrapper
First install the ZED SDK from [official web site](https://www.stereolabs.com/developers/release/2.1/)
Then, install the zed-ros-wrapper
```bash
cd ~/catkin_ws/src
wstool set --git zed-ros-wrapper git@github.com:stereolabs/zed-ros-wrapper.git
wstool update zed-ros-wrapper.git
```
Install dependencies.
```bash
sudo apt-get install ros-kinetic-tf2 -y
sudo apt-get install ros-kinetic-tf2-geometry_msgs -y
```
Build
```bash
cd ~/catkin_ws
catkin build zed_wrapper
```
