# RobotWars

**Robotwars** is a project designed for the introduction day of HBO-ICT on Hogeschool Utrecht where we are making RoboMasters, a learning robot made by DJI, play lasergame autonomously. The project takes place in Q3 and Q4 of 2021. On this page you will find an overview of all of the pages with information about:
* How to use the RoboMasters and how to connect them.
* The decisions we've made.
* How we are using the technologies.
* The hardware of the RoboMaster, the server and the network.
* Expandability of the RoboMaster.

## How to use the RoboMasters.
When the robots are completely stock they can only be controlled by the app made by DJI. You can do some programming in this app but for the goal of this project this is not enough. We need to modify the RoboMasters' software to get in full control of the RoboMaster. 
* You can learn more about the modification [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Enabeling-the-API-on-S1).
* When the robot is modified you can use several sdk's, [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Comparison-summary-between-diffent-SDK's-and-it-uses) we have compared them.
* Learn more about controlling the RoboMaster via the app and python(with sdk) [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Connect-the-RoboMaster-with-the-app-or-Python-Script.).

## Connectivity
There are two ways of connecting the robomaster, you can connect directly via the app or you can use a network. If we want to use multiple robots at the same we will need to setup a network.
* Learn more about connecting via the app [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Connect-the-RoboMaster-with-the-app-or-Python-Script.).
* Learn more about how connecting via a network works [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Connect-multiple-robomasters-to-a-single-point).

## Central Hub/Server (work in progress)
To be able to control all of the RoboMasters via a single point we need something like a hub or server.
* You can learn about the server and its requirements [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Server-and-its-requirements).
* Learn about connecting the RoboMaster via websockets [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Connect-the-robomaster-to-the-server). 

## FrontEnd
The server also needs a usable interface, we've made a webapp for that. 
* You can find more information about the webapp and our decisions [here](https://github.com/HU-ICT-LAB/RobotWars/wiki/Frontend)




