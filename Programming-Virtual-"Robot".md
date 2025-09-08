# Setup

## Cloning Repository
- In this onboarding exercise, you will program a virtual robot. 
- To get started, open up VSCode, and clone the repository found at https://github.com/VTAstrobotics/VirtualRobotOnboarding/tree/main.
- To clone a repository in VSCode, click "Clone git repository" when the application starts, and then paste the link above when prompted. 
<img width="502" height="454" alt="image" src="https://github.com/user-attachments/assets/2c7a97ca-5553-436e-a6de-8d075c02010b" />

## Creating Your Own Branch
- Once you have cloned the repository and are inside of the repository folder in VSCode, click on the "Source Control" tab on the left of your screen (icon below)
<img width="96" height="94" alt="image" src="https://github.com/user-attachments/assets/b36588ce-d736-4723-b4a2-656d5c560f40" />

- On the bottom of the screen, you should see text that says "main". Click on that, and a drop down menu should appear from the top of your screen. Click "Create new branch from", and then select "main". You will be prompted to enter a name. Enter something relating to your name (e.g ryan_robot), and press enter. 
- On the source control screen on the left, there should be a blue button titled "Publish Branch". Click this, and navigate back to the repository on a browser (https://github.com/VTAstrobotics/VirtualRobotOnboarding/tree/main). Click "branches". You should see your new branch listed! This allows you to develop code without affecting the main branch. You may have to sign in if prompted.
- In our team, the main branch should always be the base robot code that we know works. Whenever we are adding a feature, we create a branch and name the branch after the feature we are adding. We can then take the code from the new branch and move it into main if the feature is successful. It is good practice to follow this convention. Don't push to main.

## Opening the Repository in a Docker Container
Assuming you installed Docker and the Dev Containers extension listed in [[Software Setup]], this should be pretty easy. Press ctrl+shift+p, to bring up the command dropdown. Select "Dev Containers: Rebuild and Reopen in Container". Your container should start running (on the first run this can take a while).
#Programming






 