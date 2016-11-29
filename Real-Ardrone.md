##Getting Started
The ArDrone produces its own WiFi access point. You first must connect to this access point. Next, launch the ArDrone driver:
```roslaunch ardrone_autonomy ardrone.launch```

Once the driver fully connects to the ardrone, you should be able to use `rostopic list` to see all the topics the ArDrone is publishing. You can subscribe and publish topics the same way as with the simulated ArDrone, but keep in mind some topics may be different.

##Emergency Stop Mode
Normally the LEDs on the ArDrone are green. If the quadcopter crashes or if there's a problem, the ArDrone will go into "emergency mode", which cuts out the motors and causes the ArDrone to ignore any future takeoff or movement commands. In emergency mode, the LEDs will all be red. To get out of emergency mode, execute the following command:

```rostopic pub -1 /ardrone/reset std_msgs/Empty```

You can also execute this command when in normal mode to put the quadcopter into emergency mode (this makes a good emergency stop feature). However, keep in mind that it is better on the quadcopter to land than to just cut out the motors, as the fall could damage the ArDrone, so it's recommended to only do this in the case of an emergency.

##Known Issues (and some solutions)
It is not uncommon for your computer to lose connection with the ArDrone periodically, but the driver should automatically re-establish the connection. I've found it helps to move away from other WiFi signals. This phenomenon can cause strange behavior on the ArDrone when running your code. When debugging, keep an eye on the driver messages, so you can isolate if the problem is your code or the ArDrone just losing connection.

On my computer, sometimes the ArDrone autonomy driver just crashes immediately after launching. The only solution I've found for this so far is to reboot my computer.

The units for a Twist message translation are all meters/second, and in simulation this is true. However, I've noticed that the ArDrone flies much faster than that. I recommend moving slower with the real ArDrone. This has the added advantage of reducing the risk of damaging the ArDrone if you lose connection partway through.

If the ardrone fails to take off and you've confirmed that the drone is not in emergency mode, the issue could be that the battery is too low to take off. You can check out the current battery level by running

```rostopic echo /ardrone/navdata | grep battery```