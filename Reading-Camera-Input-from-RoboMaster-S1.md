# Reading Camera Input from RoboMaster S1

*RoboMaster S1 must have the hack applied for this to work.*


### Step 1

Set up the robomaster

TODO; [link](https://github.com/HU-ICT-LAB/RobotWars/wiki/Connect-the-RoboMaster-with-the-app.)
### Step 2

Run following script;

```python
if __name__ == '__main__':
    ep_robot = robot.Robot()
    ep_robot.initialize(conn_type="sta", sn="159CGAC0050QS0")

    ep_camera = ep_robot.camera

    ep_camera.start_video_stream(display=False)
    for i in range(0, 200):
        img = ep_camera.read_cv2_image()
        cv2.imshow("Robot", img)
        cv2.waitKey(0)
    cv2.destroyAllWindows()
    ep_camera.stop_video_stream()

    ep_robot.close()
```

The img variable will continually be updated with a image from the camera, which
is essentially a numpy array.



