## Running a Demo in Gazebo

Before running a simulation, some settings on the virtual machine need to be changed. In VMWare Workstation go to Settings > Display and turn on 3D acceleration. 

Change your directory to the grasping workspace with 
`cd grasping_ws`
now load a model of Baxter into an empty world in Gazebo with 
`roslaunch baxter_gazebo baxter_world.launch`

in a separate terminal, change the directory to wherever the code you wish to run is. Execute it with the command
`python <name of your .py file> `



Turn on the virtual machine and open the terminator 

roslaunch 

