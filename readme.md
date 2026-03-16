# 🤖 Go2 Navigator — Unified Control, Mapping & Navigation App

<div align="center">

![Go2 Navigator Banner](https://img.shields.io/badge/Robot-Unitree%20Go2-blue?style=for-the-badge&logo=ros&logoColor=white)
![ROS2](https://img.shields.io/badge/ROS2-Humble%2FIron-22314E?style=for-the-badge&logo=ros)
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active%20Development-orange?style=for-the-badge)

**A fully integrated GUI application to control, map, and autonomously navigate with the Unitree Go2 — no manual terminal commands required.**

[Features](#-features) • [Demo](#-demo) • [Installation](#-installation) • [Usage](#-usage) • [Architecture](#-architecture) • [Roadmap](#-roadmap)

</div>

---

## 📌 Overview

**Go2 Navigator** is a desktop/web-based application built for the [Unitree Go2](https://www.unitree.com/go2/) quadruped robot. It provides a unified interface to:

- **Teleoperate** the robot in real time
- **Build 2D maps** of the environment using SLAM
- **Send autonomous navigation goals** via a clickable map UI
- **Monitor sensor data** — LiDAR, IMU, battery, odometry — all in one place

> 💡 **No terminal required.** Everything runs from within the application — from launching ROS2 nodes to setting navigation goals.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🎮 **Robot Control** | Keyboard / joystick teleoperation with speed controls |
| 🗺️ **SLAM Mapping** | Real-time 2D map building using LiDAR (SLAM Toolbox / Cartographer) |
| 📍 **Autonomous Navigation** | Click-to-navigate on live map using Nav2 |
| 📡 **Sensor Dashboard** | Live LiDAR scan, IMU data, battery status |
| 🚀 **One-Click Launch** | Start/stop all ROS2 nodes from the GUI — no manual `ros2 launch` needed |
| 💾 **Map Save/Load** | Save maps for later reuse and load them for localization |
| 🔄 **Multi-Mode** | Switch between Mapping mode and Navigation mode seamlessly |

---

## 🎬 Demo

> *(Add screenshots or GIF of your app here)*

```
📁 media/
   ├── mapping_demo.gif
   ├── navigation_demo.gif
   └── app_screenshot.png
```

---

## 🛠️ Tech Stack

- **Robot**: Unitree Go2 (EDU / Air / Pro)
- **Middleware**: ROS2 (Humble / Iron)
- **SLAM**: SLAM Toolbox / Cartographer ROS
- **Navigation**: Nav2 Stack
- **GUI**: Python (PyQt5 / Tkinter) or React + WebSocket bridge
- **Communication**: `unitree_ros2` SDK, `unitree_sdk2`
- **Visualization**: RViz2 embedded or custom canvas renderer

---

## 📦 Installation

### Prerequisites

```bash
# ROS2 (Humble recommended)
# Ubuntu 22.04

sudo apt update
sudo apt install ros-humble-desktop ros-humble-nav2-bringup \
    ros-humble-slam-toolbox ros-humble-cartographer-ros
```

### Clone & Setup

```bash
git clone https://github.com/Vamsikrishna2427/go2-navigator.git
cd go2-navigator

# Install Python dependencies
pip install -r requirements.txt

# Build the ROS2 workspace
cd ros2_ws
colcon build --symlink-install
source install/setup.bash
```

### Unitree SDK Setup

```bash
# Clone Unitree ROS2 SDK
git clone https://github.com/unitreerobotics/unitree_ros2.git
# Follow their setup guide, then source it in your environment
```

---

## 🚀 Usage

### Launch the Application

```bash
python app/main.py
```

That's it. The app will:
1. Detect the Go2 connection (WiFi or Ethernet)
2. Launch all required ROS2 nodes in the background
3. Open the control dashboard

### Modes

| Mode | What it does |
|---|---|
| **Mapping** | Starts SLAM, lets you teleoperate to build a map |
| **Navigation** | Loads a saved map, localizes robot, click to set goal |

---

## 🏗️ Architecture

```
go2-navigator/
├── app/
│   ├── main.py              # App entry point
│   ├── gui/                 # UI components
│   │   ├── control_panel.py
│   │   ├── map_viewer.py
│   │   └── sensor_panel.py
│   └── ros_bridge/          # ROS2 node launchers & subscribers
│       ├── node_manager.py  # Programmatically starts ROS2 nodes
│       ├── slam_handler.py
│       └── nav_handler.py
├── ros2_ws/
│   └── src/
│       └── go2_bringup/     # Custom launch files
│           └── launch/
│               ├── mapping.launch.py
│               └── navigation.launch.py
├── maps/                    # Saved map files (.pgm + .yaml)
├── config/                  # Nav2 & SLAM params
│   ├── nav2_params.yaml
│   └── slam_params.yaml
├── requirements.txt
└── README.md
```

---

## ⚙️ Configuration

Edit `config/nav2_params.yaml` to tune navigation behavior (speed, costmap inflation, planner type, etc.).

Edit `config/slam_params.yaml` to tune SLAM resolution and update rates.

---

## 🗺️ Roadmap

- [x] Basic teleoperation via GUI
- [x] SLAM map building with live visualization
- [x] Click-to-navigate with Nav2
- [x] One-click node launcher (no manual terminal)
- [ ] 3D map support (OctoMap / 3D LiDAR)
- [ ] Multi-floor navigation
- [ ] Voice command integration
- [ ] Web-based remote access
- [ ] Obstacle avoidance fine-tuning

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

```bash
git checkout -b feature/your-feature-name
git commit -m "feat: add your feature"
git push origin feature/your-feature-name
```

---

## 👨‍💻 Author

**Vamsikrishna Vechalapu**  
Student @ Kakinada Institute of Engineering and Technology (KIET) | AI & Robotics  
📍 Visakhapatnam, Andhra Pradesh, India

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/your-profile)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=flat&logo=github)](https://github.com/Vamsikrishna2427)

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

<div align="center">
Built with ❤️ and ROS2 | If this helped you, give it a ⭐
</div>
