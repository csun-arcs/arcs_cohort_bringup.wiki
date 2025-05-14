# `view_model.launch.py`

**Path**: `src/arcs_cohort_description/launch/view_model.launch.py`

```
Arguments (pass arguments as '<name>:=<value>'):

    'model_package':
        Package with the robot model file
        (default: 'arcs_cohort_description')

    'model_file':
        Path to URDF/Xacro file within model_package
        (default: 'description/robot.urdf.xacro')

    'prefix':
        A prefix for the names of joints, links, etc. in the robot model). E.g. 'base_link' will become 'cohort1_base_link' if prefix is set to 'cohort1'.
        (default: '')

    'namespace':
        Namespace under which to bring up nodes, topics, etc.
        (default: '')

    'rviz_config':
        Path to the RViz config file
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_rviz/share/arcs_cohort_rviz/rviz/cohort_default.rviz')

    'lidar_update_rate':
        Set the update rate of the LiDAR sensor.
        (default: '30')

    'log_level':
        Set the log level for nodes.
        (default: 'INFO')

    'use_sim_time':
        Use simulation time if true
        (default: 'false')

    'use_jsp':
        If true, launch the joint_state_publisher (CLI)
        (default: 'true')

    'use_jsp_gui':
        If true, launch the joint_state_publisher_gui
        (default: 'false')

    'use_rviz':
        If true, launch RViz
        (default: 'true')

    'use_lidar':
        If true, include the lidar in the robot description
        (default: 'false')
```