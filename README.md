# Hi, I'm Zhenyu 👋

I'm a first-year Earth & Planetary Science student at Imperial College London. I use robotics projects to learn scientific computing, simulation and optimisation.

## Current project · Multi-robot task scheduling

I built a [Python simulator](https://github.com/The-rrr/learning-augmented-robot-scheduling) to study how robots with different capabilities share work when task durations are uncertain. I compared five scheduling methods across 250 simulated runs. When variability depended on both the robot and the task, the team finished in **202.52 seconds on average** with CP-SAT and **355.11 seconds** when each task went to its fastest eligible robot.

My next question is how much better time estimates improve the schedule a team actually executes.

[Run the experiment](https://github.com/The-rrr/learning-augmented-robot-scheduling/tree/main/phase-1/03-virtual-factory-simulation/) · [Compare all five methods](https://github.com/The-rrr/learning-augmented-robot-scheduling/blob/main/phase-1/03-virtual-factory-simulation/example/summary.csv) · [View a robot schedule](https://github.com/The-rrr/learning-augmented-robot-scheduling/blob/main/phase-1/03-virtual-factory-simulation/example/gantt_optimizer.png)

## Robotics projects

### Planetary robotics and RGB-D mapping

I compared how the environments of the Moon, Mars and Europa shape navigation requirements. For the practical part, I reconstructed point clouds with Open3D and ran a ROS 2 / RTAB-Map workflow on the indoor TUM `freiburg1_desk` dataset. The public run processed **573 RGB-D image pairs** and saved **548 optimised camera poses**.

[Public project](https://github.com/The-rrr/planetary-robotics-exploration) · [Destination study](https://github.com/The-rrr/planetary-robotics-exploration/blob/main/reports/01-destination-comparison.md) · [SLAM results](https://github.com/The-rrr/planetary-robotics-exploration/blob/main/reports/03-slam-experiment.md) · [Reproduction guide](https://github.com/The-rrr/planetary-robotics-exploration/blob/main/docs/reproduce.md)

<details>
<summary>View the recorded camera trajectory</summary>

![Recorded optimised trajectory on TUM freiburg1_desk](https://raw.githubusercontent.com/The-rrr/planetary-robotics-exploration/49e201ddbcea6b3ce541a4b6e5c7f39076cd2f8e/figures/trajectory.svg)

Recorded camera path on the indoor TUM benchmark. Axes are in metres.

</details>

### SLAM evaluation and simulated navigation

I repeated the indoor mapping benchmark three times and measured trajectory error and gaps in tracking. I also ran an RGB-D mapping baseline in Gazebo and tested short point-to-point routes with Nav2 while a simulated rover was building a map.

### Underwater vehicle simulation

I ran the Imperial College AUV team's MATLAB simulator and plotted how the vehicle responded to changes in commanded depth. I used the depth and pitch traces to examine the response delay and overshoot. [ICAUV simulator](https://github.com/ICAUV/AUV1_sim)
