# 🤖 Simple Robot URDF - ROS 2 Jazzy

A beginner-friendly **URDF (Unified Robot Description Format)** robot model for **ROS 2 Jazzy**.  
This project demonstrates how to create, visualize, and control a simple **2-wheeled differential drive robot** using ROS 2's robot description tools.

![ROS 2 Jazzy](https://img.shields.io/badge/ROS%202-Jazzy-brightgreen)
![URDF](https://img.shields.io/badge/URDF-Robot%20Model-blue)
![RViz](https://img.shields.io/badge/Visualization-RViz2-orange)

---

## 🚀 Features

- 🦾 **Complete URDF Implementation** – Full robot description with links, joints, and properties  
- 🎨 **Visual & Collision Properties** – Blue chassis with black wheels for clear visualization  
- 🧭 **RViz Integration** – Pre-configured visualization settings  
- 🕹️ **Interactive Control** – Joint State Publisher GUI for real-time joint control  
- ⚙️ **ROS 2 Jazzy Compatible** – Built for the latest ROS 2 distribution  
- 🚀 **Launch System** – Easy-to-use launch files for quick startup  

---

## 🤖 Robot Specifications

| Component | Specifications |
|-----------|----------------|
| **Base Link** | 0.4m × 0.2m × 0.1m rectangular chassis |
| **Wheels** | Two 0.1m radius wheels with continuous joints |
| **Materials** | Blue chassis, black wheels |
| **Joint Type** | Continuous rotation joints for differential drive |
| **Mass Properties** | Properly defined inertial parameters |

---

## 📁 Project Structure

```
simple_robot/
├── urdf/
│   └── simple_robot.urdf        # Main robot description file
├── launch/
│   └── display.launch.py        # Launch file for visualization
├── rviz/
│   └── urdf_config.rviz         # RViz configuration
├── CMakeLists.txt               # Build configuration
├── package.xml                  # Package dependencies
└── README.md                    # This file
```

---

## 🛠️ Installation & Setup

### 🧩 Prerequisites
- ROS 2 **Jazzy** (installed and sourced)
- Basic knowledge of ROS 2 workspace structure

### 📦 Dependencies
```bash
sudo apt update
sudo apt install ros-jazzy-rviz2 ros-jazzy-robot-state-publisher ros-jazzy-joint-state-publisher-gui
```

---

## ⚙️ Build Instructions

Make sure your ROS 2 workspace is properly set up:
```bash
cd ~/ros2_urdf_ws/src
git clone https://github.com/<your-username>/simple_robot.git
cd ~/ros2_urdf_ws
colcon build
source install/setup.bash
```

---

## ▶️ Execution Steps

<details>
<summary>🖥️ Terminal 1 – Robot State Publisher</summary>

```bash
ros2 run robot_state_publisher robot_state_publisher ~/ros2_urdf_ws/src/simple_robot/urdf/simple_robot.urdf
```
</details>

<details>
<summary>⚙️ Terminal 2 – Joint State Publisher GUI</summary>

```bash
ros2 run joint_state_publisher_gui joint_state_publisher_gui
```
</details>

<details>
<summary>🌐 Terminal 3 – Launch RViz2</summary>

```bash
rviz2
```
</details>

---

## 🧩 Launch File Usage

You can launch everything easily using:
```bash
ros2 launch simple_robot display.launch.py
```

This will:
- Start the **Robot State Publisher**
- Open the **Joint State Publisher GUI**
- Launch **RViz2** with the preloaded configuration

---

## 🎯 Expected Output

After running the above commands, you should see:
- A **blue rectangular chassis** with **two black wheels** in **RViz2**
- Wheels that rotate interactively when adjusted in the **Joint State Publisher GUI**

---

## 🧠 Key Learning Points

- Understanding the **structure of a URDF** file (links, joints, materials)
- Setting up the **Robot State Publisher** and **Joint State Publisher GUI**
- Visualizing URDF models in **RViz2**
- Using **launch files** for quick setup

---

## 💡 Troubleshooting Tips

| Issue | Possible Solution |
|-------|--------------------|
| Robot not visible in RViz2 | Check if the correct URDF file path is given |
| Wheels not rotating | Ensure joint names match between URDF and GUI |
| RViz shows no frames | Add `TF` and `RobotModel` displays manually |
| Launch fails | Source your workspace using `source install/setup.bash` |

---


