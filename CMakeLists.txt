cmake_minimum_required(VERSION 3.10)
project(rm_serial_driver)

## Use C++14
set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

## By adding -Wall and -Werror, the compiler does not ignore warnings anymore,
## enforcing cleaner code.
add_definitions(-Wall -Werror)

## Export compile commands for clangd
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

#######################
## Find dependencies ##
#######################

find_package(ament_cmake_auto REQUIRED)
find_package(rclcpp REQUIRED)
find_package(rclcpp_components REQUIRED)
find_package(serial_driver REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(std_msgs REQUIRED)
find_package(std_srvs REQUIRED)
find_package(tf2 REQUIRED)
find_package(tf2_ros REQUIRED)
find_package(tf2_geometry_msgs REQUIRED)
find_package(visualization_msgs REQUIRED)

# Optional dependencies for full features
find_package(message_filters QUIET)
find_package(auto_aim_interfaces QUIET)
find_package(rm_decision_interfaces QUIET)

set(RM_SERIAL_DRIVER_HAS_AIM 0)
if(message_filters_FOUND AND auto_aim_interfaces_FOUND)
  set(RM_SERIAL_DRIVER_HAS_AIM 1)
endif()

set(RM_SERIAL_DRIVER_HAS_DECISION 0)
if(rm_decision_interfaces_FOUND)
  set(RM_SERIAL_DRIVER_HAS_DECISION 1)
endif()

###########
## Build ##
###########

ament_auto_add_library(${PROJECT_NAME} SHARED
  src/rm_serial_driver.cpp
  src/crc.cpp
)

target_compile_definitions(${PROJECT_NAME} PUBLIC
  RM_SERIAL_DRIVER_HAS_AIM=${RM_SERIAL_DRIVER_HAS_AIM}
  RM_SERIAL_DRIVER_HAS_DECISION=${RM_SERIAL_DRIVER_HAS_DECISION}
)

ament_target_dependencies(${PROJECT_NAME}
  rclcpp
  rclcpp_components
  serial_driver
  geometry_msgs
  std_msgs
  std_srvs
  tf2
  tf2_ros
  tf2_geometry_msgs
  visualization_msgs
)

if(RM_SERIAL_DRIVER_HAS_AIM)
  ament_target_dependencies(${PROJECT_NAME}
    message_filters
    auto_aim_interfaces
  )
endif()

if(RM_SERIAL_DRIVER_HAS_DECISION)
  ament_target_dependencies(${PROJECT_NAME}
    rm_decision_interfaces
  )
endif()

rclcpp_components_register_node(${PROJECT_NAME}
  PLUGIN rm_serial_driver::RMSerialDriver
  EXECUTABLE ${PROJECT_NAME}_node
)

#############
## Testing ##
#############

if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)
  list(APPEND AMENT_LINT_AUTO_EXCLUDE
    ament_cmake_copyright
    ament_cmake_uncrustify
  )
  ament_lint_auto_find_test_dependencies()
endif()

#############
## Install ##
#############

ament_auto_package(
  INSTALL_TO_SHARE
  config
  launch
)
