# `slam.launch.py`

**Path**: `src/arcs_cohort_navigation/launch/slam.launch.py`

```
Arguments (pass arguments as '<name>:=<value>'):

    'namespace':
        Namespace under which to bring up nodes, topics, etc.
        (default: '')

    'autostart':
        Automatically startup the slamtoolbox. Ignored when use_lifecycle_manager is true.
        (default: 'true')

    'use_lifecycle_manager':
        Enable bond connection during node activation
        (default: 'false')

    'use_sim_time':
        Use simulation/Gazebo clock
        (default: 'true')

    'slam_params_file':
        Full path to the ROS2 parameters file to use for the slam_toolbox node
        (default: '/opt/ros/jazzy/share/slam_toolbox/config/mapper_params_online_sync.yaml')
```