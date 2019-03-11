## Motion Planning

The path that Baxter's gripper takes after picking a brick has been designed to minimize two different errors. Firstly, we wanted to remove the possibility of the brick changing its position in the gripper as it was being dragged along the surface of the table, initially we achieved this by simply lifting the brick directly up but later we experimented with different curves that have a steep initial gradient. 
Secondly, we wanted to avoid collisions between the brick currently being placed and bricks that have already been placed in the well. To do this we made took a path that lifted the brick high above the current layer of the well that was being built before safely dropping directly down and releasing the brick at a safe height. We went through several iterations of different paths to find one that had the least errors. 

[[https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/paths.png|octocat]]


The final version of the path planning function can be found in utils.py and splits the path planning into two separate phases, the curve and the drop. The function calculates the path for a brick after being given a start and end position, it returns an array of coordinates along the path which are given to the inverse kinematics solver. The process of initially lifting the brick is now handled separately. 

`def plan_path(start, end):`

	`number_of_steps_curve = 2.00`
	`number_of_steps_drop = 2.00`
	`lowering_height = 0.2`

	`path_sum = number_of_steps_curve+number_of_steps_drop`
	`path = np.zeros((int(path_sum), 3)) # initialise array of zeros`
	`step_xyz = [0,0,0] #initialise step`

	`for i in range (0,3):`
		`path[0, i] = start[i] #set first step as start position`
		`step_xyz[i] = (end[i]-start[i])/number_of_steps_curve #define step distance`

	`step_xyz[2] = (((start[2]+ (end[2]+lowering_height)))/float(number_of_steps_curve)) #define z step distance`

	`for i in range(1,(int(number_of_steps_curve) + int(number_of_steps_drop))): #incrememnt x and y path according to step_xyz`

		`if (i <= number_of_steps_curve):`
			`path[i,0] = float(path[i-1,0]+step_xyz[0])`
			`path[i,1] = path[i-1,1]+step_xyz[1]`
			`path[i,2] = ((i**(1./3)) / ((number_of_steps_curve-1)**(-(2./3)))) * (step_xyz[2]) #incremment z path according to curve equation`

		`else:                                                           #keep x and y the same`
			`path[i,0] = float(path[i-1,0])`
			`path[i,1] = path[i-1,1]`
			`path[i,2] = path[i-1,2] - (lowering_height / number_of_steps_drop)      #lower z according to drop height`

	`path[int(number_of_steps_curve) + int(number_of_steps_drop)-1] = end                      #ensure final value is equal to target (without this for low values of number_steps_drop the final path can have a small z error)`

`return path`





   