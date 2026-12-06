# Hi, I'm Zhenyu 👋

I'm a first-year Earth & Planetary Science student at Imperial College London. I'm learning how robots use camera and depth data to work out where they are and map unfamiliar places. I'm especially interested in how the science goals and terrain of places like the Moon, Mars and Europa shape what an exploration robot needs to do.

## Planetary Robotics Exploration

- **Destination study.** I compared the Moon, Mars and Europa and looked at how their environments shape navigation requirements. [Read the comparison](https://github.com/The-rrr/planetary-robotics-exploration/blob/main/reports/01-destination-comparison.md)
- **RGB-D mapping experiment.** I used Open3D to reconstruct point clouds and ran a ROS 2 / RTAB-Map workflow on the indoor TUM `freiburg1_desk` dataset. The run processed 573 RGB-D image pairs and saved 548 optimised camera poses. [See the results and figures](https://github.com/The-rrr/planetary-robotics-exploration/blob/main/reports/03-slam-experiment.md)
- **Cooperative exploration.** I'm exploring how ideas from underwater robot localisation could inform how several robots navigate together. [Read the proposed experiments](https://github.com/The-rrr/planetary-robotics-exploration/blob/main/reports/02-cooperative-exploration-concept.md)

[Project overview](https://github.com/The-rrr/planetary-robotics-exploration) · [Development journal](https://github.com/The-rrr/planetary-robotics-exploration/blob/main/docs/development-journal.md) · [Reproduction guide](https://github.com/The-rrr/planetary-robotics-exploration/blob/main/docs/reproduce.md)

<details>
<summary>View the recorded camera trajectory</summary>

![Recorded optimised trajectory on TUM freiburg1_desk](https://raw.githubusercontent.com/The-rrr/planetary-robotics-exploration/49e201ddbcea6b3ce541a4b6e5c7f39076cd2f8e/figures/trajectory.svg)

Recorded camera path on the indoor TUM benchmark. Axes are in metres.

</details>

## What I'm learning next

I'm building my Python and camera geometry foundations. My next experiments will compare trajectories at matched timestamps and test how losing visual detail or depth measurements affects mapping.
