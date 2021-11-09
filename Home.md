# RobotWars

**Robotwars** is a project designed for the introduction day of HBO-ICT on Hogeschool Utrecht where we are making RoboMasters, a learning robot made by DJI, play lasergame autonomously. The project takes place in Q3 and Q4 of 2021. On this page you will find an overview of all of the pages with information about:
* [How to use the RoboMasters.](https://github.com/HU-ICT-LAB/RobotWars/wiki#how-to-use-the-robomasters)
* How to use the other technologies.
* Decisions we have made.
* Stakeholders.

You can also use the pages tab in the top-right corner to view all of the pages.

## How to use the RoboMasters.
When the robots are completely stock they can only be controlled by the app made by DJI. You can do some programming in this app but for the goal of this project this is not enough. We need to modify the RoboMasters' software to get in full control of the RoboMaster. 
* [You can learn more about the modification](https://github.com/HU-ICT-LAB/RobotWars/wiki/Enabeling-the-API-on-S1).
* When the robot is modified you can use several sdk's, [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Comparison-summary-between-diffent-SDK's-and-it-uses) we have compared them.
* Learn more about controlling the RoboMaster via the app and python(with sdk) [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Connect-the-RoboMaster-with-the-app-or-Python-Script.).

## Connectivity
There are two ways of connecting the robomaster, you can connect directly via the app or you can use a network. If we want to use multiple robots at the same we will need to setup a network.
* Learn more about connecting via the app [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Connect-the-RoboMaster-with-the-app-or-Python-Script.).
* Learn more about how connecting via a network works [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Connect-multiple-robomasters-to-a-single-point).

## Central Hub/Server _(work in progress*)_
To be able to control all of the RoboMasters via a single point we need something like a hub or server. For now we're not quite sure how we are going to do this but we're in the middle of all the research.
* You can learn about the server and its requirements [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Server-and-its-requirements).
* Learn about connecting the RoboMaster via websockets [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Connect-the-robomaster-to-the-server). 

## FrontEnd
The server also needs a usable interface, we've made a webapp for that. 
* You can find more information about the webapp and our decisions [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Frontend).


## Artificial Intelligence _(work in progress*)_
The RoboMaster will need features like tracking and driving/shooting autonomously. We've done alot of research and made some test scripts.
* [Here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Robot-Basic-Vision-Functionalities) you can learn about the basic vision functionalities of the RoboMaster.
* [Here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Tracking-stuff-using-OpenCV) you can learn about tracking with OpenCV.
* You can find information about OpenAI Gym Environment(reinforcement learning) [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/OpenAI-Gym-Environment).
* [Here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Simultaneous-Localization-And-Mapping(SLAM)) you can learn about environment mapping with SLAM.

## RoboMaster Expandability _(work in progress*)_
The RoboMaster will get an extra "brain" to give it alot of expandability options. This will also allow us to use Robot Operating System(ROS). We have also done alot of research about potential addons and what we can do with the RoboMaster.
* Learn about the basics of the RoboMaster's parts [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Hardware-Interface-Overview) and [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/S1---Hardware-Details).
* Learn about ROS basics [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Robot-Operating-System).
* Learn how to use the NVIDIA Jetson [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Get-started-on-using-the-NVIDIA-Jetson-Nano-single-board-computer).
* Learn how to power the NVIDIA Jetson [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Powering-an-NVIDIA-Jetson-Nano-2GB-using-a-mobile-power-source).
* Find information about installing ROS on a microcontroller [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Guide-on-installing-and-testing-the-ROS2-framework-on-a-microcontroller).
* You can learn about controlling the RoboMaster with an external microcontroller [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/How-to-control-the-RoboMaster-with-an-External-Microcontroller-and-with-what-communication-protocols-and-hardware-interfaces).
* Learn how to read the RoboMasters' camera input [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Reading-Camera-Input-from-RoboMaster-S1).
* Learn how the RoboMaster moves [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/RoboMaster-S1-movement-capabilities.).


## Stakeholders
We've also done a stakeholder analysis which you can find [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Stakeholders-analysis).

## Extra
***Work in progress** means that we are still physically working on and researching that part of the project.

**RoboMaster** refers to the [DJI RoboMaster S1](https://www.dji.com/nl/robomaster-s1). 