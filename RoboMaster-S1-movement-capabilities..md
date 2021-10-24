Issue: [#6](../issues/6)
# Which actions can the RoboMaster perform in terms of movement?
## Driving directions
The RoboMaster has omni-wheels instead of normal wheels as stated in: [S1 Hardware Details](https://github.com/HU-ICT-LAB/RobotWars/wiki/S1---Hardware-Details). With these wheels de RoboMaster can drive in all direction in an 360 degree radius around himself. This that the RoboMaster can drive not just Forward and backward, but also sideways or an combination where the RoboMaster goes Forward/Backward while at the same time sideways. 

## Gimbal limitations
The RoboMaster Blaster can turn around 540 degrees or 270 degrees in both directions when facing forward. With this the RoboMaster can aim in all directions without moving its chassis. Besides the ability to turn left or richt, the RoboMasters Blaster also has the ability to move up and down. When facing forward, the Blaster can move 24 degrees down and 41 degrees up.

# Code to perform the movement actions
There are already lots of examples for the code necessary to make the RoboMaster perform these actions. The links for Driving are:
> [Official Chassis Action](https://robomaster-dev.readthedocs.io/en/latest/python_sdk/robomaster.html#robomaster-chassis) (half chinese) or
> [Github Chassis Code examples](https://github.com/dji-sdk/RoboMaster-SDK/tree/master/examples/02_chassis)

The links for the Gimbal movements are:
> [Official Gimbal Action](https://robomaster-dev.readthedocs.io/en/latest/python_sdk/robomaster.html#module-robomaster.gimbal) (half chinese) or
> [Github Gimbal Code examples](https://github.com/dji-sdk/RoboMaster-SDK/tree/master/examples/03_gimbal)

