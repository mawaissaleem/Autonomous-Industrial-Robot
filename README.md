# Autonomous Industrial Robot 🤖

This repository documents the development of an **Autonomous Industrial Robot** designed for both **manual** and **autonomous control**. The project integrates **ROS1 Noetic**, real hardware interfacing, CAD modeling, and control testing for industrial applications.

---

## 📂 Repository Structure

```
Autonomous-Industrial-Robot/
├── arduino_ros (mot3)/         # Arduino-based motor control using rosserial
├── base_ws (odom)/            # ROS workspace for odometry and navigation
├── pub command/               # ROS publisher command references
├── rosserial command/         # ROS-serial integration references
├── README.md                  # Project documentation
└── .git/                      # Git tracking
```

---

## 🛠️ Project Overview

### 3D CAD Model
- Complete CAD design with a 2D drawing.
- Includes a real-world image of the robot for comparison.

### Kinematics
- Forward and inverse kinematics processes presented in the Prezi.
- Demonstration videos of motion control included.

### Pick and Place Operation
- Video demonstration included in the Prezi.

### Static Structural Analysis
- Stress analysis of the metal structure.
- Heatmaps and output plots available in the Prezi.

### Manual RC Testing
- Testing with a transmitter and receiver.
- Video demonstration included in the Prezi.

### ROS1 Noetic Integration
- Hardware interfacing using Arduino and ROS serial communication.
- Circuit diagrams and process flow included in the Prezi.
- Video demonstration of ROS + real hardware integration.

### Autonomous Mode
- Zone detection (**Inbound, Outbound, Charging Bay**).
- Box transport between zones and return to charging bay.

---

## 📑 Prezi Presentation
All process flows, diagrams, plots, and videos are compiled in the Prezi presentation for easy reference.  
👉 [Prezi Presentation](https://prezi.com/view/fDlzVZ13IRRGNhwwTzV5/?referral_token=JMJvkYlnB3FN)

---

## 📸 Visuals

### Real Robot
![Real Robot](assets/robot.jpeg)

### CAD Model
![CAD Model](assets/cad_model.png)

---

## 🔧 Tech Stack

- **ROS1 Noetic**
- **Arduino (rosserial)**
- **SolidWorks / CAD**
- **RC Transmitter & Receiver**
- **Python / C++** for ROS nodes
- **Gazebo / RViz** for simulation and visualization

---

## 🚀 How to Run

### Setup ROS1 Noetic on Ubuntu 20.04

### Clone the Repository
```bash
git clone https://github.com/your-username/Autonomous-Industrial-Robot.git
cd Autonomous-Industrial-Robot
```

### Build the ROS Workspace
```bash
cd base_ws
catkin_make
source devel/setup.bash
```

### Upload Arduino Code
- Upload code from the **arduino_ros (mot3)** folder to your Arduino.

### Run ROS-Serial Communication
- Use commands from the **rosserial command** folder to establish hardware communication.

### Test Motor and Gripper Movements
- Use publisher commands from the **pub command** folder.

### Run Simulation
```bash
roslaunch your_package simulation.launch
```

### Run Manual Control
```bash
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```

---

## 🔮 Future Improvements

- Integration of **Computer Vision** for dynamic object detection.
- Enhanced path planning algorithms (e.g., **D* Lite, RRT***).
- Deployment on a **real industrial robot platform**.

---

