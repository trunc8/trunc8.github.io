---
title: "MRSD Capstone: Technical Details"
pubDate: 2024-02-05
description: "Technical details of the DarkBot capstone project including TARE planner, position controller, safety protocols, and NMPC joint-level control"
theme: "Legged Locomotion"
tags: []
mathjax: false
draft: false
---

<iframe width="600" height="350"
src="https://www.youtube.com/embed/Q_JxZE6QCvg?rel=0&amp;controls=1&amp;start=0"
frameborder="0"
allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
allowfullscreen></iframe>

### Use Case
First responders (FRPs) receive a disaster alert for trapped victims in a building, but unsafe conditions prevent entry due to unknown hazard conditions (e.g., fire/radiation). DarkBot enters the cluttered area with narrow pathways, performing exploration, reconstructing a 3D map, and marking survivors on the map. The information collected by DarkBot is sent back to the FRPs, giving them the indoor layout and victim locations.

### TARE Planner
The robot explores the area to locate humans using the TARE exploration planner. TARE does not do localization itself; it takes the robot pose (from Super Odometry), the registered Velodyne point cloud, and the terrain map as inputs. Its output is the next waypoint the robot should visit. It orders the viewpoints to visit by solving a Traveling Salesman Problem (TSP), connects consecutive viewpoints with A* paths, and refines the result for smoother robot navigation.

### Position Controller
The robot turns toward the active waypoint and moves to it, using the quadruped's omnidirectional motion. A simple proportional controller outperformed more complex local planners in our test scenarios.

### Safety Protocols
The robot halts if the planner uncertainty exceeds a threshold or if the requested command velocity is deemed unsafe. The operator sends a high-frequency "permission to move" signal, and the robot pauses if it loses that connection.

### Hardware Challenges
- Networking issues
- Super Odometry state estimation diverging due to a hardware issue
- Network latency while running NMPC controller
- Transfer working code from x86 to ARM computer

### MMPUG Stack
- `registered_scan` (Fuse lidar and IMU)
- `terrain_map` (Terrain Analysis)
- `state_estimation` (Super Odometry)

### Joint Level Controller
Two layers. A nonlinear model predictive controller (NMPC) uses the SQP solver from ETH Zurich's OCS2 package to plan the base motion, foot trajectories and contact forces over a short horizon. A whole-body controller (WBC) then tracks that plan at a higher rate, solving a quadratic program each control step to output joint torques. The WBC is what reacts to disturbances between NMPC updates.



### Results
Devised non-linear model predictive control tracked using reactive whole-body control and deployed to quadruped. Implemented safety features for disaster sites & demonstrated on-demand temporary takeover by safety operator. Integrated localization (Super Odometry), controller (custom), and exploration (TARE Planner) sub-systems. Demonstrated robust exploration at 16.5 m²/min coverage rate in an unknown, cluttered room with trapped humans
