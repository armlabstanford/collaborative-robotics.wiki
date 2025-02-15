Welcome to the Locobot Wrapper! We provide steps on how to run this below.

First, let's open the terminal to get the Locobot sim and Moveit motion planner up:



```
ros2 launch interbotix_xslocobot_moveit xslocobot_moveit.launch.py robot_model:=locobot_wx250s use_lidar:=true hardware_type:=gz_classic
```

![image](https://github.com/user-attachments/assets/7161154f-49a3-4651-8b16-e3a67ac49100)



Once this is working, let's build the collaborative workspace:


```
cd collaborative-robotics/ros/collab_ws

colcon build

source install/setup.bash
```

## Arm Control

To run the arm wrapper (this uses [Moveit](https://moveit.picknik.ai/main/index.html)):

```
ros2 launch locobot_wrapper arm_control.launch.py

```

To control the robot,  you will need to publish messages to the `/arm_pose` topic to move the robot!

## Base Control


To run the base wrapper:

```
ros2 launch locobot_wrapper base_control_launch.py
```

To control the robot publish `Twist` messages to the `base_twist` topic.

Example:

```sh

ros2 topic pub /base_twist geometry_msgs/msg/Twist "{linear: {x: 0.4, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.4}}"
``` 