Issues: [#6](../issues/6)
# Connecting with the app

Naturaly in order to connect to the app, you need to download the app.

Google Play: https://play.google.com/store/apps/details?id=com.dji.robomaster&gl=NL

PC (Not linux): https://www.dji.com/nl/downloads/softwares/robomaster-win

After downloading the app you need to create an account or login to your account. Now click on connect to see the 2 options for connecting:
> 1. Connection via Wi-Fi
> 2. Connection via router


## Connection via Wi-Fi on the app
After clicking on the connect button, you'll have to click on Connection via Wi-Fi. Then you need to follow the instructions that are given.

![wifi connect](https://raw.githubusercontent.com/HU-ICT-LAB/RobotWars/main/wiki_pictures/wifi_connect.PNG)

## Connection via router on the app
After clicking on the connect button, you'll have to click on Connection via router. Then you need to follow the instructions that are given.

![router connect no qr code](https://raw.githubusercontent.com/HU-ICT-LAB/RobotWars/main/wiki_pictures/router_connect_no_qr.PNG)

Once you have enter the password of the router you will see a QR-code.
![Router connect with qr code](https://raw.githubusercontent.com/HU-ICT-LAB/RobotWars/main/wiki_pictures/router_connect_qr.PNG)

# Connect Robomaster to python code

You can, just like the app, connect the Robomaster to a python IDE with the 2 methods: Wi-Fi and router connection. 

## Connect via Wi-Fi with python IDE
For the Wi-Fi method you first need to turn on the Robomaster en switch the Robomaster to Wi-Fi mode like seen on the image under {Connection via Wi-Fi on the app}. Next u need to connect to the Wi-Fi network of the Robomaster. After your connect to the Robomaster Wi-Fi network run this code:
```python
# -*- encoding: utf-8 -*-
# Test environment: Python 3.6

import socket
import sys

# In direct connection mode, the default IP address of the robot is 192.168.2.1 and the control command port is port 40923.
host = "192.168.2.1"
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
