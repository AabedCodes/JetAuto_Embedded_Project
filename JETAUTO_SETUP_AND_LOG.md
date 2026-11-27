# Hiwonder JetAuto — Setup Guide, Discovery Log & Reference

This document records the exact hardware/software configuration discovered on our lab **Hiwonder JetAuto**, the steps completed so far, and the verified commands to connect, run SLAM, save maps, and start building our embedded systems project.

---

## 1. Verified System & Hardware Profile

| Component | Verified Value / Details |
| :--- | :--- |
| **Robot Platform** | Hiwonder JetAuto (Mecanum chassis + expansion board with IMU, encoders, OLED, buzzer, LEDs) |
| **Host OS (Native)** | Ubuntu 18.04, **ROS 1 Melodic** (`1.14.13`), Image `\|V2.0.2\|App1.0\|2024-10-19\|` |
| **Docker Environment** | Container `jetauto` (`ros:humble`), **ROS 2 Humble**, Image `\|V1.0.1\|2024-10-21\|` |
| **LiDAR** | RPLIDAR **A1M8** (Firmware `1.29`, Boost mode, 10 Hz, 12 m max range) — **Verified OK** |
| **Depth Camera** | Orbbec **Astra Pro Plus** (`vendor_id: 0x2bc5`) — **Not detected over USB during first test (see Section 6)** |
| **JetAuto Wi-Fi Hotspot** | `HW-XXXX` (Password: `hiwonder`) |
| **JetAuto IP (AP Mode)** | `192.168.149.1` (`172.17.0.1` is Docker bridge) |
| **Host SSH / NoMachine Login** | Username: `jetauto` / Password: `hiwonder` |
| **ROS 2 Docker Container** | Container name: `jetauto`, User inside container: `ubuntu` |

> **Why there were two usernames (`ubuntu` vs `jetauto`):**
> On this JetAuto image, the host OS runs **Ubuntu 18.04 + ROS 1 Melodic** under user `jetauto`, while the terminal icon on the Jetson desktop opens inside a **ROS 2 Humble Docker container** under user `ubuntu`. SSH and NoMachine connect to the **host OS**, so they require `jetauto` / `hiwonder`.

---

## 2. What We Completed So Far

1. **Identified the robot's network, hardware, and dual-ROS setup**
   - Checked `whoami`, `hostname -I`, and `echo $ROS_DISTRO` on the Jetson screen (inside the ROS 2 Docker container: `ubuntu`, `192.168.149.1`, `humble`).
   - Discovered the host OS runs ROS 1 Melodic under `jetauto@jetauto` and hosts the `jetauto` (`ros:humble`) Docker container (`docker ps -a`).
2. **Set up Mac-to-JetAuto remote workflow (no USB stick needed)**
   - Connected Mac directly to the JetAuto Wi-Fi hotspot (`HW-XXXX`, password `hiwonder`).
   - Verified SSH access via `ssh jetauto@192.168.149.1`.
   - Installed **NoMachine** (free client) for remote desktop / live RViz viewing on port `4000`.
