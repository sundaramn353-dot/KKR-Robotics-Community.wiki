| Date | Issue | Hardware | Solution | Member Name |
| :--- | :--- | :--- | :--- | :--- |
| 12-05-26 | PID Tuning issue | Arduino Uno | Adjusted Kp value | Sundar |
<html><head></head><body>
Category | Issue / Error | Professional Solution
-- | -- | --
Nav2 | Costmap2D: Message Filter dropping message | Synchronize system clocks between robot and workstation. Check if Lidar frequency matches Nav2 params.
Nav2 | No recovery behaviors available | Verify recovery_server is in the launch file. Check if local planner is stuck in an obstacle.
Gazebo | Model not found: [model_name] | Add model path to GAZEBO_MODEL_PATH environment variable in .bashrc.
Gazebo | Inertia values are zero | Ensure all <inertial> tags in URDF have non-zero mass and ixx, iyy, izz.
Rviz2 | Global Status: Warn (No transform from [A] to [B]) | Launch robot_state_publisher and ensure all joints have valid TF frames.
Rviz2 | Pointcloud not showing | Check if the sensor topic (e.g., /scan) is active using ros2 topic echo.
MoveIt2 | Goal constraints violated | Increase the planning_time and check for self-collision in the SRDF file.
Hardware | Micro-ROS: Serial transport failed | Check baud rate (usually 115200). Ensure the Micro-ROS Agent is running on the host.
System | Package not found after colcon build | Always run source install/setup.bash after every build.
DDS | FastDDS: High latency on Wi-Fi | Switch to CycloneDDS or use a Discovery Server for better Wi-Fi performance.

</body></html>
buddy itha na troble shooting page la podalama adn next ena pananum 