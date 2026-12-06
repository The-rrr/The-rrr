# Hi, I'm Zhenyu 👋

I'm a first-year Earth & Planetary Science student at Imperial College London. I use robotics projects to learn scientific computing, simulation and optimisation.

## Current project · Multi-robot task scheduling

I'm designing a simulation study on how to assign tasks to robots with different capabilities when task durations are uncertain. I want to understand when better time estimates lead to better schedules and how scheduling methods can account for delays. I've drafted the research proposal and am planning the first experiments.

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
