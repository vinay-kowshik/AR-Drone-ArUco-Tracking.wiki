# Parrot AR Drone 2.0 - Power Edition
The [Parrot AR Drone 2.0](https://www.parrot.com/us/drones/parrot-ardrone-20-power-edition#reviews) is among the very best quadcopters, produced by French Company Parrot. It is a remote controlled quadcopter designed to be controlled from either of these devices: Android, iOS, Laptops etc. This savvy device is multi-functional. Note that AR in AR Drone means Augmented Reality. So, AR Drone 2.0 has been extensively used in the field of [Augmented Reality](https://en.wikipedia.org/wiki/Augmented_reality). This unmanned aerial vehicle (UAV) thrills users with real-world simulation. With the help of high-definition, 3D graphics, it is almost as if they are piloting a vehicle themselves.

Before Proceeding in this project, Users must know its specifications which is tabulated below:

| Specification | Description |
|----------|----------------------------|
| **Weight** | 380g (420g with indoor hull) |
| **Accuracy** | +/- 2 meters |
| **Frequency** | 5 Hz |
| **Sensors** | 3-axis Accelerometer, Gyroscope, Air Pressure Sensor, Magentometer,Altitude Sensor |
| **Cameras** | **Front Camera:** 720p High Definition Camera with Wide angle lens of 92 degrees diagonal; **Bottom Camera:** QVGA sensor with 64 degrees Wide angle lens to measure the ground speed |
| **Frame Rate** | Front Camera: 30 fps; Bottom camera: 60 fps |
| **Interface Protocols** | USB 2.0; Wi-Fi [802.11n](https://en.wikipedia.org/wiki/IEEE_802.11n-2009) |
| **Maximum Operating Distance** | 164 ft |
| **Battery** | Lithium Polymer - 1500 mAh capacity - allows 36-minutes of flight |

# OpenCV - Open Source Computer Vision
[OpenCV](https://opencv.org/opencv-3-4-1.html) is an open source [Computer Vision](https://en.wikipedia.org/wiki/Computer_vision) library of programming functions mainly aimed at real-time computer vision. In simple language, it is library mainly used for Image Processing. Originally developed by Intel, is a cross-platform library and free for use under the open-source BSD License. 

The library has more than 2500 optimized algorithms, which includes state-of-the-art computer vision and machine learning algorithms. These algorithms can be used to detect and recognize faces, identify objects, Motion Tracking, establish markers to overlay it with Augmented Reality etc. Libraries have been developed for the use various platforms like C++, Python, Java and MATLAB as well and supports on Windows, Linux (Ubuntu), Android & Mac OS. For More Information, [Click Here](https://opencv.org/about.html)

In addition to the [Basic Functions of OpenCV](https://github.com/opencv/opencv/tree/3.4.1), there are extra modules called [opencv_contrib](https://github.com/opencv/opencv_contrib), which contains ArUco modules required for this project. Installation & building of these libraries are explained in this [Page](https://github.com/HAN-AR/INTRALOG-ar_drone/wiki/Installation-Procedure#opencv).

# ROS - Robot Operating System
Robot Operating System (ROS) is robotics middleware (i.e., collection of software frameworks for robot software development). ROS is a component - based infrastructures provided to control lower part of robots (hardware).
It is a distributed framework of processes that enables executables to be individually designed and loosely coupled at runtime. It provides number of libraries and tools to help software developers create robot applications & for more information on How to install these libraries on Ubuntu 16.04 LTS, Read [Wiki on ROS Installation](https://github.com/vinay-kowshik/AR-Drone-ArUco-Tracking/wiki/Installation-Procedure#ros-robot-operating-system). Two very important concepts which needs to be understood well before moving ahead are **_roscore_** & **_rosnode_**.

**_roscore_**: Also called [ROS Master](http://wiki.ros.org/Master), is a fundamental element which coordinates between different nodes connected to it by managing parallel execution and communication between them.

**_rosnode_**: _rosnode_ is simply the code / algorithm which is written by the user and performs as per the user specifications. For more information, visit [ROS Wiki for ROS Nodes](http://wiki.ros.org/Nodes).

The ROS Master stores [topics](http://wiki.ros.org/Topics) (for eg. take-off, land, twist, transform etc.) and services registration over which _rosnode_ exchange messages. Nodes communicate with the Master to report their registration information. As these Nodes communicate with the Master, they can receive information about other registered nodes and make connections as appropriate. Nodes can also connect to each other directly. How this works basically is that, Nodes that subscribe to a topic will request connections from nodes that publish that topic, and will establish that connection over a connection protocol.

![](http://wiki.ros.org/ROS/Concepts?action=AttachFile&do=get&target=ROS_basic_concepts.png)

# ArUco Library and ArUco markers
ArUco is a minimal library for Augmented Reality applications based on [OpenCV](https://github.com/vinay-kowshik/AR-Drone-ArUco-Tracking/wiki/Useful-Information#opencv---open-source-computer-vision). An ArUco marker is a synthetic square marker composed by a wide black border and a inner binary matrix which determines its identifier (ID). The black border facilitates its fast detection in the image and binary codification allows its identification and the application of error detection and correction techniques. The marker size determines the size of the internal matrix. For eg. a 4x4 Marter is a 4x4 Square matrix composed by 16 bits. Binary codification means allocation of binary numbers to black and white boxes of the marker to get the marker ID. To Know more on ArUco markers, Watch this [Video](https://www.youtube.com/watch?v=_gvvK6h-wxg). 

![](https://docs.opencv.org/3.1.0/marker23.jpg)

### Reference Links
* [ArUco - a minimal Library for OpenCV by AVA Research Group](http://www.uco.es/investiga/grupos/ava/node/26)

## Detection & Position Estimation of ArUco Markers
Pose Estimation is of great importance in many computer vision applications: robot navigation, augmented reality etc. This process is based on finding corresponding between points in the real environment and their 2D image projection. This is usually a difficult step, and thus it is common the use of synthetic or fiducial markers to make it easier. The main benefit of these markers is that a single marker provides enough correspondences (its four corners) to obtain the camera pose. Also, the inner binary codification makes them specially robust, allowing the possibility of applying error detection and correction techniques. One such set of markers are ArUco markers which was explained earlier in this page.

General Procedure followed for Pose Estimation is as shown below:

* Step - 1: Marker Creation: This helps to create the ArUco markers of user specification (like 4x4, 5x5, 6x6 etc.), so that those can be printed in order to be placed in the environment. 
* Step - 2: Marker Detection: Given an image where some ArUco markers are visible, the detection process has to return a list of detected markers. Each detected marker includes:
  
   1. The Position of its four corners in the image (in their original order)
   2. The ID of the Marker. 

In the aruco module, the detection is performed by `detectMarkers()` command. The above mentioned two parameters are returned by this command. The command line is `detectMarkers(inputImage, markerDictionary, markerCorners, markerIds)`
* Step - 3: Pose Estimation: The next thing you probably anyone want to do after detecting the marker is to obtain the camera position from them. To perform camera pose estimation you need to know the calibration parameters of your camera. Instructions on how to calibrate the AR Drone 2.0 Front & Bottom camera are explained further in this Page. After calibrating, two matrices called Camera & Distortion Coefficient matrices are used for Pose estimation. The command line depends on whether you want to detect single marker, multiple marker or aruco board or charuco board. In this project, since we want to detect single marker, the command line for pose estimation of single marker is `aruco::estimatePoseSingleMarkers(inputImage, markerLength, CameraMatrix, DistortionMatrix, rvecs, tvecs)`

This command returns two matrices `rvecs` & `tvecs` which are called as Rotation Vector and Translation Vector respectively. Translation Vector gives information on x, y, z points of Marker in 3D space. Rotation Vector gives information of amount of rotation the system has to rotate to align the marker.

## Camera Calibration: 
Calibration Parameters are Camera Matrix & [Distortion](https://en.wikipedia.org/wiki/Distortion_%28optics%29) Matrix (You can read about them [here](https://docs.opencv.org/2.4/doc/tutorials/calib3d/camera_calibration/camera_calibration.html)). _**AR Drone 2.0 Front Camera has Barrel type of distortion**_ where an image is mapped around a sphere (or barrel). For accurate pose estimation, the distortion also has to be considered

![](https://docs.opencv.org/2.4/_images/distortion_examples.png)

Generally, camera calibration is carried out using **_Checker Board (also called as chess board)_** which is shown in the above image. The image is available in docs folder of this repository. There are two methods to calibrate the Front camera of AR Drone. 
* Using OpenCV function `calibrateCamera()`. To know more information on command usage & its syntax, Visit this [Page](https://docs.opencv.org/3.1.0/d9/d0c/group__calib3d.html#ga687a1ab946686f0d85ae0363b5af1d7b)
* Using camera calibrator provided by ROS: ROS provides package for camera calibration of monocular camera using an 8x6 chessboard. The command is written below. This command can be directly run on terminal. Camera calibrator subscribes to ROS raw image topics, and presents a calibration window. The calibration window shows the current images from the cameras, highlighting the checkerboard. When the user presses the **CALIBRATE** button, the node computes the camera calibration parameters. When you click on the **SAVE** button after a successful calibration, the data (calibration data and images used for calibration) will be written to `/tmp/calibrationdata.tar.gz`. When the user clicks **COMMIT**, the node uploads these new calibration parameters to the camera driver using a service. 

        rosrun camera_calibration cameracalibrator.py --size 8x6 --square <square side length> image:=/my_camera/image camera:=/my_camera

    Example of calibrator command using 8x6 chess board with square length of 108mm - 

        rosrun camera_calibration cameracalibrator.py --size 8x6 --square 0.108 image:=/my_camera/image camera:=/my_camera

### Reference Links
* [Detection of ArUco Markers - OpenCV Documentation](https://docs.opencv.org/3.1.0/d5/dae/tutorial_aruco_detection.html)
* [Camera Calibration - ROS Package for Calibration - ROS Documentation](http://wiki.ros.org/camera_calibration)