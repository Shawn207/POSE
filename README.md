# POSE: Pose-aware Legged Robot Semantic Exploration with Omnidirectional Perception in Confined Unknown Environments

**arXiv preprint, 2026 | Submitted to ICRA 2027 | Code release in progress**

[Xiaoyang Zhan](mailto:xzhan2@andrew.cmu.edu)\*, [Shiyu Chen](https://github.com/ChenCN22)\*, Kenji Shimada (\* equal contribution)
Department of Mechanical Engineering, Carnegie Mellon University

[![arXiv](https://img.shields.io/badge/arXiv-2609.19460-b31b1b)](https://arxiv.org/abs/2609.19460)
[![Video](https://img.shields.io/badge/Video-YouTube-red)](https://www.youtube.com/watch?v=1NR4InKZl2I)
[![Project Page](https://img.shields.io/badge/Project-Page-green)](https://shawn207.github.io/projects/pose/)
[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

> **Code release status.** The POSE stack is being open-sourced package by package. Available now, linked here as git submodules: the central exploration state machine [`autonomous_robot_pose`](https://github.com/Shawn207/autonomous_robot_pose) and the TSP solver wrapper [`lkh_tsp_solver`](https://github.com/Shawn207/lkh_tsp_solver). The mapping, viewpoint sampling, global planning and communication packages are not released yet, so the exploration stack cannot be built end to end at the moment. The sensor front end used on the robot is published separately as three standalone tools, listed under [Sensor toolboxes](#sensor-toolboxes). See [Code](#code) for the per-package status.
>
> **Code authors:** [Xiaoyang Zhan](https://github.com/Shawn207) and [Shiyu Chen](https://github.com/ChenCN22).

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

The sensor suite is a 360° LiDAR stacked under a dual-fisheye panoramic camera (Insta360 X4) on a two-layer 3D-printed mount that fixes the LiDAR-camera extrinsics. The camera is read through [`insta360_driver`](https://github.com/ChenCN22/insta360_driver), the extrinsics are obtained once with [`lidar_camera_calibration`](https://github.com/ChenCN22/lidar_camera_calibration), and [`lidar_camera_fusion`](https://github.com/ChenCN22/lidar_camera_fusion) projects the LiDAR points into both fisheye images for semantic labeling and colorization. The labeled points are accumulated into the object-centric map. Because the whole suite rides on Spot's body, pitching and rolling the body re-aims every sensor at once.

<p align="center">
  <img src="docs/spot_sensorfusion.png" width="100%" />
</p>

*Omnidirectional Camera-LiDAR suite and fusion. Left: the sensor stack on the two-layer mount. Middle: LiDAR points projected into the two fisheye views. Right: the resulting colorized point cloud.*

## Code

This repository is the entry point of the POSE release. The exploration packages are ROS 1 (catkin) packages, each in its own repository named `<package>_pose`; the ROS package name inside stays `<package>`, so launch files and `roslaunch` commands are unchanged. Released packages are linked here as **git submodules**, so a recursive clone of this repository gives you the source tree to build.

### Exploration stack

| Repository | ROS package | Role | Status |
|---|---|---|---|
| [autonomous_robot_pose](https://github.com/Shawn207/autonomous_robot_pose) | `autonomous_robot` | Central finite-state machine: replanning, waypoint execution, 5-DoF posture execution, recovery, termination | Released (submodule) |
| `map_manager_pose` | `map_manager` | Occupancy and object-centric semantic mapping, coverage statistics | Coming soon |
| `frontiers_manager_pose` | `frontiers_manager` | Geometric frontiers, pose-aware object viewpoint sampling, VLM-assisted pruning | Coming soon |
| `global_planner_pose` | `global_planner` | Global TSP tour planning over semantic and geometric viewpoints | Coming soon |
| `communication_manager_pose` | `communication_manager` | Inter-module and multi-robot messaging | Coming soon |
| [lkh_tsp_solver](https://github.com/Shawn207/lkh_tsp_solver) | `lkh_tsp_solver` | ROS wrapper around the [LKH-3](http://webhotel4.ruc.dk/~keld/research/LKH-3/) heuristic, used by `global_planner` to solve the viewpoint tour as a TSP | Released (submodule) |

`autonomous_robot` depends on `map_manager`, `frontiers_manager`, `global_planner` and `communication_manager`, so the exploration stack does not build until they are released.

### Sensor toolboxes

The omnidirectional Camera-LiDAR front end is released as three standalone tools. They are **not part of this source tree**: they are general-purpose, have their own build instructions and environments, and are used around the exploration stack rather than compiled with it. Calibration and fusion are offline / side tools; only the camera driver runs alongside the exploration stack on the robot.

| Tool | What it does | Environment |
|---|---|---|
| [insta360_driver](https://github.com/ChenCN22/insta360_driver) | ROS 1 driver for the Insta360 X4: streams the dual fisheye images, the stitched equirectangular image, the omnidirectional camera model and the IMU over USB. Runs on the robot together with the exploration stack. | Ubuntu 20.04, ROS Noetic, Insta360 Camera SDK |
| [lidar_camera_calibration](https://github.com/ChenCN22/lidar_camera_calibration) | Target-less LiDAR-camera extrinsic calibration for any LiDAR / camera pair, as scripts around [direct_visual_lidar_calibration](https://github.com/koide3/direct_visual_lidar_calibration) in its Docker image; supports fisheye, omnidirectional and equirectangular camera models. Run once per sensor rig. | Docker, NVIDIA GPU |
| [lidar_camera_fusion](https://github.com/ChenCN22/lidar_camera_fusion) | ROS 2 node that colors the LiDAR cloud from one or two cameras and draws the LiDAR points on the images, reading the calibration file written by the tool above. Also serves as a live check of the calibration. | Ubuntu 22.04, ROS 2 Humble |

**Phase 1 (in progress):** the exploration planner (`autonomous_robot`, `frontiers_manager`, `global_planner`) and the mapping module, runnable in simulation.

**Phase 2 (planned):** real-world deployment code, including the Spot platform interface and the integration of the sensor toolboxes above into the live semantic mapping pipeline. Timeline TBD.

## Installation

Tested on Ubuntu 20.04 with ROS Noetic.

```bash
# dependencies
sudo apt install ros-noetic-tf2 ros-noetic-tf2-geometry-msgs libeigen3-dev

# LKH-3 binary, called by lkh_tsp_solver
wget http://akira.ruc.dk/~keld/research/LKH-3/LKH-3.0.6.tgz
tar xvfz LKH-3.0.6.tgz && cd LKH-3.0.6 && make && sudo cp LKH /usr/local/bin && cd ..

# workspace: a recursive clone pulls every released package as a submodule
mkdir -p ~/catkin_ws/src && cd ~/catkin_ws/src
git clone --recursive https://github.com/Shawn207/POSE.git
# if you cloned without --recursive:  cd POSE && git submodule update --init --recursive

cd ~/catkin_ws && catkin_make
source devel/setup.bash
```

The exploration stack will not build until all `<package>_pose` repositories are released; see the status table above. To update the submodules to the commits pinned by the latest POSE commit, run `git pull && git submodule update --init --recursive`. The sensor toolboxes are installed separately following their own READMEs.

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
