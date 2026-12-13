cmake_minimum_required(VERSION 3.12)
project(waypoint_sensors)

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(sensor_msgs REQUIRED)
find_package(std_msgs REQUIRED)

add_executable(gps_sub src/gps_sub.cpp)
ament_target_dependencies(gps_sub rclcpp geometry_msgs sensor_msgs std_msgs)

add_executable(lidar_min_dist src/lidar_min_dist.cpp)
ament_target_dependencies(lidar_min_dist rclcpp geometry_msgs sensor_msgs std_msgs)

install(TARGETS gps_sub lidar_min_dist DESTINATION lib/${PROJECT_NAME})

ament_package()
