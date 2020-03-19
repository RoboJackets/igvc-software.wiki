Welcome! Let's jump right in.

Robojackets IGVC currently supports the **Ubuntu 18.04** and **ROS-melodic** environment. If you don't know what those are, don't worry! The project may build/run in other environments, but we can't guarantee it. Most of these instructions were gathered directly from [ROS's installation guide](http://wiki.ros.org/melodic/Installation/Ubuntu).

Ok, lets get down to business.

## Step 1. Get Terminator
**Optional, but highly encouraged**
Forget the default Ubuntu terminal, we need both horizontal and vertical splits for productivity. Start up the default terminal and type:
```bash
sudo apt install terminator
```

## Step 2. Setup your sources.list
Setup your computer to accept software from packages.ros.org.
```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```

## Step 3. Set up your keys
```bash
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
```

## Step 4. Update your Debian packages
```bash
sudo apt update
```

## Step 5. Install ROS
Install the full desktop version of ROS, which includes: ROS, rqt, rviz, robot-generic libraries, 2D/3D simulators and 2D/3D perception
```bash
sudo apt install ros-melodic-desktop-full
```

## Step 6. Initialize rosdep
Before you can use ROS, you will need to initialize rosdep. rosdep enables you to easily install system dependencies for source you want to compile and is required to run some core components in ROS.
```bash
sudo rosdep init
rosdep update
```

## Step 7. Environment setup
It's convenient if the ROS environment variables are automatically added to your bash session every time a new shell is launched:
```bash
echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

## Step 8. Initialize Catkin workspace
```bash
cd <path to where you want to keep the project>
mkdir catkin_ws; cd catkin_ws
mkdir src; cd src
catkin_init_workspace
cd ..
catkin_make
```

## Step 9. Clone IGVC Repository
```bash
cd src
git clone --recursive https://github.com/RoboJackets/igvc-software.git
```

## Step 10. Install ROS Dependencies
```bash
cd ..
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
rosdep install --from-path src --ignore-src -y
```

## Step 11. Install kindr library
```bash
git clone https://github.com/ANYbotics/kindr.git
cd kindr
mkdir build
cd build
cmake ..
sudo make install
cd ../..
rm -rf kindr
```

## Step 12. Build the Code
```
catkin_make
```