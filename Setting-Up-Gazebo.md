## Running a Demo in Gazebo
Open your virtual machine and open a terminal, change your directory to the grasping workspace with 
`$ cd grasping_ws`  
now on a new line type  
`$ /baxter.sh sim`  
this will specify the fact that the Baxter that you are about to work with is in a simulation. 

Now load a model of Baxter into an empty world in Gazebo with  
 `$ roslaunch baxter_gazebo baxter_world.launch`   
if successful, Gazebo should like it does in the image below.

[[https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/deniro2.png|octocat]]

in a separate terminal, change the directory to wherever the code you wish to run on Baxter is, it will need to be placed into a folder with any other packages and files that are called within it. Execute it with the command  
`$ python <name of your .py file>`  

Baxter should now be executing whatever motion plan you have sent him. As simulations are intensive the simulation will run at a fraction of real time, this information will be shown in in bottom bar of Gazebo. 

If you wish to stop either of codes, select the terminal it is being run in and press Ctrl and c.  


