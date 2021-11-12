This page contains basic hardware and system info as well as a how-to guide on how to get started for the NVIDIA Jetson Nano.

# Sections
* [Overview](https://github.com/HU-ICT-LAB/RobotWars/wiki/Get-started-on-using-the-NVIDIA-Jetson-Nano-single-board-computer#overview)
* [Quick How-to get started](https://github.com/HU-ICT-LAB/RobotWars/wiki/Get-started-on-using-the-NVIDIA-Jetson-Nano-single-board-computer#quick-how-to-get-started)
* [Interfaces](https://github.com/HU-ICT-LAB/RobotWars/wiki/Get-started-on-using-the-NVIDIA-Jetson-Nano-single-board-computer#interfaces)

# Overview
Just like a raspberry pi, the NVIDIA Jetson Nano Developer Kit is a single-board computer (SBC). This means that it's a complete computer with an operating system, memory, input/output, etc. The Jetson Nano is built with the purpose of running AI for makers, learners and developers in a low-power easy-to-use platform. It has the following specifications:

<dl>
  <dt>Processor</dt>
  <dd>Quad-core ARM Cortex-A57 MPCore processor</dd>
  <dt>Memory</dt>
  <dd>4-GB LPDDR4 or 2GB LPDDR4</dd>
  <dt>GPU</dt>
  <dd>NVIDIA Maxwell architecture with 128 NVIDIA CUDA® cores</dd>
  <dt>Storage</dt>
  <dd>16 GB eMMC 5.1</dd>
</dl>

# Quick How-to get started
The official ["Get-started Jetson Nano 2GB" tutorial](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-2gb-devkit#intro) on the NVIDIA developer website is quite extensive. Follow the tutorial on their website in order to boot up the Jetson Nano for the first time.

# Interfaces

## Quick Overview

<img src="https://github.com/HU-ICT-LAB/RobotWars/blob/main/wiki_pictures/JetsonNano_interfaces__front.png" width="600" height="350">
<img src="https://github.com/HU-ICT-LAB/RobotWars/blob/main/wiki_pictures/JetsonNano_interfaces__rear.png" width="600" height="350">

**Jetson Nano 2GB Front and Bottom View**

## Carrier Board Layout
<img src="https://github.com/HU-ICT-LAB/RobotWars/blob/main/wiki_pictures/JetsonNano_interfaces__top.png" width="750" height="400">
<img src="https://github.com/HU-ICT-LAB/RobotWars/blob/main/wiki_pictures/JetsonNano_interfaces__bottom.png" width="600" height="400">

[DS1] Power LED; lights when the developer kit is powered on

[J1] SO-DIMM connector for Jetson module. Module is pre-assembled on the developer kit

[J2] USB Type C power connector for 5V⎓3A power supply. See power section

[J3] RJ45 ethernet connector. See networking section

[J4] HDMI connector

[J5] Camera connector for MIPI-CSI2 camera. See camera section

[J6] [40-pin header](https://github.com/HU-ICT-LAB/RobotWars/wiki/Get-started-on-using-the-NVIDIA-Jetson-Nano-single-board-computer/_edit#40-pin-header-j6) : Includes power pins ( +5V/+3.3V) and interface signal pins for I2C (2x), UART, SPI (2x), I2S, and GPIOs

[J7] [4-pin fan control header](https://github.com/HU-ICT-LAB/RobotWars/wiki/Get-started-on-using-the-NVIDIA-Jetson-Nano-single-board-computer/_edit#4-pin-fan-header-j7). Pulse Width Modulation (PWM) output and tachometer input are supported

[J8] Optional coin-cell socket

[J9] USB 3.0 type A connector. Limited to 1A total power delivery

[J10] Stack of two USB 2.0 type A connectors supporting Host Mode only

[J11] Optional [button header](https://github.com/HU-ICT-LAB/RobotWars/wiki/Get-started-on-using-the-NVIDIA-Jetson-Nano-single-board-computer/_edit#8-pin-button-header-j11) (2x4); Includes connections for Reset/Force Recovery/Power Buttons, and Auto-power-on disable

[J12] [Button header](https://github.com/HU-ICT-LAB/RobotWars/wiki/Get-started-on-using-the-NVIDIA-Jetson-Nano-single-board-computer/_edit#12-pin-button-header-j12) (1x12); Includes connections for power LED, Reset/Force Recovery/Power Buttons, UART, and Auto-power-on disable

[J13] Micro-USB 2.0 connector supporting Recovery Mode and Device Mode


## 40-Pin Header (J6)
The 40-pin header provides access to power, ground, and interface signal pins.

<ul>
  <li>Power pins</li>
  <ul>
    <li>There are two 3.3V power pins and two 5V power pins. These are not switchable; power is always available when the developer kit is connected to power.</li>
    <li>The two 5V pins can be used to power the developer kit at 2.5A each. (Do not power the developer kit via these pins and USB-C connector at the same time.)</li>
  </ul>##  
  <li>Interface signal pins</li>
  <ul>
    <li>All signals use 3.3V levels</li>
    <li>By default, all interface signal pins are configured as GPIOs, except those supporting I2C and UART
    </li>
  </ul>  
</ul> 

  
<img src="https://github.com/HU-ICT-LAB/RobotWars/blob/main/wiki_pictures/JetsonNano_interfaces__40-pin-header.png" width="725" height="700">

## 12-Pin Button Header (J12)
This header provides GPIO to control the state of the board. Enclosures for the developer kit can connect to this header.

<img src="https://github.com/HU-ICT-LAB/RobotWars/blob/main/wiki_pictures/JetsonNano_interfaces__12-pin-button-header.png" width="175" height="500">

Pin | Name | Description | Power 
----|------|-------------|-------
1 | Power LED - | Connects to LED Cathode to indicate System Sleep/Wake (Off when system in sleep mode) | +5V
2 | Power LED + | Connects to LED Anode | +5V
3 | UART2_RXD | Receive | +3.3V
4 | UART2_TXD | Transmit | +3.3V
5 | Latch | Connect pin 5 and pin 6 to disable Auto-Power-On and require power button press (or equivalent) | +5V
6 | Latch Set Button | Connect pin 5 and pin 6 to disable Auto-Power-On and require power button press | +5V
7 | Ground | | 
8 | Reset Button | Connect the normally open button to pin 7 and pin 8. Press button to initiate system reset | +1.8V
9 | Ground | |
10 | Recovery Mode Button | Connect the normally open button to pin 9 and pin 10. Hold button down while powering on the system to put it in USB Force Recovery mode | +1.8V
11 | Ground | | 
12 | Power Button | Connect the normally open button to pin 11 and pin 12. Temporarily press button to initiate power-on if Auto-Power-On disabled (pin 5 and pin 6 connected) | +5V

## 8-Pin Button Header (J11)
This is an alternate 8-Pin (2x4) button header that can be soldered on the carrier board in location J11 and used in alternative of the main button header.

<img src="https://github.com/HU-ICT-LAB/RobotWars/blob/main/wiki_pictures/JetsonNano_interfaces__8-pin-button-header.png" width="400" height="200">

Pin | Name | Description | Power 
----|------|-------------|-------
1 | Power Button | Connect the normally open button to pin 1 and pin 2. Temporarily press button to initiate power-on if Auto-Power-On disabled (pin 7 and pin 8 connected) | +5V
2 | Ground | | 
3 | Force Recovery Button | Connect the normally open button to pin 3 and pin 4. Hold button down while powering on the system to put it in USB Force Recovery mode | +1.8V
4 | Ground | | 
5 | Reset Button | Connect the normally open button to pin 5 and pin 6. Press button to initiate system reset | +1.8V
6 | Ground | | 
7 | Latch Set Button | Connect pin 7 and pin 8 to disable Auto-Power-On and require power button press | +5V 
8 | Latch Set | Connect pin 7 and pin 8 to disable Auto-Power-On and require power button press | +5V

## 4-Pin fan Header (J7)
The pinout of the 4-pin fan control header at location J7 can support either a 3-pin fan connection (GND, PWR, and TACH) or a 4-pin fan connection (GND, PWR, TACH, and PWM).  Using a fan with PWM capability allows software to adjust the speed of the fan as needed. Only 5V fans are supported.

<img src="https://github.com/HU-ICT-LAB/RobotWars/blob/main/wiki_pictures/JetsonNano_interfaces__4-pin-fan-header.png" width="275" height="200">

Pin | Description
----|------------
1 | Ground
2 | +5V Power
3 | Tachometer
4 | PWM (Pulse Width Modulation)


## Sources
1. NVIDIA. (2020, December 11). Getting Started with Jetson Nano 2GB Developer Kit. NVIDIA Getting Started Jetson Nano 2GB. Retrieved November 12, 2021, from https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-2gb-devkit#intro
2. NVIDIA. (2020a, October 29). Jetson Nano 2GB Developer Kit. NVIDIA Jetson Nano 2GB Developer Kit. Retrieved November 12, 2021, from https://developer.nvidia.com/embedded/jetson-nano-2gb-developer-kit

## Related issues
**Issues:** [#77](../issues/77)



