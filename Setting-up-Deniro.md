# Setting up DENIRO 
## Downloading Scripts and Installing Packages 
Before running a simulation, some settings on the virtual machine need to be changed. In VMWare Workstation go to Settings and then Display and turn on 3D acceleration. You'll only need to do this once.

We have used many packages to perform well building with image perception, the following packages are required to run single_arm_perception.py.

1. [NumPy](https://www.scipy.org/scipylib/download.html)
2. [OpenCV](https://opencv.org/)
3. [SciKit Learn](https://scikit-learn.org/stable/install.html)
4. [MatPlotLib](https://matplotlib.org/users/installing.html)

to install them into ubuntu you will need type the following into the terminal 

1. Installing NumPy `$ sudo apt install python-numpy`
2. Installing OpenCV `$ sudo apt-get install libopencv-dev python3-opencv`
3. Installing SciKit Learn `$ sudo apt-get install python-sklearn`
4. MatPlotLib `$ python -m pip install -U pip` and then `$ python -m pip install -U matplotlib`

If you encounter any errors due to using newer versions of Ubuntu please refer to the package websites for assistance. 

## Setting up and Connecting to Baxter
To connect your laptop to Baxter you will need an ethernet port on your laptop. Baxter will have an ethernet cable on his right hand side.  

In a terminal, change your directory to where the file you want to run on Baxter is and type  `$ ./baxter.sh` which will specify that you are now running your code on Baxter in real life. 



