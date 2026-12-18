# Autonomous Navigation of a Custom Six-Wheel Robot

## Project Overview
This project focuses on designing and simulating a custom six-wheel mobile robot capable of mapping an unknown environment and navigating autonomously to a target location.

The robot was designed using Blender, described using URDF, and simulated in Gazebo Harmonic with ROS 2 Jazzy. The project integrates SLAM Toolbox for environment mapping and Nav2 for autonomous path planning and navigation.

## Key Features
- **Custom Robot Design:** A six-wheel robot modeled in Blender.
- **URDF Robot Description:** Defines robot links, joints, wheels, and sensors.
- **Gazebo Simulation:** A custom environment with walls, obstacles, and a central barrier.
- **SLAM Mapping:** Builds and saves an environment map using SLAM Toolbox.
- **Autonomous Navigation:** Uses Nav2 to localize the robot, plan collision-free paths, and reach target positions.
- **Obstacle Avoidance:** Navigates around barriers using global planning and the MPPI controller.

## Technologies Used
- ROS 2 Jazzy
- Gazebo Harmonic
- Ubuntu 24.04
- SLAM Toolbox
- Nav2
- RViz2
- Blender 5.3
- URDF & SDF
- Python

## Project Workflow
1. Design the six-wheel robot using Blender.
2. Export 3D models and define the robot structure using URDF.
3. Create a custom Gazebo world using SDF.
4. Connect Gazebo and ROS 2 using `ros_gz_bridge`.
5. Build and save an environment map using SLAM Toolbox.
6. Use Nav2 and AMCL for localization and autonomous navigation.
7. Visualize the map, robot, costmaps, and planned path in RViz2.

## Project Environment
The robot is tested in a custom 28 × 20 meter arena containing a central barrier and two additional obstacles. It must navigate around the barrier instead of following a blocked straight-line path.

## Project Type
Academic Project – AI.331 Introduction to Robotics  
Misr University for Science and Technology (MUST)  
Fall 2026–2027
