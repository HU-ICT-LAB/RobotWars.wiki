# Introduction: The problem
![S1-EP lineup](https://i.ibb.co/YkH7KCk/Robomaster-S1-EP-lineup.png)

In june 2019 DJI released the RoboMaster S1, aimed at introducing robotics to young children,  
the programming freedom is limited to the accompanied app which supports scratch-blocks and a very limited version of python.

About a year later DJI released the RoboMaster EP, standing for Educational Pack. It's release was accompanied with an opensource python SDK that runs on another computer and connects to the robot using simple TCP/UDP network traffic.  
Naturally we (and many others) assumed the API was for the the whole RoboMaster lineup, but unfortunately it isn't and the S1 refuses to connect.
The community has found the two models to be technically very similar and DJI could probably add the feature with a firmware update,
DJI's motivation to not do so is outside the scope of this project.

# Hacking the S1
Click for video:
[![Robomaster S1 with EP SDK: Ball tracking demo](https://img.youtube.com/vi/KSxQl7B45UA/0.jpg)](https://www.youtube.com/watch?v=KSxQl7B45UA "Robomaster S1 with EP SDK: Ball tracking demo")

This demo is from [@Bruno Albuquerque](https://github.com/brunoga) who is at the forefront of discovering the S1's true potential.
He has published a guide at his website:  
https://www.bug-br.org.br/s1_sdk_hack.zip  
The guide is easy to follow and includes all the needed files (it isn't that much), and an explanation how and why the hack works.  
This seems to have become the basis in the community, and multiple examples can be found around the internet where people have successfully applied the hack.
By enabling the API the user can use the normal python SDK (including the vision module).
The EP's arm can obviously not be used, but the blaster can,  
the app still works as normal and recognizes the robot as an S1.

# How it works
The RoboMaster robots run android 4.4, and can be connected via usb.  
There is a great tool for android developers called ADB (Android Debug Bridge).
By executing the folowing code on the robot via the RoboMaster app:
```python
def root_me(module):
    __import__=rm_log.__dict__['__builtins__']['__import__']
    return __import__(module,globals(),locals(),[],0)

builtins=root_me('builtins')
subprocess=root_me('subprocess')
proc=subprocess.Popen('/system/bin/adb_en.sh',shell=True,executable='/system/bin/sh',stdout=subprocess.PIPE,stderr=subprocess.PIPE)
```
It enables us to use ADB to get root access,
now we copy some files over and done.

# Risks