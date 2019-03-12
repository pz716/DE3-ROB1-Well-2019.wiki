# DE3-ROB1 Building a well with DENIRO Baxter Robot
Welcome to our team's wiki!

## About the Project
DENIRO is a Baxter robot which belongs to the Design Engineering department at Imperial College London. This repository contains the code and documentation required to understand how to do the following:
1. Build a well with one arm using DENIRO.
2. Build a well with two arms using DENIRO.
3. Build a well with one arm using image perception with DENIRO.

## Contents
### 01 Setting Up Workstation
**Setting up DENIRO & Worsktation** -------- Ric
> - [x] Downloading Scripts and Installation of Packages
> - [x] Setting up and Connecting to Baxter

### 02 Project Development
**Milestone 01 - Running Pick and Place in Gazebo**
>[[SUMMARY AND EXECUTION| https://github.com/pz716/DE3-ROB1-Well-2019/wiki/Milestone-01:-Summary-&-Execution]]
>
>EXPLANATION 
>- [ ] Pick and Place Demo scripts -------- Jacob  
>- [ ] [[Spawning Bricks| https://github.com/pz716/DE3-ROB1-Well-2019/wiki/Spawning-Bricks]]
>
>TROUBLESHOOTING  
>- [ ] Adjusting Gripper Width Settings-------- Pilar
>- [ ] [[Correcting Brick Model Physics| https://github.com/pz716/DE3-ROB1-Well-2019/wiki/Correcting-Brick-Model-Physics]] -------- Hugo  
>- [ ] Stopping DENIRO's unwanted movement -------- Jacob   

**Milestone 02 - Building a Well using DENIRO (Single Arm)**
>[[SUMMARY AND EXECUTION| https://github.com/pz716/DE3-ROB1-Well-2019/wiki/Milestone-02:-Summary-&-Execution]]
>
>EXPLANATION
>- [ ] Motion Basics
>   - [ ] Well Structure for Single Arm -------- Hugo/Omer
>   - [ ] IK Motion Planning for Single Arm -------- Ryan
>   - [ ] Quaternion - Mapping the cartesian space to the joint space / Finding the right quaternion -------- Jacob
>   - [ ] Redundancy Reduction -------- Ryan
>- [x] Solving Overshooting when Moving to the Spawn Location -------- Ric
>- [x] Curvature in the Motion Planning -------- Ric
>- [x] Failure to Pick up a Brick and Recovery (Will just merge them both in one)
>   - [ ] Approach 1: Force Sensing -------- Ryan
>   - [ ] Approach 2: Gripper Distance -------- Ric
>
>TROUBLESHOOTING

**Milestone 03 - Building a Well using DENIRO (Dual Arm)**
>[[SUMMARY AND EXECUTION| https://github.com/pz716/DE3-ROB1-Well-2019/wiki/Milestone-03:-Summary-&-Execution]]
>
>EXPLANATION
>- [ ] [[Using Multithreading to Control Two Arms| https://github.com/pz716/DE3-ROB1-Well-2019/wiki/Using-Multithreading-to-Control-Two-Arms]]
>- [ ] Well Structure for Dual Arms -------- Hugo/Omer
>
>TROUBLESHOOTING

**Milestone 04 - Image Perception**
>[[SUMMARY AND EXECUTION| https://github.com/pz716/DE3-ROB1-Well-2019/wiki/Milestone-04:-Summary-&-Execution]]
>
>- [ ] General Overview - Image Perception for the Spawn Location -------- Oli
>
>EXPLANATION
>- [ ] Setting Up the Camera -------- Pilar
>- [ ] Taking and Saving a Picture -------- Omer
>- [ ] Image Recognition - Position and Angle of the Spawned Brick -------- Oli
>
>TROUBLESHOOTING
>- [ ] Camera Not Working on Physical Robot -------- Pilar
>- [ ] Camera Not Working on Simulator -------- Pilar
>- [ ] Removing the Gripper from the Camera Image -------- Oli
>- [ ] Failure to Run Image Recognition on Camera Image-------- Oli

### 02 Project Specifications and Requirements

### 03 Trials and Errors - Working with Franka Emika Panda
**Trial 01 - Using MoveIt with the RViz & Gazebo Implementation** -------- Pilar
>- [ ] Failure when executing the RViz trajectory in Gazebo

**Trial 02 - New IK Python Code** -------- Ryan
>- [ ] Redundancy Reduction & Pseudoinverse Jacobian
---
## The Team
- Hugo Hasted
- Jacob Tan
- Ryan Dai
- Oliver Thompson
- Omer Quads
- Richard Rui Zhang
- Pilar Zhang Qiu

## Useful Resources

## Bibliography