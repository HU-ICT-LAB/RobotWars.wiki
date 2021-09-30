**Issues:** [#9](../issues/9) [#17](../issues/17)

# How to control the RoboMaster with an External Microcontroller and with what communication protocols and hardware interfaces
This page contains info on and a HowTo on controlling and communicating with the RoboMatser S1 using a microcontroller

## Sections
* Hardware Interfaces
* Control using Raspberry PI

## Hardware Interfaces
There are three communication methods between a microcontroller and a RoboMaster: 
### USB
Communication using USB is relatively straightforward, allowing for quick, fast, and easy communication. 
Requirements: The external microcontroller must have a type-A USB interface and support the [RNDIS](https://en.wikipedia.org/wiki/RNDIS) function.

<img src="https://github.com/HU-ICT-LAB/RobotWars/blob/main/wiki_pictures/smart_central_controller__USB.png" width="250" height="250">

HowTo:
1. Turn on the S1 
2. Connect the microcontroller to the smart central control of the S1 using a USB cable
3. Use the plaintext SDK to directly control the RoboMaster.


### WiFi
### UART

## Control using Raspberry PI