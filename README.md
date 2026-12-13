# GPS waypoint navigation

GPS, heading and LiDAR experiments for mobile robot navigation. This repository contains the sensor-side nodes; the full rover navigation code is in our team workspace.

## Nodes

- [gps_sub.cpp](src/gps_sub.cpp) — reads latitude and longitude from /fix and heading from /imu_data, publishes on /gps_data.
- [lidar_min_dist.cpp](src/lidar_min_dist.cpp) — finds the nearest scan reading and its angle from /ldlidar_node/scan.

The idea behind waypoint navigation is to convert GPS coordinates into a metric frame, calculate the bearing to the target and compare it with the IMU heading. LiDAR helps detect obstacles along the way.

See the [RADO controller in NOIR-26](https://github.com/Pranav-710/NOIR-26/blob/main/src/cpp_pubsub/src/rado_final.cpp) for the team implementation of waypoint guidance and reactive avoidance. There is no global path planner in this standalone package.

## Build and run

With ROS 2, colcon and rosdep installed and sourced:

```bash
mkdir -p ~/mini_projects_ws/src
cd ~/mini_projects_ws/src
git clone https://github.com/Pranav-710/gps-waypoint-navigation.git
cd ..
rosdep install --from-paths src --ignore-src -r -y
colcon build --packages-select waypoint_sensors
source install/setup.bash
```

In separate sourced terminals:

```bash
ros2 run waypoint_sensors gps_sub
ros2 run waypoint_sensors lidar_min_dist
```

Start compatible sensor drivers first. Check topic types, QoS, heading units and LiDAR range limits. The original minimum-distance code needs better invalid-range filtering before it is used to command motors.

Source from [Project](https://github.com/Pranav-710/Project), unchanged. Standalone build/runtime check pending. [Apache-2.0 license](LICENSE).
