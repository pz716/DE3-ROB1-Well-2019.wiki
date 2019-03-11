## Initialisation

`rospy.init_node("ik_pick_and_place_demo")` \

start the node 

`brick_locations = calculate_brick_locations()` \

call calculate_brick_locations funtions from utils to get a list of final brick locations

```
spwan_loc= Pose(

        position=Point(x=0.75, y=0.0, z=-0.17),

        orientation= overhead_orientation
```
set the spawn location of the brick (where the gripper will pick up the brick)

```
    limb = 'left' # Select which limb to use
    hover_distance = 0.15 # Drop height of the brick in meters
	
    # Starting Joint angles for left arm
    starting_joint_angles = {'left_w0': 0.6699952259595108,
                             'left_w1': 1.030009435085784,
                             'left_w2': -0.4999997247485215,
                             'left_e0': -1.189968899785275,
                             'left_e1': 1.9400238130755056,
                             'left_s0': 0.41999602073,
                             'left_s1': -1.49997811669}
	
    pnp = PickAndPlace(limb, hover_distance) # Initialise the class for the limb = 'left' arm

    overhead_orientation = Quaternion(
                             x=-0.0249590815779,
                             y=0.999649402929,
                             z=0.00737916180073,
                             w=0.00486450832011) # Quaternion array to change the orientation of the gripper to be parallel to the world xy plane
```
Set the limb to be used, the drop height and the starting angles for the limb. Also set the overhead_orientation to make the gripper horizontal


## Execution
`pnp.move_to_start(starting_joint_angles)`
move the limb to its starting position

```
for i in range(len(brick_locations)):
    	pose = Pose(
        position=Point(x=brick_locations[i,0], y=brick_locations[i,1], z=brick_locations[i,2]),
        orientation=Quaternion(x=brick_locations[i,3],y=brick_locations[i,4],z=brick_locations[i,5],w=brick_locations[i,6]))
        print("Placing brick ",i)
        print("Location to be placed:",pose)
    	pnp.pick(spwan_loc)
    	pnp.place(pose)
    	load_brick(i)
```
main loop, set pose to be the position of the brick to be placed, move to spawn location to pick up the brick and move to the brick location to place it. Once down, spawn a new brick for the next pick and place
