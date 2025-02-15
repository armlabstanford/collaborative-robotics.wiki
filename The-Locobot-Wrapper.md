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


To run the arm wrapper:

```
ros2 launch locobot_wrapper arm_control.launch.py

```

To control the robot,  you will need to publish messages to the `/arm_pose` topic to move the robot!