# `simulation_bringup.launch.py`

**Path**: `src/arcs_cohort_bringup/launch/simulation_bringup.launch.py`

```
Arguments (pass arguments as '<name>:=<value>'):

    'namespace':
        Namespace under which to bring up nodes, topics, etc.
        (default: '')

    'prefix':
        A prefix for the names of joints, links, etc. in the robot model). E.g. 'base_link' will become 'cohort1_base_link' if prefix is set to 'cohort1'.
        (default: '')

    'world':
        Path to the world file to load
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_gazebo_sim/share/arcs_cohort_gazebo_sim/worlds/test_obstacles_world_1.world')

    'model_file':
        Path to the robot model file
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_gazebo_sim/share/arcs_cohort_gazebo_sim/description/robot.gazebo.xacro')

    'camera_resolution':
        Resolution profile of the simulated Stereolabs Zed camera.Options: "HD2K" (2208x1242), "HD1080" (1920x1080), "HD720" (1280x720) or "VGA" (672x376).
        (default: 'VGA')

    'rviz_config':
        Path to RViz configuration file
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_rviz/share/arcs_cohort_rviz/rviz/cohort_default.rviz')

    'lidar_update_rate':
        Set the update rate of the LiDAR sensor.
        (default: '10')

    'sensor_preprocessor_config':
        Path to sensor preprocessor configuration file
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_sensor_preprocessor/share/arcs_cohort_sensor_preprocessor/config/sensor_preprocessor.yaml')

    'ros2_control_params':
        Path to the params file for ros2_control.
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_gazebo_sim/share/arcs_cohort_gazebo_sim/config/gazebo_ros2_control_params.yaml')

    'scan_topic':
        Laser scan topic to be used by navigation.
        (default: 'scan/merged/scan')

    'pointcloud_topic':
        Point cloud topic to be used by navigation.
        (default: 'camera/points/filtered/base')

    'odom_topic':
        Odometry topic to be used by navigation.
        (default: 'odometry/filtered')

    'local_costmap_plugins':
        YAML-style list of plugins to use in the local costmap.
        (default: '["static_layer", "obstacle_layer", "voxel_layer", "inflation_layer"]')

    'global_costmap_plugins':
        YAML-style list of plugins to use in the global costmap.
        (default: '["static_layer", "obstacle_layer", "stvl_layer", "inflation_layer"]')

    'ekf_params':
        Path to the params file to load for the robot_localization package EKF node.
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_navigation/share/arcs_cohort_navigation/config/ekf_params.yaml')

    'slam_params':
        Path to the params file to load for the slam_toolbox package SLAM node.
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_navigation/share/arcs_cohort_navigation/config/slam_params.yaml')

    'nav2_params':
        Path to the params file to load for the nav2_bringup package Nav2 bringup launcher.
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_navigation/share/arcs_cohort_navigation/config/nav2_mppi_stamped_params.yaml')

    'log_level':
        Set the log level for nodes.
        (default: 'INFO')

    'use_sim_time':
        Use simulation time
        (default: 'true')

    'use_camera':
        If true, include the camera in the robot description.
        (default: 'true')

    'use_lidar':
        If true, include the lidar in the robot description.
        (default: 'false')

    'use_rsp':
        Launch robot_state_publisher.
        (default: 'true')

    'use_jsp':
        Launch joint_state_publisher.
        (default: 'false')

    'use_jsp_gui':
        Launch joint_state_publisher_gui
        (default: 'false')

    'use_rviz':
        Launch RViz
        (default: 'true')

    'use_gazebo_sim':
        Launch Gazebo
        (default: 'true')

    'use_sensor_preprocessor':
        Launch the sensor preprocessor pipeline.
        (default: 'true')

    'use_ros2_control':
        Use ROS2 Control for the robot.
        (default: 'true')

    'use_navigation':
        Launch the navigation stack.
        (default: 'true')

    'use_ekf':
        Launch robot_localization package EKF node.
        (default: 'true')

    'use_slam':
        Launch slam_toolbox package SLAM node.
        (default: 'true')

    'use_nav2':
        Launch nav2_bringup package Nav2 bringup launcher.
        (default: 'true')

    'use_joystick':
        Launch robot teleop with joystick.
        (default: 'false')

    'use_keyboard':
        Launch robot teleop with keyboard.
        (default: 'false')

    'use_clock_bridge':
        Use Gazebo-to-ROS clock bridge
        (default: 'true')

    'use_gazebo':
        Launch Gazebo
        (default: 'true')

    'use_spawner':
        Use spawn entity node to spawn robot model.
        (default: 'true')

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

    'config_file':
        Path to the sensor preprocessor YAML configuration file.
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_sensor_preprocessor/share/arcs_cohort_sensor_preprocessor/config/sensor_preprocessor.yaml')

    'autostart':
        Automatically startup the slamtoolbox. Ignored when use_lifecycle_manager is true.
        (default: 'true')

    'use_lifecycle_manager':
        Enable bond connection during node activation
        (default: 'false')

    'slam_params_file':
        Full path to the ROS2 parameters file to use for the slam_toolbox node
        (default: '/opt/ros/jazzy/share/slam_toolbox/config/mapper_params_online_sync.yaml')

    'params_file':
        Full path to the ROS2 parameters file to use for all launched nodes
        (default: '/opt/ros/jazzy/share/nav2_bringup/params/nav2_params.yaml')

    'use_composition':
        Use composed bringup if True
        (default: 'False')

    'container_name':
        the name of conatiner that nodes will load in if use composition
        (default: 'nav2_container')

    'use_respawn':
        Whether to respawn if a node crashes. Applied when composition is disabled.
        (default: 'False')
```