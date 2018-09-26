Welcome to the INTRALOG-AR_drone wiki!

This repository contains code for ArUco marker detection for [AR Drone 2.0](https://github.com/vinay-kowshik/AR-Drone-ArUco-Tracking/wiki/Useful-Information#parrot-ar-drone-20---power-edition)

# Basic Introduction
AR Drone is a quadcopter. The drone itself runs a proprietary firmware that can be controlled via WiFi using the Android app

In this project, AR Drone 2.0 is being used for the testing and the instructions given below are with respect to the version 2.0 only.

This Wiki steps takes you through the [Installation Procedure](https://github.com/vinay-kowshik/AR-Drone-ArUco-Tracking/wiki/Installation-Procedure) for relevant SDKs on Ubuntu 16.04 LTS

# Requirements
Software Pre-requisites required for running the programs of this repository are listed below. For installation procedure, click here.
* OpenCV (version used in this project is OpenCV 3.4.0)
* OpenCV Contrib Modules (i.e., Extra Modules)
* gcc 4.1+ compiler for compiling C++ codes
* Robot Operating System (ROS) - (ROS KINETIC is used in this project as it is compatible with Ubuntu 16.04 LTS)
* AR Drone Autonomy Drivers (These are the drivers that help laptop to connect to the drone, sending and receiving data from drone)
