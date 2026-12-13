# GPS Waypoint Navigation & Obstacle Sensing

Related source examples for GPS, IMU and LiDAR based mobile robot navigation. The standalone code in this repository is sensor processing, not a complete autonomous path planner.

| File | Purpose |
| --- | --- |
| `src/gps_sub.cpp` | Receives GPS fix and IMU heading, publishes data on `/gps_data` |
| `src/lidar_min_dist.cpp` | Reports minimum scan range and its angle |

The collaborative [NOIR-26 RADO controller](https://github.com/Pranav-710/NOIR-26/blob/main/src/cpp_pubsub/src/rado_final.cpp) demonstrates related waypoint guidance and reactive avoidance. It remains in the team repository, with original credits intact; it is not the exact standalone robot firmware.

## Principle

Find the target displacement in a metric coordinate frame, compute desired bearing, compare it with IMU heading and adjust motion. LiDAR ranges can guide obstacle avoidance. No A*, Dijkstra, SLAM or complete standalone navigation implementation is claimed here.

## Run (after building)

```bash
ros2 run waypoint_sensors gps_sub
ros2 run waypoint_sensors lidar_min_dist
```

Provide the expected `/fix`, `/imu_data` and `/ldlidar_node/scan` inputs from compatible sensor drivers. Inspect topic types and QoS. The original LiDAR code does not explicitly reject all out-of-range readings; review it before using it for motion decisions.

## Build

In a sourced ROS 2 terminal (install ROS 2, rosdep and colcon first):

```bash
mkdir -p ~/mini_projects_ws/src
cd ~/mini_projects_ws/src
git clone https://github.com/Pranav-710/gps-waypoint-navigation.git
cd ..
rosdep install --from-paths src --ignore-src -r -y
colcon build --packages-select waypoint_sensors
source install/setup.bash
```

Source the workspace in each terminal. Build and runtime verification of this extracted package are pending. Source copied without algorithm changes from [Project](https://github.com/Pranav-710/Project); original attribution and Apache-2.0 license are retained.
