# Setup

## Cloning Repository
- In this onboarding exercise, you will program a virtual robot. 
- To get started, open up VSCode, and clone the repository found at https://github.com/VTAstrobotics/VirtualRobotOnboarding/tree/main.
- To clone a repository in VSCode, click `Clone Git Repository` when the application starts, and then paste the following linke `https://github.com/VTAstrobotics/VirtualRobotOnboarding.git`.
  - You can also clone the repository using git CLI if you prefer (`git clone <link>`). 
<img width="502" height="454" alt="image" src="https://github.com/user-attachments/assets/2c7a97ca-5553-436e-a6de-8d075c02010b" />

## Creating Your Own Branch
- Once you have cloned the repository and are inside of the repository folder in VSCode, click on the "Source Control" tab on the left of your screen (icon below)
<img width="96" height="94" alt="image" src="https://github.com/user-attachments/assets/b36588ce-d736-4723-b4a2-656d5c560f40" />

- On the bottom of the screen, you should see text that says `main`. Click on that, and a drop down menu should appear from the top of your screen. Click `Create new branch from`, and then select `main`. You will be prompted to enter a name. Enter something relating to your name (e.g. `ryan_robot`), and press enter. 
- On the source control screen on the left, there should be a blue button titled `Publish Branch`. Click this, and navigate back to the repository on a browser (https://github.com/VTAstrobotics/VirtualRobotOnboarding/tree/main). Click `branches`. You should see your new branch listed! This allows you to develop code without affecting the main branch. You may have to sign in if prompted.
- In our team, the main branch should always be the base robot code that we know works. Whenever we are adding a feature, we create a branch and name the branch after the feature we are adding. We can then take the code from the new branch and move it into main if the feature is successful. It is good practice to follow this convention. **Don't push straight to main**.

## Opening the Repository in a Docker Container
Assuming you installed Docker and the Dev Containers extension listed in [[Software Setup]], this should be pretty easy. Press ctrl+shift+p, to bring up the command dropdown. Select `Dev Containers: Rebuild and Reopen in Container`. Your container should start running (on the first run this can take a while).

# Programming
## Where am I coding?
- On the Explorer tab, click on src/subscriber/src/motor_node.cpp. This is the main file you will be editing.
<img width="336" height="572" alt="image" src="https://github.com/user-attachments/assets/8527e41c-4a87-4108-9993-c5e60f5afa38" />

## What exactly is going on in this repository?
- This repository has two main nodes, one node publishing velocity commands to a topic, and one node subscribing to that topic and distributing motor commands to left and right motors. Both nodes are written in C++, and each  node is contained in a separate file.
- This is meant to replicate how a node might operate in a real robot (reading information from a topic, doing math, and publishing new data to another topic). 
- the publisher node is in the folder ./publisher/src, and the velocity node is in the folder ./subscriber/src. You will be editing the file in ./subscriber/src (the file name is called motor_node_cpp.cpp). Leave the code in ./publisher/src alone for now.
- The code in motor_node_cpp.cpp (located in ./subscriber/src) is meant to subscribe to the topic published by the velocity command publisher, do some basic math, and publish new data to two new topics. If you need a review on publishers and subscribers, and their syntax, head to https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Cpp-Publisher-And-Subscriber.html.
  - Further instructions are actually written in motor_node_cpp.cpp, the file you will be editing
  - The program has a list of TODOs, which will help you write the program. Follow these TODOs in order to create a working program. 
  - Start by replacinig the message type of your subscriber.
- If you are confused about how to create a publisher, look in `publisher_cpp.cpp` in the `publisher` folder for a reference.
- Read the "background" section of this article to understand what a topic is: https://docs.ros.org/en/foxy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html
- It is worth noting that ROS2 uses its own message types, not standard ints, doubles, etc. For example, the message type for velocities is `geometry_msgs::msg::Twist`. This seems to be the most confusing part of this tutorial, and rightfully so. This is probably one of the more confusing parts of ROS2. See if you can find a tutorial that explains ROS2 messages, but if you need help understanding, please reach out! I am happy to help clarify.
- Here is a diagram of what is supposed to happen after you are finished coding. You are responsible for coding the motor controller node. 
<img width="1368" height="796" alt="image" src="https://github.com/user-attachments/assets/4c312c67-9631-4724-af76-4b3862250cb8" />
  - blue denotes a ROS2 node, and green represents a topic published or subscribed to by a node.

## I wrote a solution, how do I test it?
- navigate to the ros2_ws folder (`cd ~/ros2_ws` in your VSCode terminal)
- Enter `colcon build` into the terminal to build your packages. You should see text showing your build progress.
  - if your build fails, look at the stack trace. Try to figure out why it failed. If you are stuck, contact me (Ryan)
- If your build is successful, source the workspace (enter `source install/setup.bash`).
- you can now use the launch file in the repository. Type `ros2 launch start_robot launch.launch.py` to launch the velocity command node and the node you wrote.

## How can I check if my solution is working?
- after launching your file, open a new terminal by clicking the "+" in the right hand corner of the terminal (WHILE THE NODES YOU LAUNCHED ARE STILL RUNNING:
<img width="2126" height="670" alt="image" src="https://github.com/user-attachments/assets/c97613f1-e2bd-4210-819d-4cae00b7d97c" />
- type `ros2 topic list`. This lists all the topics being used by the currently running nodes. You should see `/cmd_vel`, along with `/right_drive' and '/left_drive' if you implemented your solution correctly.
- to actually see the data being published, type `ros2 topic echo <topic>` where `<topic>` is the topic name you want to follow. You can do this to check if your node is publishing data as expected.
  - Another useful command is `ros2 topic info <topic>`, which lets you see how many subscribers and publishers a node has.

## My solution worked! Now what do I do?
- Now, you should push your changes to your branch. This allows you to share your code with your team members, and in a real setting would allow your code to be merged into main so it can run on the robot.
- First, reopen the folder locally by hitting ctrl+shift+p, and selecting `Dev Containers: Reopen Folder Locally`
- Once this finishes, click back on the source control tab on the right. Make sure your branch is selected on the bottom instead of `main`
- Type a commit message in the `messages` space, and click the blue `commit` button.
- Click on the `Sync Changes` button. This pushes the code you wrote to our online repository.
  - Check if this works by navigating to https://github.com/VTAstrobotics/VirtualRobotOnboarding/tree/main, clicking branch, and then selecting your branch. If you see the message you wrote above on the right of the screen, you pushed successfully and are done!

# Resources
- ROS2 documentation https://docs.ros.org/en/humble/Tutorials.html
  - Specifically pub and sub tutorial: https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Cpp-Publisher-And-Subscriber.html
- The software lead
  - I will be happy to answer any of your questions, or help you out if you are stuck. Just message me on discord.
  - I have office hours posted on the Astrobotics Google Calandar, so drop by if you need help. If you can't make the times I have posted just message me and we can set something up!


# Errors
- If you find any errors or missed steps in this tutorial, please message me (software lead) and I will fix them. If the error is something small like a typo on this page, feel free to edit it yourself.



 