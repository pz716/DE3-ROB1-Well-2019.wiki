## Downloading Scripts and Installing Packages 
Before running a simulation, some settings on the virtual machine need to be changed. In VMWare Workstation go to Settings and then Display and turn on 3D acceleration. You'll only need to do this once.

We have used many packages to perform well building with image perception, the following packages are required to run single_arm_perception.py.

1. [NumPy](https://www.scipy.org/scipylib/download.html)
2. [OpenCV](https://opencv.org/)
3. [SciKit Learn](https://scikit-learn.org/stable/install.html)
4. [MatPlotLib](https://matplotlib.org/users/installing.html)

to install them into ubuntu you will need type the following into the terminal 

1. Installing NumPy  
`$ sudo apt install python-numpy`  
2. Installing OpenCV  
`$ sudo apt-get install libopencv-dev python3-opencv`  
3. Installing SciKit Learn  
`$ sudo apt-get install python-sklearn`  
4. MatPlotLib  
`$ python -m pip install -U pip`   
and then  
`$ python -m pip install -U matplotlib`  

If you encounter any errors due to using newer versions of Ubuntu please refer to the package websites for assistance. 

## Initialising all python files
Once all the code are copied into the directory, run:  
`chmod +x *name_of_the_python_code.py*`   
to make all the python code executable.   

## Setting up and Connecting to Baxter
To connect your laptop to Baxter you will need an ethernet port on your laptop. Baxter will have an ethernet cable on his right hand side.  

**NOTE: Wait for the green light on DE NIRO's head to be permanently on before executing more commands**

To establish the connection netween the laptop and DE NIRO, run  
`cd ~/catkin_ws`  
and  
`./baxter.sh`  

To enable the motors (enable DE NIRO):  
`rosrun baxter_tools enable_robot.py -e`  

To untuck the arms:  
`rosrun baxter_tools tuck_arms.py -u`  

To change DE NIRO's face (**SUPER IMPORTANT!**):  
`rosrun baxter_examples xdisplay_image.py -f /home/petar/*image directory*/*image name.png(jpeg)*`  

To calibrate the grippers:  
`rosrun baxter_examples gripper_keyboard.py`  
and type c and C to calibrate the left gripper and right gripper. Once done, do ctrl-c to exit the calibration code.