3. **Mapped all desktop shortcuts to their exact source scripts (To-Do #1)**
   - Inspected `~/Desktop/*.desktop` and read `slam.sh`, `slam_automatic.sh`, and `navigation.sh`.
   - Confirmed all desktop shortcuts run **ROS 1 Melodic** from `~/jetauto_ws`.
4. **Ran a clean manual SLAM test and captured live topics (To-Do #2)**
   - Stopped the background phone-app service (`sudo systemctl stop start_app_node`).
   - Launched Gmapping SLAM (`roslaunch jetauto_slam slam.launch robot_name:=/ master_name:=/`).
   - Verified LiDAR health (`OK`, 10 Hz), IMU gyro calibration, and first scan registration.
   - Recorded the full `rostopic list` (Section 5).
5. **Saved a map and stopped cleanly (To-Do #3)**
   - Saved a **416 × 192** map (`0.050 m/pix`) to `/home/jetauto/my_map.pgm` and `/home/jetauto/my_map.yaml`.
   - Stopped SLAM cleanly with `Ctrl+C` (confirmed `------motor stop-------` and full node shutdown).

---

## 3. Full Step-by-Step Reference Commands

### A. Connect from Mac (SSH, Antigravity, NoMachine)

1. Connect your Mac Wi-Fi to the JetAuto hotspot (`HW-XXXX`, password: `hiwonder`).
2. **SSH (Host / ROS 1):**
   ```bash
   ssh jetauto@192.168.149.1
   # Password: hiwonder
   ```
3. **Antigravity Remote-SSH:**
   - Press `Cmd + Shift + P` → **Remote-SSH: Connect to Host** → `jetauto@192.168.149.1` (password `hiwonder`).
   - Open `/home/jetauto/jetauto_ws`.
4. **NoMachine (GUI / RViz):**
   - Add connection: Host `192.168.149.1`, Port `4000`, Protocol `NX`.
   - Login: `jetauto` / `hiwonder`.
5. **Enter the ROS 2 Humble Docker container (optional, from host SSH):**
   ```bash
   docker exec -it -u ubuntu jetauto zsh
   ```

---

### B. Run a Clean Manual SLAM Session (Host / ROS 1)

1. **Terminal 1 — Stop the auto-start phone-app service and start SLAM:**
   ```bash
   sudo systemctl stop start_app_node
   roslaunch jetauto_slam slam.launch robot_name:=/ master_name:=/
   ```
   Wait ~10 seconds for `RPLidar health status : OK.`, `Gyro calibration complete!`, and `Registering First Scan`.

2. **Terminal 2 (inside NoMachine) — Open RViz to watch the map build live:**
   ```bash
   rviz -d ~/jetauto_ws/src/jetauto_slam/rviz/gmapping_desktop.rviz
   ```

3. **Terminal 3 — Drive the robot slowly with the keyboard:**
   ```bash
   roslaunch jetauto_peripherals teleop_key_control.launch robot_name:=/
   ```

4. **Check active topics while SLAM is running (any extra terminal):**
   ```bash
   rostopic list
   ```

---

### C. Save the Map, View It on Mac, and Stop Cleanly

1. **Stop the wheels first:** Press `Ctrl+C` in the keyboard teleop terminal.
2. **Save the map BEFORE stopping SLAM** (in another terminal):
   ```bash
   rosrun map_server map_saver -f ~/my_map
   ```
   This creates `/home/jetauto/my_map.pgm` (grayscale image) and `/home/jetauto/my_map.yaml` (resolution & origin metadata).
3. **Stop SLAM cleanly:** Press `Ctrl+C` in the SLAM terminal and wait 3–5 seconds for all nodes to exit.
4. **Copy and open the map on your Mac** (run in a local Mac Terminal, not SSH):
   ```bash
   scp jetauto@192.168.149.1:~/my_map.pgm ~/Desktop/ && open ~/Desktop/my_map.pgm
   ```
5. **Re-enable the default phone app later (optional):**
   ```bash
   sudo systemctl start start_app_node
   ```

---

## 4. Desktop Shortcuts & Source Code Map

All desktop shortcuts live in `/home/jetauto/Desktop/*.desktop` on the host OS:

| Shortcut | Script Executed | What It Does |
| :--- | :--- | :--- |
| **SLAM** | `~/jetauto_ws/src/jetauto_bringup/scripts/slam.sh` | Stops `start_app_node`, kills `rosmaster`, launches `jetauto_slam/slam.launch` (Gmapping), RViz (`gmapping_desktop.rviz`), keyboard teleop, and `map_save.py`. |
| **SLAM Automatic** | `~/jetauto_ws/src/jetauto_bringup/scripts/slam_automatic.sh` | Stops `start_app_node`, launches `jetauto_slam/slam.launch slam_methods:=explore`, and opens RViz (`explore_desktop.rviz`). |
| **Navigation** | `~/jetauto_ws/src/jetauto_bringup/scripts/navigation.sh` | Stops `start_app_node`, launches `jetauto_navigation/navigation.launch map:=explore`, `publish_point.launch`, and RViz (`navigation_desktop.rviz`). |
| **Tool** | `~/jetauto_software/tool/tool.sh` | Hiwonder hardware configuration tool. |
| **Arm** | `~/jetauto_software/arm_pc/arm.sh` | Hiwonder robotic arm control UI (if arm is attached). |

**ROS 2 Workspace Packages (inside `jetauto` Docker container at `/home/ubuntu/ros2_ws/src`):**
`app`, `calibration`, `driver`, `example`, `interfaces`, `navigation`, `peripherals`, `simulations`, `slam` (`slam.launch.py`, `rviz_slam.launch.py`, `rtabmap_slam.launch.py`, `rviz_rtabmap.launch.py`), `xf_mic_asr_offline`, `xf_mic_asr_offline_msgs`.

---

## 5. Verified Live ROS 1 Topics (During SLAM)

Captured via `rostopic list` while `jetauto_slam/slam.launch` was running:

### Sensors & Localization
* `/scan` — Filtered 2D LiDAR scan (`laser_filter` output)
* `/scan_raw` — Raw RPLIDAR A1 scan
* `/imu`, `/imu_corrected`, `/ros_robot_controller/imu_raw` — IMU data
* `/odom`, `/odom_raw` — EKF-fused and raw wheel odometry
* `/tf`, `/tf_static` — Coordinate transforms (`map` → `odom` → `base_footprint` → `lidar_frame`)

### Mapping (SLAM)
* `/map` — Live `nav_msgs/OccupancyGrid` (for our live web dashboard & frontier exploration)
* `/map_metadata` — Map resolution, width, height, and origin
* `/jetauto_slam_gmapping/entropy` — SLAM pose uncertainty

### Motion Control
* `/jetauto_controller/cmd_vel` — Chassis velocity command input (used by `jetauto_odom_publisher` and `joystick_control`)
* `/cmd_vel` — Standard velocity topic
* `/ros_robot_controller/set_motor` — Low-level direct motor control

### Direct Hardware I/O & Telemetry (Expansion Board)
* `/ros_robot_controller/battery` — Live battery voltage
* `/ros_robot_controller/set_buzzer` — Onboard buzzer (audio alert on human/obstacle stop)
* `/ros_robot_controller/set_led` — Onboard RGB/status LEDs (visual safety state)
* `/ros_robot_controller/set_oled` — Onboard OLED screen (live status readout)
* `/ros_robot_controller/button` — Physical onboard buttons

---

## 6. Known Issues & Next Steps

### Hardware Check Needed
* **Depth Camera Not Detected:** During SLAM startup, `orbbec_camera_node` logged:
  ```text
  Current found device(s): (0)
  [WARN] No device found
  ```
  **Action:** Check the Orbbec Astra Pro Plus USB cable on the Jetson and run `lsusb` on the host to confirm vendor ID `2bc5` appears.

### Decisions Before Writing Code
1. **Confirm with Professor:**
   - Is **C++** (`roscpp` / `rclcpp`) accepted alongside pure **C** (for low-level safety/driver logic)?
   - Are standard ROS SLAM packages (`gmapping` / `slam_toolbox`) allowed if we build the **safety-stop layer**, **autonomous frontier exploration**, **hardware feedback**, and **web dashboard** ourselves?
2. **Lock in ROS Version:**
   - **Recommended:** **ROS 1 Melodic (native on host)** — no Docker overhead, directly matches the hardware drivers and desktop scripts, and already verified working end-to-end.

### Project Build Roadmap
1. **Deterministic Safety Layer (C / C++):** Velocity multiplexer + watchdog sitting between exploration and `/jetauto_controller/cmd_vel`, fusing `/scan` (and depth camera once connected) with a strict state machine (`EXPLORING` → `OBSTACLE_HOLD` → `CLEAR_CONFIRM` → `RESUME`).
2. **Real-Time Hardware Feedback (C / C++):** Drive `/ros_robot_controller/set_buzzer`, `set_led`, and `set_oled` and monitor `/ros_robot_controller/battery`.
3. **Autonomous Frontier Exploration:** Frontier detector reading `/map` + `/odom` to autonomously explore unmapped space until coverage is complete.
4. **Live Web Dashboard:** Stream `/map`, robot pose, `/scan`, battery, and safety state over WebSockets to a browser canvas with manual Start / Pause / E-Stop controls.
