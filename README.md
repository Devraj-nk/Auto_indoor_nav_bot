# Autonomous Indoor Navigation Robot

A ROS 2 project that simulates a differential-drive mobile robot navigating a warehouse-style indoor environment autonomously. The robot builds a map of its surroundings using SLAM, localizes itself within that map, and plans/executes collision-free paths to goals selected in RViz — all in a Gazebo simulation, using the Nav2 navigation stack.

## What this project is about

This is an indoor autonomous navigation robot built on **ROS 2** and the **Nav2** navigation framework. It targets indoor logistics-style scenarios (e.g. a warehouse floor) where a robot needs to move from point A to point B on its own while avoiding obstacles.

The project covers the full navigation pipeline:

1. **Robot model** — a custom differential-drive robot (`robot.urdf.xacro`) with two driven wheels, a rear caster for balance, a 360° LiDAR, and an IMU for stability/odometry.
2. **Simulation** — the robot and a warehouse world (`warehouse.world`) are loaded into **Gazebo**, providing physics, sensor data, and a virtual environment to test in without needing real hardware.
3. **Mapping (SLAM)** — using `slam_toolbox`, the robot can be driven around manually to build an occupancy-grid map of an unknown space, which is then saved as a reusable map (`warehouse_map.yaml` / `.pgm`).
4. **Localization & Path Planning (Nav2)** — once a map exists, the **Nav2** stack (AMCL for localization, costmaps, planners, and controllers) lets the robot localize itself on the map and autonomously plan/drive a path to any goal pose.
5. **Visualization** — RViz2 configs (`nav2.rviz`, `slam.rviz`) are provided to visualize the robot, sensor data, costmaps, and to send navigation goals interactively.
6. **Manual control** — a simple keyboard teleop script (`simple_control.py`) is included for manually driving the robot, primarily used while mapping a new environment.

In short: this repo lets you spin up a simulated warehouse robot, either map a new space yourself or use the pre-built warehouse map, and then click a destination in RViz and watch the robot autonomously navigate to it.

### Key components

| Component | Purpose |
|---|---|
| `indoor_robot` (ROS 2 package) | Core package containing launch files, config, robot model, world, and maps |
| Gazebo + `warehouse.world` | Physics simulation of the robot in a warehouse environment |
| `robot.urdf.xacro` | Robot description: chassis, wheels, caster, LiDAR, IMU, and Gazebo plugins (diff-drive controller, laser scanner, IMU sensor) |
| `slam_toolbox` | Builds an occupancy grid map from LiDAR scans while the robot is driven around |
| Nav2 (`nav2_bringup`, `nav2_params.yaml`) | Localization (AMCL), costmaps, path planning, and path following |
| RViz2 (`nav2.rviz`, `slam.rviz`) | Visualization and interactive goal-setting |
| `simple_control.py` | Keyboard teleop (W/A/S/D) for manual driving |

## Build

```bash
cd ~/ros2_ws
colcon build --packages-select indoor_robot
```

## Source workspace

```bash
source install/setup.bash
```

## Add to bashrc for convenience

```bash
echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
```

## 🚀 Quick Start

### Option A: Autonomous Navigation (Recommended)

**Terminal 1 - Simulation:**

```bash
cd ~/ros2_ws
source install/setup.bash
ros2 launch indoor_robot gazebo.launch.py
```

Wait for Gazebo to fully load (~10 seconds)

**Terminal 2 - Navigation:**

```bash
source install/setup.bash
ros2 launch nav2_bringup bringup_launch.py \
  use_sim_time:=True \
  autostart:=True \
  map:=$(ros2 pkg prefix indoor_robot)/share/indoor_robot/maps/warehouse_map.yaml \
  params_file:=$(ros2 pkg prefix indoor_robot)/share/indoor_robot/config/nav2_params.yaml
```

**Terminal 3 - Visualization:**

```bash
source install/setup.bash
ros2 launch nav2_bringup rviz_launch.py
```

In RViz:

- Click "2D Pose Estimate" (top toolbar)
- Click on map where robot is in Gazebo, drag to set orientation
- Click "Nav2 Goal" (top toolbar)
- Click destination → Robot navigates autonomously! 🎉

### Option B: Manual Mapping (Create New Map)

**Terminal 1 - Simulation:**

```bash
ros2 launch indoor_robot gazebo.launch.py
```

**Terminal 2 - SLAM:**

```bash
ros2 launch indoor_robot slam.launch.py
```

**Terminal 3 - Manual Control:**

```bash
cd ~/ros2_ws/src/indoor_robot/scripts
python3 simple_control.py
```

Use W/A/S/D keys to drive, Space to stop, Q to quit

**Terminal 4 - Save Map (after exploring):**

```bash
cd ~/ros2_ws/src/indoor_robot/maps
ros2 run nav2_map_server map_saver_cli -f my_new_map
```
