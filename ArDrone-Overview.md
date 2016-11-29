The ArDrone is the quadcopter that we use in this class.

There are a few differences between the [[real ArDrone|Real Ardrone]] and the [[simulated ArDrone|Sim Ardrone]]. You can look at their respective wiki pages for more detailed information.

###ArDrone Cameras
The ArDrone has two cameras, a forward-facing one and a downward-facing one. Unfortunately, you can only view one camera at a time with the ArDrone. To switch the active camera, run
```
rosservice call /ardrone/togglecam
```
in a terminal. The bottom camera's resolution is 640x360, and the front camera's resolution is **\<insert resolution\>**.

###Controlling the ArDrone
The ArDrone is controlled via a `Twist` message sent to the `/cmd_vel` topic, similar to the turtlebot. The following actions are available:
 - **twist.linear.x** - to move forwards/backwards
 - **twist.linear.y** – to strafe
 - **twist.linear.z** – to move up/down
 - **twist.angular.z** – to rotate

If you are using the ArDrone in the Optitrack room, you can take advantage of the safety controller to help reduce accidents. See the [[safety controller|Safety Controller]] page for more info.