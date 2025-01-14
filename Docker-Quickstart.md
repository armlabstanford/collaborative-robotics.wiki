<img src="https://github.com/user-attachments/assets/0caee06d-ad3e-4deb-a41a-f2852492f0c0" alt="Image" height=300px>


Welcome to the Docker Quickstart! This tutorial should help you get up and running on Docker for the class for the locobot simulator.



# Intro to Docker

Docker is a containerization technology that allows for the running of complex processes (such as simulating an operating system) in its own environment. You can run a variety of programs within each container.

For an analogy, imagine a group of boxes -- a ship can take all of these boxes anywhere across the seas, but what is inside the boxes can vary infinitely. A Docker <b>image</b> is an order for a certain box, and a Docker <b>container</b> is actually opening the box and using what's in it.

![image](https://github.com/user-attachments/assets/15b31fd7-7d82-4c5b-8f4f-1541aedc4fe8)


# Why Docker?

Docker is lightweight, runs quickly, and avoids a whole kernel that a VM normally uses. While a VM or dual booting is a good solution, we recommend Docker when neither is possible, or you're looking for a quick solution that works out of the box.

Conceptually speaking, a VM has its own operating system and hypervisor, which call the host OS. This creates two levels of communication that are reduced with Docker.
   
![image](https://github.com/user-attachments/assets/ca1050fa-87a1-4726-a0f9-0ba77d16d047)

Docker, on the other hand, is a collection of contained processes which directly calls the host operating system. Docker "pretends" to be an operating system with a bunch of processes such as a shell, which may call the host OS. 

Secretly, Docker installed in Mac and Windows uses an extremely light Linux VM to support Linux processes on Docker, but it is negligible and equates to the below diagram. See more information [here](https://medium.com/sliit-foss/docker-containers-what-happens-under-the-hood-for-beginners-f63847fdd976).

![image](https://github.com/user-attachments/assets/423b45a2-1064-4043-9c31-bc3e74c62d31)


# How to Install Docker

To install Docker, you can navigate to https://docs.docker.com/get-started/get-docker/, which will install Docker based on your OS. You can also install Docker Engine, which is mentioned in this link. Let us TAs know if any issues are encountered!

# Pull the Docker Image

You can find the Docker image here: https://hub.docker.com/r/peasant98/collab-docker

To pull the docker image onto your system, run 

```sh
docker pull peasant98/collab-docker 
```

# Running Docker

We have provided a Docker image that should help get you up and running. If you would like to build the Dockerfile, we will mention how to do that later in this document.

To run the Docker image, we HIGHLY recommend mounting your code. Because Docker containers have their own processes and filesystems, you tell Docker that it can access some of your files on your native computer filesystem. This is done with the `-v` option.

Concretely, run

```sh
docker run -p 6080:80 --security-opt seccomp=unconfined --shm-size=512m -v <computer-path>:<docker-path> peasant98/collab-docker
```

The `computer-path` is the directory (that can contain many more directories) on your computer, and `docker-path` is where you want to mount within the Docker container.

For example, 

```sh
docker run -p 6080:80 --security-opt seccomp=unconfined --shm-size=512m -v /home/users/matt/collaborative:/home/ubuntu/Desktop/collaborative peasant98/collab-docker
```

will create a link between the `/home/users/matt/collaborative` and `/home/ubuntu/Desktop/collaborative` directories.

Once you run this command, a port on your computer will be opened up. Check it out at http://localhost:6080/ !


![image](https://github.com/user-attachments/assets/599e932e-f209-469d-a1be-2186db6fd465)


# Running the Simulator

To run the simulator, we can run the locobot package, which is detailed in https://docs.trossenrobotics.com/interbotix_xslocobots_docs/ros2_packages/simulation_configuration.html.

```sh
ros2 launch interbotix_xslocobot_sim xslocobot_gz_classic.launch.py robot_model:=locobot_wx250s
```

![image](https://github.com/user-attachments/assets/5f5791b6-c531-4ad8-8ad2-708395169a28)

Feel free to play around with visualizing topics in Rviz!! We will show how to visualize RGB and optionally lidar topics in Rviz.

We are working on a package that will run this automatically, as well as making it easy to control the robot.

# Moveit

Moveit is a motion planning for robotic manipulators.

To run this example:

```sh
ros2 launch interbotix_xslocobot_moveit xslocobot_moveit.launch.py robot_model:=locobot_wx200 use_lidar:=true hardware_type:=gz_classic
```

Then, in Rviz, you can control the robot by moving the arm around and clicking "Plan and Execute", as seen below:

![image](https://github.com/user-attachments/assets/98825e45-3968-474c-82bc-61a7d13e42cd)


# Running Controllers

To move the locobot base, you can publish to the `/locobot/diffdrive_controller/cmd_vel_unstamped` topic with a `geometry_msgs/msg/Twist` message! As a heads up, you can only rotate in z and move (linear) in x and y.

```sh
ros2 topic pub /locobot/diffdrive_controller/cmd_vel_unstamped geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.4}}"
```

Feel free to write a Python or C++ publisher for the controller (exercise for students).

Support is coming for the gripper soon!

# Visualize Topics

When the locobot is running, feel free to check out the topics with `ros2 topic list`. You can echo the topics with `ros2 topic echo <topic-name>` to see what is being published on that topic.

# Common Issues and How to Solve Them

1. <b>ChatGPT </b> is failing and hallucinating answers something is going wrong in Docker!

    SOLUTION: We recommend using Reddit, Github Issues, and Stack Overflow for bugs. On Github Issues, if someone presented a solution to a bug, check the amount of likes/hearts/good emojis and use that as a rough prior as to if the fix is reasonable.

2. I am having confusing storage issues on my Docker and my computer space is slowly going going away.

    SOLUTION: In general, Docker stores its files in /var/lib on your local computer. Sometimes you might have extra containers running that don't need to be run -- we recommend running one container at a time. The command `docker system prune` should take care of this (we had this issue in a research problem and this was the fix).

3. UI issues

    SOLUTION: We recommend running `xhost +` if nothing works -- this will give things like Docker unrestricted access to your computer's display.

4. Port issues (Physical)

    SOLUTION: As a very easy trick, you can mount your `/dev` folder or wherever your computer stores physical device connections `-v /dev:/dev`.

5. Missing Packages

    SOLUTION: This is the worst part of Docker. Packages do not persist when you have packages you want to add, and you exit out of the Dockerfile. Fortunately, here is how you can address it:

    1. Exit out of the container and add to the Dockerfile, and rebuild the Dockerfile (extra work). Then push that Dockerfile to the Docker hub.
    2. [Fastest] Perform a `docker stop` and continually use that container. You can get the name of the container in `docker container list`. You can start the container again, but this makes sure the container progress is saved.
    3. [Not Great] You can also commit the Docker image as seen in https://phoenixnap.com/kb/how-to-commit-changes-to-docker-image.


# [Advanced] Adding to a Dockerfile

Good news -- updating the Dockerfile only requires adding bash-like lines to the file. Check out https://github.com/armlabstanford/collaborative-robotics/blob/main/Docker/Dockerfile, where you can see a commented out command. We recommend to view the Dockerfile as an install script where you can add extra packages.
