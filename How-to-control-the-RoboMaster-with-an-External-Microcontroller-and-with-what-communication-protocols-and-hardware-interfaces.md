**Issues:** [#9](../issues/9) [#17](../issues/17)

# How to control the RoboMaster with an External Microcontroller and with what communication protocols and hardware interfaces
This page contains info on and a HowTo on controlling and communicating with the RoboMatser S1 using a microcontroller

## Sections
* Hardware Interfaces
* Control using Raspberry PI
* Test Connection Script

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

Run the script found in the "Test Connection Script" section of this page to start executing SDK commands

### WiFi
### UART

## Control using Raspberry PI

## Test Connection Script
```
# -*- encoding: utf-8 -*-
# Test environment: Python 3.6

import socket
import sys

#The following commented variables should be commented out depending on the communication method used.
#host = "192.168.0.115" #Network Connection, replace for the actual IP of RoboMaster
#host = "192.168.42.2" #USB Connection, IP is default for all RoboMasters
port = 40923

def main():

        address = (host, int(port))

        # Establish a TCP connection with the control command port of the robot.
        s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

        print("Connecting...")

        s.connect(address)

        print("Connected!")

        while True:

                # Wait for the user to enter control commands.
                msg = input(">>> please input SDK cmd: ")

                # When the user enters Q or q, exit the current program.
                if msg.upper() == 'Q':
                        break

                # Add the ending character.
                msg += ';'

                # Send control commands to the robot.
                s.send(msg.encode('utf-8'))

                try:
                        # Wait for the robot to return the execution result.
                        buf = s.recv(1024)

                        print(buf.decode('utf-8'))
                except socket.error as e:
                        print("Error receiving :", e)
                        sys.exit(1)
                if not len(buf):
                        break

        # Disconnect the port connection.
        s.shutdown(socket.SHUT_WR)
        s.close()

if __name__ == '__main__':
        main()
```