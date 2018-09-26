# OpenCV
In this section, you will see how to install [OpenCV](https://github.com/vinay-kowshik/AR-Drone-ArUco-Tracking/wiki/Useful-Information#opencv---open-source-computer-vision) in Ubuntu for C++
The following steps have been tested for Ubuntu 16.04 LTS, but should work with other distros as well.
### Required Packages:
* GCC 4.4.x or later (This is C++ Compiler)
* CMake 2.8.7 or higher (This is to build the libraries on to Ubuntu)
* pkg-config
* GTK+2.x or higher, including headers (libgtk2.0-dev)
* Python 2.6 or later and Numpy 1.5 or later with developer packages
* ffmpeg or libav development packages: libavcodec-dev, libavformat-dev, libswscale-dev

### Step - 1: Updating Ubuntu
Open the terminal. On opening the terminal, enter the following commands

    sudo apt-get update
    sudo apt-get upgrade
### Step - 2: Install GCC Compiler and other essential Packages
    sudo apt-get install build-essential
    sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
    sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev
    sudo apt-get install libjpeg-dev libpng-dev libtiff5-dev libjasper-dev libdc1394-22-dev libeigen3-dev libtheora-dev libvorbis-dev libxvidcore-dev libx264-dev sphinx-common libtbb-dev yasm libfaac-dev libopencore-amrnb-dev libopencore-amrwb-dev libopenexr-dev libgstreamer-plugins-base1.0-dev libavutil-dev libavfilter-dev libavresample-dev
### Step - 3: Getting OpenCV from the Git Repository
This clones all the files from opencv.git and opencv_contrib.git on to your hard-drive.
    
    git clone https://github.com/opencv/opencv.git
    git clone https://github.com/opencv/opencv_contrib.git
Now that you can see two folders created in Home Directory - namely opencv & opencv_contrib
ArUco module is a part of opencv_contrib folder. Now that we have downloaded the relevant files, Let's go ahead and build OpenCV & OpenCV_Contrib Modules on to Ubuntu.
### Step - 4: Building OpenCV from Source Using CMake
As an initial step, lets create a folder called "build", into which the OpenCV & OpenCV_Contrib modules are built.
Follow the below commands in terminal
    
    cd opencv
    mkdir build
    cd build
    cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local ..
    cmake -DOPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules ..
    make -j7    (Note: This is to build 7 jobs in parallel; basically to accelerate the build process)
    sudo make install
    echo '/usr/local/lib' | sudo tee --append /etc/ld.so.conf.d/opencv.conf
    sudo ldconfig
    echo 'PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/usr/local/lib/pkgconfig' | sudo tee --append ~/.bashrc (Note: This command is to add OpenCV environment variables automatically to the bash session every time when a new shell is launched)
    echo 'export PKG_CONFIG_PATH' | sudo tee --append ~/.bashrc
    source ~/.bashrc
Now you are ready to use OpenCV & OpenCV_Contrib libraries.
### Now to check if OpenCV is installed on a machine, run the following command
    pkg-config --modversion opencv

### Reference Links
* [OpenCV: Installation in Linux - OpenCV Documentation](https://docs.opencv.org/trunk/d7/d9f/tutorial_linux_install.html)
* [How to Install OpenCV in Ubuntu 16.04 LTS for C++ - From CODEBIND](http://www.codebind.com/cpp-tutorial/install-opencv-ubuntu-cpp/)
* [Installing OpenCV 3.2.0 with Contrib modules in Ubuntu 16.04 LTS - Sebastian Montabone Blog](http://www.samontab.com/web/2017/06/installing-opencv-3-2-0-with-contrib-modules-in-ubuntu-16-04-lts/)

# ROS (Robot Operating System)
This project requires another software platform called [Robot Operating System (ROS)](https://github.com/vinay-kowshik/AR-Drone-ArUco-Tracking/wiki/Useful-Information#ros---robot-operating-system).
ROS is an open-source, meta-operating system for robots. ROS is a component-based infrastructure provided to control hardware of robots. It provides libraries and tools to help software developers create robot applications. For more information on ROS, visit [ROS Wiki](http://wiki.ros.org/ROS/Introduction).
## ROS Installation on Ubuntu 16.04 LTS
Following steps are for installing ROS Distro version **ROS KINETIC** which is compatible only on **Ubuntu 15.10** & **Ubuntu 16.04**.
### Step - 1: Configure your Ubuntu repositories
This step is optional. If any errors found during the ROS installation, you need to attend this Step.
In this step, Configure your Ubuntu repositories to allow "restricted", "universe" & "multiverse". For configurations steps, follow the instructions given in this [Ubuntu Guide](https://help.ubuntu.com/community/Repositories/Ubuntu).
### Step - 2: Setup your sources.list
Setup your computer to accept software from packages.ros.org.

    sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
### Step - 3: Setup the ROS Keys
    sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
If errors occur in connecting keyserver, you can use either of the below commands

    sudo apt-key adv --keyserver hkp://pgp.mit.edu:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
or

    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
### Step - 4: Installation of ROS Kinetic
First, let us ensure that Ubuntu package index is up to date by using following command

    sudo apt-get update
Now let us install Desktop full version of ROS Kinetic which is also recommended by ROS Wiki.
Command is reported here:

    sudo apt-get install ros-kinetic-desktop-full
### Step - 5: Initializing rosdep
Before you can use ROS, you will need to initialize **rosdep**. **rosdep** enables you to easily install system dependencies for source you want to compile and is required to run some core components in ROS

    sudo rosdep init
    rosdep update
### Step - 6: Environment Setup
It's convenient if the ROS environment variables are automatically added to your bash session every time when a new shell is launched.

    echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
    source ~/.bashrc
**If more than one ROS distribution is installed, _~/.bashrc_ must only source the _setup.bash_ for the version used currently.**
To change the environment of the current shell, use the following command:

    source /opt/ros/kinetic/setup.bash
### Step - 7: Dependencies for building packages
To create and manage own ROS Packages, a useful tool for work into ROS is **rosinstall**. **_rosinstall_** is a frequently used command-line tool in ROS which enables to easily download many source trees for ROS packages with one command. To install this tool on Ubuntu, run the following command:

    sudo apt-get install python-rosinstall
### Reference Links
* [Ubuntu Install of ROS Kinetic - ROS.org Documentation](http://wiki.ros.org/kinetic/Installation/Ubuntu)
* [Ubuntu Repositories - Ubuntu Official Documentation](https://help.ubuntu.com/community/Repositories/Ubuntu)

## ROS Workspace Creation
It is necessary to create a ROS Workspace, which as the name implies, is the area of computer memory where all the files connected to ROS Projects are stored. This is done using following commands:

    mkdir -p ~/catkin_ws/src
    cd ~/catkin_ws/src
    catkin_init_workspace
After executing the commands, it is possible to build workspace. It is important because later after every change in your program, we need to use this command mentioned below to compile the program:

    cd ~/catkin_ws/
    catkin_make
## Installation of **_ardrone autonomy_** driver
_ardrone-autonomy_ is a ROS driver for _Parrot AR Drone Quadcopter_. This driver has been designed based on [Official AR Drone SDK version 2.0](https://jpchanson.github.io/ARdrone/ParrotDevGuide.pdf) and supports both AR Drone 1.0 and AR Drone 2.0.
On supported Ubuntu Platform and for depending on ROS Distro, you can install the driver by running the below given command `sudo apt-get install ros-*-ardrone-autonomy` (Here * means your ROS distribution like Indigo, Hydro, Kinetic etc.)
Here, since we are using ROS Kinetic Distribution, the command will be modified as written below
    
    sudo apt-get install ros-kinetic-ardrone-autonomy
Alternate way to install the driver is to compile and install from the source code from Git Repository as shown below

    cd ~/catkin_ws/src
    git clone https://github.com/AutonomyLab/ardrone_autonomy.git -b indigo-devel  (Note: This is for ROS Indigo as it is mentioned _indigo-devel_ at the end of the command. But also tested on ROS Kinetic. It is working perfectly)
    cd ..
    rosdep install --from-paths src -i
    catkin_make
If needed to compile for older ROS Distros or if it is bound to use rosbuild in any case, Please check the _fuerte-devel_ branch instead of _indigo-devel_ branch.

## ROS Package Creation
When the workspace is created, it is needed to create Catkin Package. This is a package where all the files connected to one specific project are stored. The recommended method of working with catkin packages is creating it inside the catkin workspace. For a package to be considered as Catkin Package, it must meet a few requirements:
* The package must contain a Catkin compliant **_package.xml_** file.
* The package must contain a **_CMakeLists.txt_** which uses catkin.
* There can be no more than one package in each folder.
For this project, Note that the following dependencies are required in the package for the programs to be compiled:
* ardrone_autonomy
* geometry_msgs
* roscpp
* sensor_msgs
* std_msgs
* geographic_msgs
* image_transport
* cv_bridge

To create Catkin Package, execute the command below:

    cd ~/catkin_ws/src     (Note: Run this command if you are not in the `catkin_ws/src` directory. Else not required)
    catkin_create_pkg ros_opencv ardrone_autonomy geometry_msgs roscpp sensor_msgs std_msgs geographic_msgs image_transport cv_bridge
Now to build the packages in the catkin workspace:

    cd ~/catkin_ws
    catkin_make
After building the workspace, a similar structure will be created in the devel subfolder of `catkin_ws` as usually found under `/opt/ros/ROSDISTRO_NAME`, in our case, it is `/opt/ros/kinetic`.
Next is to add this newly build workspace into ROS Environment. This is done by sourcing the generated setup file using the following command in the terminal

    /catkin_ws/devel/setup.bash
In the end, in the build folder of package, one command is needed like one shown below

    cmake ..

### Reference Links
* [Creating a Workspace for Catkin - ROS.org Documentation](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)
* [Creating a ROS Package - ROS.org Documentation](http://wiki.ros.org/ROS/Tutorials/CreatingPackage)
* [AR Drone Autonomy Documentation- ROS Driver for Parrot AR Drone](http://ardrone-autonomy.readthedocs.io/en/latest/index.html)

## Launching the ROS & AR Drone Autonomy Driver to access Video stream of Front and Bottom Camera, To take off & Land the Drone
In order to access the Front & Bottom Camera stream, It required to first run `roscore` in one terminal. This launches ROS and then run `rosrun ardrone_autonomy ardrone_driver` in another terminal. This is similar to booting Windows OS and then accessing the files. When both of these commands are running in the background, now it's time to run `rosrun image_view image_view image:=/ardrone/front/image_raw` in the third terminal. This opens another window showing the Front camera video stream. Now to take off and land, run the following commands in 4th terminal - `rostopic pub -1 ardrone/takeoff std_msgs/Empty` (it takes off the drone) & `rostopic pub -1 ardrone/land std_msgs/Empty` (it lands the drone). So to summarize - 
* Terminal - 1: Run `roscore` to launch ROS
* Terminal - 2: Run `rosrun ardrone_autonomy ardrone_driver` to launch Drone driver
* Terminal - 3: Run `rosrun image_view image_view image:=/ardrone/front/image_raw` for front cam video
* Terminal - 4: Run `rostopic pub -1 ardrone/takeoff std_msgs/Empty` to take off and `rostopic pub -1 ardrone/land std_msgs/Empty`

### Reference Links:
 * [_roswtf_ - Tool to diagnose issues with running ROS Systems](http://wiki.ros.org/roswtf)
 * [ROS Cheatsheet - Which has list of important ROS Commands](https://github.com/ros/cheatsheet/releases)
 * [Alternate Way to access Drone Cameras & to perform Take-off & Landing for AR Drone 2.0](https://edu.gaitech.hk/drones/ar_parrot_2/ar-parrot-2-ros.html#working-with-real-drone)
 * [Reading from AR Drone - AR Drone Autonomy Documentation](http://ardrone-autonomy.readthedocs.io/en/latest/reading.html#cameras)
 * [Error No. 66 - Publisher failed to contact Master (AR Drone Autonomy GitHub Issues Page)](https://github.com/AutonomyLab/ardrone_autonomy/issues/66)
 * http://wiki.ros.org/cv_bridge/Tutorials/UsingCvBridgeToConvertBetweenROSImagesAndOpenCVImages

Next Page: [Useful Information on ArUco Detection & Pose Estimation, About CV_Bridge & More about OpenCV, ROS and AR Drone 2.0](https://github.com/vinay-kowshik/AR-Drone-ArUco-Tracking/wiki/Useful-Information)