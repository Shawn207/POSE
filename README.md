# POSE: Pose-aware Legged Robot Semantic Exploration with Omnidirectional Perception in Confined Unknown Environments

**arXiv preprint, 2026 | Submitted to ICRA 2027 | Code release in progress**

[Xiaoyang Zhan](mailto:xzhan2@andrew.cmu.edu)\*, Shiyu Chen\*, Kenji Shimada (\* equal contribution)
Department of Mechanical Engineering, Carnegie Mellon University

[![arXiv](https://img.shields.io/badge/arXiv-2609.19460-b31b1b)](https://arxiv.org/abs/2609.19460)
[![Video](https://img.shields.io/badge/Video-YouTube-red)](https://www.youtube.com/watch?v=1NR4InKZl2I)
[![Project Page](https://img.shields.io/badge/Project-Page-green)](https://shawn207.github.io/projects/pose/)
[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

> **Code release status.** The POSE stack is being open-sourced package by package. The central exploration state machine, [`autonomous_robot_pose`](https://github.com/Shawn207/autonomous_robot_pose), is available now; the mapping, viewpoint sampling, global planning and communication packages it depends on are not released yet, so the stack cannot be built end to end at the moment. This repository is the project landing page and will become the one-command workspace setup once all packages are out. See [Code](#code) for the per-package status.

<p align="center">
  <img src="docs/frontpage.jpg" width="85%" />
</p>

*POSE in a machine shop. (a, b) The robot pitches its body (here −30°) so the LiDAR and cameras can see the top of a tall machine. (c) A fisheye camera view from that posture. (d) The map built during the run, with the object viewpoints, LiDAR poses, and path history. (e) The panorama with the five detected machines: two turret mills, a lathe, a horizontal band saw, and a vertical band saw.*

<p align="center">
  <a href="https://www.youtube.com/watch?v=1NR4InKZl2I">
    <img src="https://img.youtube.com/vi/1NR4InKZl2I/maxresdefault.jpg" width="85%" />
  </a>
</p>

*Real-world run: a Spot explores an unknown machine shop, detects machines online, and executes 5-DoF sensing postures. Click to watch the full video on YouTube.*

## What This Is

POSE is a full autonomous system for a **legged robot to explore a confined unknown environment and inspect the target objects inside it**, using the robot's own body pitch and roll as extra sensing degrees of freedom.

Ground robots with a fixed sensor mast see objects from planar viewpoints only. In confined spaces the limited vertical field of view and the short standoff distance leave the upper surfaces of tall objects unobserved. A legged robot can tilt its body to look up, but every extra posture costs mission time. POSE decides **where to stand, how to tilt, and when a tilted look is worth it**, and folds those decisions into a single global exploration plan together with the geometric frontiers.

Target applications include **machine shops, factories, warehouses**, and other cluttered industrial interiors where you need both a map and a close look at the equipment.

## System Description

The robot platform is a **Boston Dynamics Spot** carrying a **360° omnidirectional Camera-LiDAR suite**. The system runs online on the robot and handles the full pipeline:

- **Omnidirectional Camera-LiDAR fusion and semantic mapping** that builds an occupancy map and object-centric point clouds in real time.
- **Pose-aware viewpoint sampling** that extends planar semantic viewpoints with body pitch and roll, scoring candidates by the expected coverage gain on the partially observed object.
- **Object-centric VLM-assisted viewpoint pruning** that keeps a persistent vision-language-model session per object and feeds it re-projected observations and bird's-eye-view (BEV) maps, so redundant inspection visits are dropped before they are planned.
- **Global TSP exploration planning** over the pruned semantic viewpoints and the geometric frontier viewpoints, producing 5-DoF waypoints (x, y, yaw, pitch, roll).
- **Aim-aligned posture execution** that reaches each waypoint with the fewest body reorientations and hands the posture to the locomotion controller.

<p align="center">
  <img src="docs/methodology.png" width="100%" />
</p>

*System overview. Fusion and mapping turn the camera and LiDAR data into an occupancy map and object point clouds. Pose-aware viewpoint sampling proposes viewpoints with body pitch and roll around each object, and an object-centric VLM session prunes them using re-projected images and bird's-eye-view maps. The pruned semantic viewpoints and the geometric frontier viewpoints go to a global TSP planner. Its waypoint (x, y, yaw, pitch, roll) is executed with aim-aligned posture transitions.*

### Hardware

The sensor suite is a 360° LiDAR stacked under a dual-fisheye panoramic camera (Insta360 X4) on a two-layer 3D-printed mount that fixes the LiDAR-camera extrinsics. The LiDAR points are projected into both fisheye images for semantic labeling and colorization, and the labeled points are accumulated into the object-centric map. Because the whole suite rides on Spot's body, pitching and rolling the body re-aims every sensor at once.

<p align="center">
  <img src="docs/spot_sensorfusion.png" width="100%" />
</p>

*Omnidirectional Camera-LiDAR suite and fusion. Left: the sensor stack on the two-layer mount. Middle: LiDAR points projected into the two fisheye views. Right: the resulting colorized point cloud.*

## Code

The POSE stack is a set of ROS 1 (catkin) packages. Each package lives in its own repository named `<package>_pose`; the ROS package name inside stays `<package>`, so launch files and `roslaunch` commands are unchanged. Clone them side by side into one catkin workspace.

| Repository | ROS package | Role | Status |
|---|---|---|---|
| [autonomous_robot_pose](https://github.com/Shawn207/autonomous_robot_pose) | `autonomous_robot` | Exploration state machine: replanning, waypoint execution, 5-DoF posture execution, recovery, termination | Released |
| `map_manager_pose` | `map_manager` | Occupancy and object-centric semantic mapping, coverage statistics | Coming soon |
| `frontiers_manager_pose` | `frontiers_manager` | Geometric frontiers, pose-aware object viewpoint sampling, VLM-assisted pruning | Coming soon |
| `global_planner_pose` | `global_planner` | Global TSP tour planning over semantic and geometric viewpoints | Coming soon |
| `communication_manager_pose` | `communication_manager` | Inter-module and multi-robot messaging | Coming soon |

**Phase 1 (in progress):** the exploration planner (`autonomous_robot`, `frontiers_manager`, `global_planner`) and the mapping module, runnable in simulation.

**Phase 2 (planned):** real-world deployment code, including the omnidirectional Camera-LiDAR fusion front end and the Spot platform interface. Timeline TBD.

## Installation

Tested on Ubuntu 20.04 with ROS Noetic.

```bash
# dependencies
sudo apt install ros-noetic-tf2 ros-noetic-tf2-geometry-msgs libeigen3-dev python3-vcstool

# workspace
mkdir -p ~/catkin_ws/src && cd ~/catkin_ws/src
git clone https://github.com/Shawn207/POSE.git
vcs import < POSE/pose.rosinstall      # clones every <package>_pose repo listed above

cd ~/catkin_ws && catkin_make
source devel/setup.bash
```

If you prefer not to use `vcstool`, clone each repository in the table above into `~/catkin_ws/src` by hand.

## Running

```bash
roslaunch autonomous_robot sa_exploration_spot.launch
```

The parameters of all modules are in `autonomous_robot/cfg/exploration_spot/` and are loaded into the robot namespace: `robot_config.yaml` (platform and state machine), `exploration_param.yaml` (tour planner), `frontiers_param.yaml` (frontiers and object viewpoints), `multi_robo_occ_map_param.yaml` (map and sensors). See each package's own README for its topics and parameters.

## Citation

```bibtex
@misc{zhan2026pose,
  title         = {Pose-aware Legged Robot Semantic Exploration with Omnidirectional Perception in Confined Unknown Environments},
  author        = {Zhan, Xiaoyang and Chen, Shiyu and Shimada, Kenji},
  year          = {2026},
  eprint        = {2609.19460},
  archivePrefix = {arXiv},
  primaryClass  = {cs.RO}
}
```

POSE builds on our earlier planar system SEDEM. If you use the mapping or planning components, please also consider citing:

```bibtex
@article{zhan2025semantic,
  title={Semantic Exploration and Dense Mapping of Complex Environments Using Ground Robot With Panoramic LiDAR-Camera Fusion},
  author={Zhan, Xiaoyang and Zhou, Shixin and Yang, Qianqian and Zhao, Yixuan and Liu, Hao and Ramineni, Srinivas Chowdary and Shimada, Kenji},
  journal={IEEE Robotics and Automation Letters},
  year={2025},
  publisher={IEEE}
}
```

## Contact

Xiaoyang Zhan — [xzhan2@andrew.cmu.edu](mailto:xzhan2@andrew.cmu.edu)
Computational Engineering and Robotics Laboratory (CERLAB), Department of Mechanical Engineering, Carnegie Mellon University

## License

MIT, see [LICENSE](LICENSE).
