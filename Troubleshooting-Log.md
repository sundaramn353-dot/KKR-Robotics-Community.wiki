# 🛠️ Robotics Troubleshooting & Bug Fixes Log

This log is the official record of technical challenges and solutions documented by the KKR-Robotics-Community.

| Date | Category | Issue / Error | Professional Solution | Contributor |
| :--- | :--- | :--- | :--- | :--- |
| 12-05-26 | **PID** | PID Tuning issue (Oscillation) | Adjusted `Kp` value to dampen movements and stabilized the PID loop. | Community Lead  |
| 13-05-26 | **Nav2** | Costmap2D: Message Filter dropping message | Synchronize system clocks between robot and workstation. Check Lidar frequency. | KKR Expert |
| 13-05-26 | **Nav2** | No recovery behaviors available | Verify `recovery_server` is in the launch file. Check for local planner obstacles. | KKR Expert |
| 13-05-26 | **Gazebo** | Model not found: `[model_name]` | Add model path to `GAZEBO_MODEL_PATH` environment variable in `.bashrc`. | Community Lead |
| 13-05-26 | **Gazebo** | Inertia values are zero | Ensure all `<inertial>` tags in URDF have non-zero mass and `ixx, iyy, izz`. | KKR Expert |
| 13-05-26 | **Rviz2** | Global Status: Warn (No transform) | Launch `robot_state_publisher` and ensure all joints have valid TF frames. | KKR Expert |
| 13-05-26 | **Rviz2** | Pointcloud not showing | Check if the sensor topic (e.g., `/scan`) is active using `ros2 topic echo`. | Community Lead  |
| 13-05-26 | **MoveIt2** | Goal constraints violated | Increase the `planning_time` and check for self-collision in the SRDF file. | KKR Expert |
| 13-05-26 | **Hardware** | Micro-ROS: Serial transport failed | Check baud rate (115200). Ensure the Micro-ROS Agent is running on the host. | KKR Expert |
| 13-05-26 | **System** | Package not found after build | Always run `source install/setup.bash` after every `colcon build`. | KKR Expert |
| 13-05-26 | **DDS** | FastDDS: High latency on Wi-Fi | Switch to `CycloneDDS` or use a Discovery Server for optimized performance. | KKR Expert |

---
**Maintained by: KKR Family Lead**