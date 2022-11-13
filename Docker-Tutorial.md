### Intro
A brief tutorial for how to use the dev environment.  

### Initial setup
Docker can be installed by following the instructions [here](https://docs.docker.com/engine/install/).  
Here's the TLDR instructions for Windows:  
1. Run `wsl --install` in powershell.  
2. Download and install docker from the link above.  

### VSCode usage
After opening the *SpaceGrantEngine* repository, you should get the following prompt:  
<img src="https://raw.githubusercontent.com/wiki/Colorado-School-of-Mines-Robotics-Club/SpaceGrantEngine/images/reopen_in_container_prompt.png" width="600">  
If the prompt to reopen in container does not appear, press the button in the bottom left corner of VSCode, then press *Reopen in Container*:  
<img src="https://raw.githubusercontent.com/wiki/Colorado-School-of-Mines-Robotics-Club/SpaceGrantEngine/images/remote_window_prompt.png" width="600">  
After reopening in the container, the ROS image will be downloaded and configured according to the instructions in the Dockerfile. The image is quite large (~3.6 GB), so it may take a while.  
