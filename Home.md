# RobotWars

**Robotwars** is a project designed for the introduction day of HBO-ICT on Hogeschool Utrecht where we are making RoboMasters, a learning robot made by DJI, play lasergame autonomously. The project takes place in Q3 and Q4 of 2021. On this page you will find an overview of all of the pages with information about:
* How to use the RoboMasters.
* How to use the other technologies.
* Decisions we have made.
* Stakeholders.

You can also use the pages tab in the top-right corner to view all of the pages.

## How to use the RoboMasters.
When the robots are completely stock they can only be controlled by the app made by DJI. You can do some programming in this app but for the goal of this project this is not enough. We need to modify the RoboMasters' software to get in full control of the RoboMaster. 
* [Enabling the API on S1](https://github.com/HU-ICT-LAB/RobotWars/wiki/Enabeling-the-API-on-S1).
* [Comparison summary between different SDK's and its uses](https://github.com/HU-ICT-LAB/RobotWars/wiki/Comparison-summary-between-different-SDK's-and-it-uses)
* [RoboMasterPy Framework SDK](https://github.com/HU-ICT-LAB/RobotWars/wiki/RoboMasterPy-Framework-SDK)

## Connectivity
There are two ways of connecting the RoboMaster, you can connect directly via the app or you can use a network. If we want to use multiple robots at the same time we will need to set up a network.
* [Connect the RoboMaster with the app or Python Scripts](https://github.com/HU-ICT-LAB/RobotWars/wiki/Connect-the-RoboMaster-with-the-app-or-Python-Script.).
* [Connect multiple RoboMasters to a single point](https://github.com/HU-ICT-LAB/RobotWars/wiki/Connect-multiple-robomasters-to-a-single-point).

## Central Hub/Server _(work in progress*)_
To be able to control all of the RoboMasters via a single point we need something like a hub or server. For now we're not quite sure how we are going to do this but we're in the middle of all the research.
* [Connection between frontend and hub/server](https://github.com/HU-ICT-LAB/RobotWars/wiki/Connection-between-server-hub-and-frontend).
* [Connect the RoboMaster to the server](https://github.com/HU-ICT-LAB/RobotWars/wiki/Connect-the-robomaster-to-the-server). 
* [Database comparison](https://github.com/HU-ICT-LAB/RobotWars/wiki/Database-Comparison)

## User interface
The server also needs a usable interface, we've made a webapp for that. 
* [React frontend](https://github.com/HU-ICT-LAB/RobotWars/wiki/React-frontend).

## Artificial Intelligence _(work in progress*)_
The RoboMaster will need features like tracking and driving/shooting autonomously. We've done a lot of research and made some test scripts.
* [Robot Basic Vision Functionalities](https://github.com/HU-ICT-LAB/RobotWars/wiki/Robot-Basic-Vision-Functionalities)
* [Tracking stuff using OpenCV](https://github.com/HU-ICT-LAB/RobotWars/wiki/Tracking-stuff-using-OpenCV)
* [Information about OpenAI Gym Environment(reinforcement learning)](https://github.com/HU-ICT-LAB/RobotWars/wiki/OpenAI-Gym-Environment).
* [Simultaneous Localization And Mapping(SLAM)](https://github.com/HU-ICT-LAB/RobotWars/wiki/Simultaneous-Localization-And-Mapping(SLAM))
* [ArUco Codes](https://github.com/HU-ICT-LAB/RobotWars/wiki/ArUco-codes)
* [Path finding using RRT*](https://github.com/HU-ICT-LAB/RobotWars/wiki/Path-finding-using-RRT*)
* [Reinforcement Learning Models](https://github.com/HU-ICT-LAB/RobotWars/wiki/Reinforcement-Learning-Models)
* [Experience to Policy Pipeline](https://github.com/HU-ICT-LAB/RobotWars/wiki/Experience-to-Policy-Pipeline)
* [Reinforcement Learning Pipeline Custom Replay Buffer](https://github.com/HU-ICT-LAB/RobotWars/wiki/Reinforcement-Learning-Pipeline-Custom-Replay-Buffer)
* [Reinforcement Learning Pipeline Reward Function](https://github.com/HU-ICT-LAB/RobotWars/wiki/Reinforcement-Learning-Pipeline-Reward-Function)


## RoboMaster Expandability _(work in progress*)_
The RoboMaster will get an extra "brain" to give it a lot of expandability options. This will also allow us to use the Robot Operating System(ROS). We have also done a lot of research about potential addons and what we can do with the RoboMaster.

### NVIDIA Jetson Nano 
* [Get started guide](https://github.com/HU-ICT-LAB/RobotWars/wiki/Get-started-on-using-the-NVIDIA-Jetson-Nano-single-board-computer).
* [Hardware interface](https://github.com/HU-ICT-LAB/RobotWars/wiki/NVIDIA-Jetson-Nano-hardware-interface#sources).
* [Powering an NVIDIA Jetson Nano 2GB using a mobile power source](https://github.com/HU-ICT-LAB/RobotWars/wiki/Powering-an-NVIDIA-Jetson-Nano-2GB-using-a-mobile-power-source).
* [Guide on ROS2 on Jetson Nano using Docker image](https://github.com/HU-ICT-LAB/RobotWars/wiki/Docker-and-ROS2-on-NVIDIA-Jetson-Nano).


### Other 
* [Guide on installing and testing the ROS2 framework on a microcontroller](https://github.com/HU-ICT-LAB/RobotWars/wiki/Guide-on-installing-and-testing-the-ROS2-framework-on-a-microcontroller).
* [Controlling the RoboMaster with an External Microcontroller](https://github.com/HU-ICT-LAB/RobotWars/wiki/Controlling-the-RoboMaster-with-an-External-Microcontroller).
* [Reading Camera Input from RoboMaster S1](https://github.com/HU-ICT-LAB/RobotWars/wiki/Reading-Camera-Input-from-RoboMaster-S1).
* [RoboMaster S1 movement capabilities.](https://github.com/HU-ICT-LAB/RobotWars/wiki/RoboMaster-S1-movement-capabilities.).
* Learn about the basics of the RoboMaster's parts [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Hardware-Interface-Overview) and [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/S1---Hardware-Details).
* [Robot Operating System(ROS)](https://github.com/HU-ICT-LAB/RobotWars/wiki/Robot-Operating-System(ROS)).

### New Robot Parts
* [Creating Robot Parts](https://github.com/HU-ICT-LAB/RobotWars/wiki/Creating-our-own-extra-parts-for-the-S1-overview)

## Github information
* [Our Github Branch Protection.](https://github.com/HU-ICT-LAB/RobotWars/wiki/Github-Branch-Protection)
* [Basic Github Knowledge.](https://github.com/HU-ICT-LAB/RobotWars/wiki/Learning-how-to-use-Github)

## Stakeholders
* [Stakeholders Analysis](https://github.com/HU-ICT-LAB/RobotWars/wiki/Stakeholders-analysis).

## Extra
***Work in progress** means that we are still physically working on and researching that part of the project.

**RoboMaster** refers to the [DJI RoboMaster S1](https://www.dji.com/nl/robomaster-s1). 

