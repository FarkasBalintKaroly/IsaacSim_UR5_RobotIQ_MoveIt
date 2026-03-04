# IsaacSim UR5 + Robotiq MoveIt Integration

This repository provides a simulation setup for a **UR5e robotic arm with a Robotiq 2F-85 gripper** using **NVIDIA Isaac Sim**, **ROS 2**, and **MoveIt 2**.

The goal of this project is to enable a reproducible simulation environment where motion planning can be performed with MoveIt while the robot is simulated inside Isaac Sim.

---

## Features

- UR5e robot model
- Robotiq 2F-85 gripper integration
- ROS 2 compatible robot description (URDF/Xacro)
- MoveIt-ready robot configuration
- Isaac Sim USD scene
- RViz visualization launch files

---

## Repository Structure

```
.
├── ur5_moveit.usd
├── README.md
└── src
    ├── ur5e_2f85_description_pkg
    ├── Universal_Robots_ROS2_Description
    ├── Universal_Robots_ROS2_Gazebo_Simulation
    └── ros2_robotiq_gripper
```

| Directory | Description |
|-----------|-------------|
| `ur5_moveit.usd` | Isaac Sim stage containing the UR5 robot setup |
| `ur5e_2f85_description_pkg` | Robot description package containing URDF, Xacro and launch files |
| `Universal_Robots_ROS2_Description` | Official Universal Robots ROS2 robot description |
| `Universal_Robots_ROS2_Gazebo_Simulation` | Simulation related components |
| `ros2_robotiq_gripper` | Robotiq gripper ROS2 interface |

---

## Requirements

Recommended environment:

- **Ubuntu 22.04**
- **ROS 2 Humble**
- **MoveIt 2**
- **NVIDIA Isaac Sim**
- `colcon`
- `rosdep`

---

## Installation

### Create a ROS workspace

```bash
mkdir -p ~/isaacsim_ur5_ws/src
cd ~/isaacsim_ur5_ws/src
```

Clone the repository:

```bash
git clone --recurse-submodules https://github.com/FarkasBalintKaroly/IsaacSim_UR5_RobotIQ_MoveIt.git
```

If the repository was cloned without submodules:

```bash
git submodule update --init --recursive
```

### Install dependencies

```bash
cd ~/isaacsim_ur5_ws

rosdep update
rosdep install --from-paths src --ignore-src -r -y
```

### Build the workspace

```bash
source /opt/ros/humble/setup.bash

cd ~/isaacsim_ur5_ws
colcon build --symlink-install

source install/setup.bash
```

---

## Running the Robot Model

### Visualizing the robot in RViz

Launch the UR5 model:

```bash
ros2 launch ur5e_2f85_description_pkg view_ur5e.launch.py
```

Launch the UR5 with Robotiq gripper:

```bash
ros2 launch ur5e_2f85_description_pkg view_ur5e_2f85.launch.py
```

This will start:

- `robot_state_publisher`
- RViz visualization
- URDF/Xacro robot model

---

## Running the Isaac Sim Scene

1. Start NVIDIA Isaac Sim.
2. Open the scene:

   ```
   ur5_moveit.usd
   ```

3. Enable required extensions:
   - ROS2 Bridge
   - OmniGraph ROS nodes (if used)

4. Start simulation.

---

## MoveIt Integration

Typical workflow:

1. Isaac Sim runs the robot simulation.
2. ROS 2 nodes publish:

   ```
   /joint_states
   /tf
   ```

3. MoveIt performs motion planning.
4. Planned trajectories are executed in the simulator.

---

## References

- [ROS 2](https://docs.ros.org)
- [MoveIt 2](https://moveit.ros.org)
- [NVIDIA Isaac Sim](https://developer.nvidia.com/isaac-sim)
- [Universal Robots ROS2 packages](https://github.com/UniversalRobots)
