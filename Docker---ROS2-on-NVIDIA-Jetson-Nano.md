This page contains info on how to use Docker to run ROS2 images on an NVIDIA Jetson Nano. You should first initialize a Jetson Nano following the tutorial on the wiki page "[Get started on using the NVIDIA Jetson Nano single board computer](https://github.com/HU-ICT-LAB/RobotWars/wiki/Get-started-on-using-the-NVIDIA-Jetson-Nano-single-board-computer)".

# Sections
* [Docker framework]()
* [ROS2 image on Jetson Nano]()
* [Bugs and fixes]()


# Docker framework
Docker is an open platform for developing, shipping, and running applications. Docker enables you to separate your applications from your infrastructure so you can deliver software quickly. With Docker, you can manage your infrastructure in the same ways you manage your applications. Docker provides the ability to package and run an application in a loosely isolated environment called a container. The isolation and security allow you to run many containers simultaneously on a given host. Containers are lightweight and contain everything needed to run the application, so you do not need to rely on what is currently installed on the host. 

These containers are not simple virtual environments simulating a whole operating system. Instead, containers run on your host machine and simulate the infrastructure of an operating system within the boundaries of a container. Therefore any files on the host machine can easily be accessed from a container.

# ROS2 image on Jetson Nano

## Jetson containers
The containers we used to run ROS2 programs on a jetson were made by [Dusty-nv](https://github.com/dusty-nv) and can be found in his [repository](https://github.com/dusty-nv/jetson-containers).

He provides many containers, but you will want to use the latest version. At the time of writing this article, this is `ros:foxy-ros-base-l4t-r32.6.1`

# Bugs and Fixes

## Related issues
**Issues:** [#76](../issues/76), [#124](../issues/124)