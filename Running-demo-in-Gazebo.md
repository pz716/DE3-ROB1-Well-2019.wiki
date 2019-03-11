## Running a Demo in Gazebo

Before running a simulation, some settings on the virtual machine need to be changed. In VMWare Workstation go to Settings > Display and turn on 3D acceleration. You'll only need to do this once. 

Now open your virtual machine and open a terminal. Change your directory to the grasping workspace with 
`cd grasping_ws`

now on a new line type 
`/baxter.sh sim`
this will specify the fact that the Baxter that you are about to work with is in a simulation. 
Now load a model of Baxter into an empty world in Gazebo with 
`roslaunch baxter_gazebo baxter_world.launch`

in a separate terminal, change the directory to wherever the code you wish to run on Baxter is. Execute it with the command
`python <name of your .py file> `


