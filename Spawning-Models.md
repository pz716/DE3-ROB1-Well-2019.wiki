## SpawnModel Service
As seen on the top of the single arm perception code, `from gazebo_msgs.srv import (
    SpawnModel,
    DeleteModel,
)` are used to spawn Gazebo models as well as deleting them. 
## Implementation
```
def load_gazebo_models(table_pose=Pose(position=Point(x=0.8, y=0.4, z=0.0)), 
                       table_reference_frame="world",
                       brick_pose=Pose(position=Point(x=0.7, y=0, z=0.8210)),
                       brick_reference_frame="world"):
``` 
The load_gazebo_models is the function that spawns the table and brick models in Gazebo simulation. The position of the models are defined by where the origin is located `position=Point(x=0.7, y=0, z=0.8210)` and its reference frame `brick_reference_frame="world"`

To spawn the brick: 
```
with open (model_path + "block/model.urdf", "r") as brick_file:
        brick_xml=brick_file.read().replace('\n', '')
rospy.wait_for_service('/gazebo/spawn_urdf_model')
try:
        spawn_urdf = rospy.ServiceProxy('/gazebo/spawn_urdf_model', SpawnModel)
        resp_urdf = spawn_urdf("brick", brick_xml, "/",
                               brick_pose, brick_reference_frame)
    except rospy.ServiceException, e:
        rospy.logerr("Spawn SDF service call failed: {0}".format(e))
```
The brick is spawned at the given point referenced to world frame with model name "brick". 

## Multiple models
Gazebo cannot have multiple models of the same name so for spawning new bricks, each brick's name is given as idx which is the input of the load_brick function. The load_brick function is called in the for loop in _main()_ where idx ranges from 0 to 14:
```
def load_brick(idx,brick_pose=Pose(position=Point(x=0.7, y=0, z=0.8210)),brick_reference_frame="world"): 
	#Brick name is unique and is equal to idx which iterates from 0 to 14
	
	model_path = rospkg.RosPack().get_path('baxter_sim_examples')+"/models/"
	brick_xml = ''
	with open (model_path + "block/model.urdf", "r") as brick_file:
		brick_xml=brick_file.read().replace('\n', '')
    # Spawn Table SDF
	rospy.wait_for_service('/gazebo/spawn_sdf_model')
	try:
		spawn_urdf = rospy.ServiceProxy('/gazebo/spawn_urdf_model', SpawnModel)
		resp_urdf = spawn_urdf("%s" %(idx), brick_xml, "/",
                               brick_pose, brick_reference_frame)
	except rospy.ServiceException, e:
		rospy.logerr("Spawn SDF service call failed: {0}".format(e))
```
`spawn_urdf("%s" %(idx), brick_xml, "/", brick_pose, brick_reference_frame)` the "%s" %(idx) converts idx to string and is used as the name of the brick to be spawned. 