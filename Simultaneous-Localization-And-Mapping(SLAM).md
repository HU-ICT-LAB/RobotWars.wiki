Issues: [#55](../issues/55)
# Research SLAM
SLAM is like the name says, an algorithm to map an environment and determine its location in the environment. That can be done easily if there are no error in the localisation since localisation is done mostly by measureing wheel rotation. This is done driving around the evirement and mapping the distance to the obstacels and walls, after which this information is put together in a map. However a robot will have an error because a robot can slip or drift a bit which causes the measured postion and the actual position to defer. 

![error slam](https://github.com/HU-ICT-LAB/RobotWars/blob/development/wiki_pictures/error_slam.png)

SLAM is used to solve this problem by making a loop of all the gatherd information. You let to robot do the mapping at the start without thinking about the error. The only difference is that SLAM saves the previous points and the distance to the previous points of the robot. This will continue until the robot finds a similar view as it has seen at it start positions because this means the robot is back in its starting position. If the measured position between these to points is the different, then SLAM will make an adjustment by pulling the second point to the starting point merging them into one. And since all points are connected to eachother in a chain, all points will be adjusted at the same time. WIth this SLAM created a map of the envirement and becomes capeble to move itself through this envirement.

![closing the loop](https://github.com/HU-ICT-LAB/RobotWars/blob/development/wiki_pictures/slam_closing_loop.gif)

# Applying SLAM to the Robot


## **TODO...**

# Sources:
1. mathworks. (z.d.). What is Slam. Geraadpleegd op 30 augustus 2021, van https://nl.mathworks.com/discovery/slam.html
2. MATLAB. (2020, 5 augustus). Autonomous Navigation. YouTube. Geraadpleegd op 30 oktober 2021, van https://www.youtube.com/playlist?list=PLn8PRpmsu08rLRGrnF-S6TyGrmcA2X7kg
