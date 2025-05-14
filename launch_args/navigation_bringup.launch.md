# `navigation_bringup.launch.py`

**Path**: `src/arcs_cohort_navigation/launch/navigation_bringup.launch.py`

```
Arguments (pass arguments as '<name>:=<value>'):

    'namespace':
        Namespace under which to bring up nodes, topics, etc.
        (default: '')

    'prefix':
        A prefix for the names of joints, links, etc. in the robot model). E.g. 'base_link' will become 'cohort1_base_link' if prefix is set to 'cohort1'.
        (default: '')

    'scan_topic':
        Laser scan topic to be used by navigation.
        (default: 'scan/merged/scan')

    'pointcloud_topic':
        Point cloud topic to be used by navigation.
        (default: 'camera/points/filtered/base')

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
        Use simulation time.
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