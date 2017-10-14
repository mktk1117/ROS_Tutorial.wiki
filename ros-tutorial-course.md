# ROS Tutorial Course
## Install ROS
```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list' &&
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116 &&
sudo apt-get update &&
sudo apt-get install ros-kinetic-desktop-full -y &&
sudo rosdep init &&
rosdep update &&
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc &&
source ~/.bashrc
```

### Install dependencies
```bash
sudo apt-get install python-rosinstall python-rosinstall-generator python-wstool build-essential python-catkin-tools ros-kinetic-geometry -y
```

### Setup workspace
We explain with ROS kinetc. If you use other version, please replace with your version.
First, clone this repo to your workspace.
```bash
mkdir ~/ros_tutorial
cd ~/ros_tutorial
git clone https://github.com/mktk1117/ROS_Tutorial.git
```


```bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws
catkin init
catkin config --extend /opt/ros/kinetic
catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release
catkin config --merge-devel # this is important, otherwise you may get weird linking errors
cd src
wstool init
wstool merge ~/ros_tutorial/ROS_Tutorial/rosinstall/ethz_asl.rosinstall
wstool update -j8
cd ~/catkin_ws
catkin build
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### Set up ccache

ccache is a tool that caches intermediate build files to speed up rebuilds of the same code. On Ubuntu it can be set up with the following command.
```bash
sudo apt-get install -y ccache
echo 'export PATH="/usr/lib/ccache:$PATH"' | tee -a ~/.bashrc \
&& source ~/.bashrc && echo $PATH
```

# Beginner Tutorial
First, make a link to the beginner_tutorials folder.
```bash
cd ~/catkin_ws/src
ln -s ~/ros_tutorial/ROS_Tutorial/beginner_tutorials
```
Then, build it.
```bash
catkin build beginner_tutorials
```
