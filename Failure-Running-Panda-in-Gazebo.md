Initially, our team started working with Franka Panda. However, we faced several problems when trying to run Franka Panda in Gazebo. This section explores the different approaches followed.

![octocat](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/Panda_diagram.png)

# Trial Path 1: Running MoveIt in Gazebo
### 1. Run the Pick-and-place Demo in RViz
First, open a terminal and run the following commands to open the MoveIt Pick-and-Place Demo with Panda:
```
$ cd catkin_ws/
$ source devel/setup.bash
$ roslaunch panda_moveit_config demo.launch
```
Make sure to add the Motion Planning feature. Then, run in a new terminal:
```
$ rosrun moveit_tutorials pick_place_tutorial
```
You should be able to visualize something similar to:
![octocat](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/panda.png)

### 2. Sending the RViz-generated trajectory to Gazebo
**Note:** Here is where we faced the main challenge with Franka Panda.

Now we are gonna push the joint state commands into Gazebo. 

But first, we need to open Gazebo. In a new terminal, run the command:
```
$ roslaunch gazebo_ros empty_world.launch
```
In another new terminal:
```
roslaunch franka_gazebo panda_arm_hand.launch
```
Then, go back to RViz and click on 'Plan and Execute'. Gazebo should receive and execute the motion planning commands. However, this is not happening. 

### 3. Troubleshooting
After browsing the scripts and looking at the available topics, it became clear that RViz was publishing the robot trajectory path or poses to a topic called:
`/move_group/fake_controller_joint_states` (Node A). 

Then, the Python script `panda_publisher.py` would listen to this and publish to a set of topics called `/franka/joint{}_position_controller/command` (Node B) in such a way that the data could be read by Gazebo. 

Finally Gazebo would listen to the commands in node B and execute them.

**Python script:** panda_publisher.py
```python
def callback(data):
    print 'get data'
    pos = data.position
    publishers = [rospy.Publisher('/franka/joint{}_position_controller/command'.format(i), Float64, queue_size=1) for i in range(1, 8)]

    for i in range(7):
        publishers[i].publish(pos[i])
    print 'published'

def talker():
    rospy.init_node('talker', anonymous=False)
    rospy.Subscriber("/move_group/fake_controller_joint_states", JointState, callback)
    rospy.spin()

if __name__ == '__main__':
    try:
        talker()
    except rospy.ROSInterruptException:
        pass
```
After making sure that the **fake_controller_joint_states** topic existed (`$ rostopic list`), we echoed it in the terminal while moving the Panda model in Rviz. 
```
$ rostopic echo /move_group/fake_controller_joint_states
```
If the communication between RViz and the fake controllers was working, then the joint states values echoed should change while we are moving the RViz model. The echo showed changing values and we concluded that the issue was not found between the RViz to Node A , but further along the path.

**Therefore, we decided to try all the following with little success:**
* Making sure that the spawn model or initial Franka Panda pose in RViz and Gazebo had the same joint state values
* Repeating the same prior debugging process with Node B

# Trial Path 2: Harcoding to Gazebo
As we could not manage to solve the MoveIt error in Gazebo, we decided to hardcode the robot joint commands and send that information to Gazebo through a Python script. 

**Due to the time constraints and the complexity of creating a IK programme, we decided to change our robot choice to Baxter.**