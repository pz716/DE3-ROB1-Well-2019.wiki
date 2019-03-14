## Multithreading
There are multiple ways to do dual arm control for De Niro, inlcuding multithreading and changing the publisher code in _limb.py_ so it publishes to both arms simualtaneously. We chose multithreading as it is simpler to implement given the little time we have. Multithreading works by executing two or more functions simultaneouly using different CPU threads. As multithreading only works for functions, two master functions are written for running pick and place for the left and right arm: 
```
 def master_r(spwan_loc_r,brick_r):
        for i in range(len(brick_r)):
            pose = Pose(
        position=Point(x=brick_r[i,0], y=brick_r[i,1], z=brick_r[i,2]),
        orientation=Quaternion(x=brick_r[i,3],y=brick_r[i,4],z=brick_r[i,5],w=brick_r[i,6]))
            pnp_r.pick(spwan_loc_r)
            time.sleep(0.5)
            pnp_r.place(pose)
            time.sleep(0.5)
            load_brick_r(i)

    def master_l(spwan_loc,brick_l):
        for i in range(len(brick_l)):
            pose = Pose(
        position=Point(x=brick_l[i,0], y=brick_l[i,1], z=brick_l[i,2]),
        orientation=Quaternion(x=brick_l[i,3],y=brick_l[i,4],z=brick_l[i,5],w=brick_l[i,6]))
            pnp_l.pick(spwan_loc)
            time.sleep(0.5)
            pnp_l.place(pose)
            time.sleep(0.5)
            load_brick_l(10*(i+1))
```
The code works in the exact same ways as single arm exception for load_brick_l which indexes differently to avoid having the same brick model name in Gazebo which causes errors to stop the model spawning (Gazebo does not spawn two models under the same name). 

## Limitations
Simultaneously moving two arms results in very large torque about De Niro's body, so I strongly recommend fixing De Niro to the floor before running dual arm. Please refer to Gazebo Simulation Setup page on how to fix De Niro. \

As there is a difference in the IKSolve executing time depending on the positions of the joint angles, the two arms do go out of sync from time to time. This should not affect the performance of the task as the brick locations are optimised to avoid collision between the two arms when placing the bricks.

Also, keyboard interrupt does not work. Simply close the terminal window to stop the program.
