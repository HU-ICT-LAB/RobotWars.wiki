**Issues:** [#4](../issues/4)

## Connect multiple RoboMasters to one single point

We need to know how we can connect all of the robomasters to a single point. Since the robots can be controlled by 2.4ghz, 5.1ghz and 5.8ghz which are all wifi frequencies the most viable option would be to just use any standard wifi capable router. We have this [old tp-link router](https://www.tp-link.com/nl/home-networking/wifi-router/tl-wr841n/) laying around which will do the job.

![Robomasters connected router](https://github.com/HU-ICT-LAB/RobotWars/blob/main/wiki_pictures/Router-and-robomasters.png?raw=true)

If a RoboMaster is connected to a router instead of directly via wifi there will be a slight increase in latency. According to the RoboMasters' [spec sheet](https://www.dji.com/nl/robomaster-s1/specs) the latency will be increased by 20-40 milliseconds which is negligible.

The router also allows us to give each RoboMaster a fixed ip, this way we can tell the router that RoboMaster 1 always has the ip 192.168.1.101 and RoboMaster 2 always has the ip 192.168.1.102 etcetera. This can be useful for identifying the RoboMasters.

This can be done in the router settings, DHCP → Address Reservation → Add New → Fill in the MAC address of the RoboMaster and the desired IP address.

## How much bandwidth is going to be used?

According to the RoboMasters' specs the video bitrate is 6Mbps, this will be the biggest part of data per robomaster. If we want to send all video feeds of the three RoboMasters we only need 18Mbps. Since our router is capable of 300Mbps we will have enough bandwith left for all of the other data that needs to be transferred and for extra devices such as a laptop or mobile phone to control the RoboMasters.

![Robomasters, laptop and mobile phone connected router](https://github.com/HU-ICT-LAB/RobotWars/blob/main/wiki_pictures/Router-and-robomasters-and-devices.png?raw=true)  