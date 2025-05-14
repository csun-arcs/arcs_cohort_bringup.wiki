# `nav2.launch.py`

**Path**: `src/arcs_cohort_navigation/launch/nav2.launch.py`

```
Arguments (pass arguments as '<name>:=<value>'):

    'namespace':
        Top-level namespace
        (default: '')

    'use_sim_time':
        Use simulation (Gazebo) clock if true
        (default: 'false')

    'params_file':
        Full path to the ROS2 parameters file to use for all launched nodes
        (default: '/opt/ros/jazzy/share/nav2_bringup/params/nav2_params.yaml')

    'autostart':
        Automatically startup the nav2 stack
        (default: 'true')

    'use_composition':
        Use composed bringup if True
        (default: 'False')

    'container_name':
        the name of conatiner that nodes will load in if use composition
        (default: 'nav2_container')

    'use_respawn':
        Whether to respawn if a node crashes. Applied when composition is disabled.
        (default: 'False')

    'log_level':
        log level
        (default: 'info')
```