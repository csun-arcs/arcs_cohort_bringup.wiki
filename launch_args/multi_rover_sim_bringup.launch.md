# `multi_rover_sim_bringup.launch.py`

**Path**: `src/arcs_cohort_bringup/launch/multi_rover_sim_bringup.launch.py`

```
Arguments (pass arguments as '<name>:=<value>'):

    'world':
        no description given
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_gazebo_sim/share/arcs_cohort_gazebo_sim/worlds/test_obstacles_world_1.world')

    'model_file':
        no description given
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_gazebo_sim/share/arcs_cohort_gazebo_sim/description/robot.gazebo.xacro')

    'rviz_config':
        no description given
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_rviz/share/arcs_cohort_rviz/rviz/cohort_default.rviz')

    'rover_config':
        no description given
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_bringup/share/arcs_cohort_bringup/config/two_rovers.yaml')

    'sensor_preprocessor_config':
        no description given
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_sensor_preprocessor/share/arcs_cohort_sensor_preprocessor/config/sensor_preprocessor.yaml')

    'camera_resolution':
        ZED resolution: "HD2K", "HD1080", "HD720", or "VGA" (default).
        (default: 'VGA')

    'lidar_update_rate':
        no description given
        (default: '10')

    'ros2_control_params':
        no description given
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_gazebo_sim/share/arcs_cohort_gazebo_sim/config/gazebo_ros2_control_params.yaml')

    'scan_topic':
        no description given
        (default: 'scan/merged/scan')

    'pointcloud_topic':
        no description given
        (default: 'camera/points/filtered/base')

    'local_costmap_plugins':
        no description given
        (default: '["static_layer", "obstacle_layer", "voxel_layer", "inflation_layer"]')

    'global_costmap_plugins':
        no description given
        (default: '["static_layer", "obstacle_layer", "stvl_layer", "inflation_layer"]')

    'ekf_params':
        no description given
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_navigation/share/arcs_cohort_navigation/config/ekf_params.yaml')

    'slam_params':
        no description given
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_navigation/share/arcs_cohort_navigation/config/slam_params.yaml')

    'nav2_params':
        no description given
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_navigation/share/arcs_cohort_navigation/config/nav2_mppi_stamped_params.yaml')

    'log_level':
        no description given
        (default: 'INFO')

    'use_sim_time':
        no description given
        (default: 'true')

    'use_clock_bridge':
        no description given
        (default: 'true')

    'use_camera':
        no description given
        (default: 'true')

    'use_lidar':
        no description given
        (default: 'false')

    'use_rviz':
        no description given
        (default: 'true')

    'use_gazebo_sim':
        no description given
        (default: 'true')

    'use_sensor_preprocessor':
        no description given
        (default: 'true')

    'use_ros2_control':
        no description given
        (default: 'true')

    'use_navigation':
        no description given
        (default: 'true')

    'use_ekf':
        no description given
        (default: 'true')

    'use_slam':
        no description given
        (default: 'true')

    'use_nav2':
        no description given
        (default: 'true')

    'use_joystick':
        no description given
        (default: 'false')

    'use_keyboard':
        no description given
        (default: 'false')

    'gz_args':
        Arguments to be passed to Gazebo Sim
        (default: '')

    'gz_version':
        Gazebo Sim's major version
        (default: '8')

    'ign_args':
        Deprecated: Arguments to be passed to Gazebo Sim
        (default: '')

    'ign_version':
        Deprecated: Gazebo Sim's major version
        (default: '')

    'debugger':
        Run in Debugger
        (default: 'false')

    'debug_env':
        Debug environment variables
        (default: 'false')

    'on_exit_shutdown':
        Shutdown on gz-sim exit
        (default: 'false')
```