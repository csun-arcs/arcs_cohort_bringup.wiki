# `gazebo_sim.launch.py`

**Path**: `src/arcs_cohort_gazebo_sim/launch/gazebo_sim.launch.py`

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

    'lidar_update_rate':
        Set the update rate of the LiDAR sensor.
        (default: '10')

    'ros2_control_params':
        Path to the params file for ros2_control.
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_gazebo_sim/share/arcs_cohort_gazebo_sim/config/gazebo_ros2_control_params.yaml')

    'log_level':
        Set the log level for nodes.
        (default: 'INFO')

    'use_sim_time':
        Use simulation time
        (default: 'true')

    'use_lidar':
        If true, include the lidar in the robot description
        (default: 'false')

    'use_rsp':
        Launch robot_state_publisher
        (default: 'true')

    'use_jsp':
        Launch joint_state_publisher
        (default: 'false')

    'use_jsp_gui':
        Launch joint_state_publisher_gui
        (default: 'false')

    'use_ros2_control':
        Use ROS2 Control for the robot
        (default: 'false')

    'use_joystick':
        Use joystick to control the robot
        (default: 'false')

    'use_keyboard':
        Use keyboard to control the robot
        (default: 'false')

    'use_navigation':
        Set the argument to true if you want to launch twist mux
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

    'on_exit_shutdown':
        Shutdown on gz-sim exit
        (default: 'false')
```