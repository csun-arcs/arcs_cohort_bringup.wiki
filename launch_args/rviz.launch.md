# `rviz.launch.py`

**Path**: `src/arcs_cohort_rviz/launch/rviz.launch.py`

```
Arguments (pass arguments as '<name>:=<value>'):

    'namespace':
        Namespace under which to bring up nodes, topics, etc.
        (default: '')

    'prefix':
        A prefix for the names of joints, links, etc. in the robot model). E.g. 'base_link' will become 'cohort1_base_link' if prefix is set to 'cohort1'.
        (default: '')

    'rviz_config':
        Path to the RViz config file with <NAMESPACE> and <PREFIX> placeholders
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_rviz/share/arcs_cohort_rviz/rviz/cohort_default.rviz')

    'use_sim_time':
        Use simulation time
        (default: 'true')

    'log_level':
        Set the log level for nodes.
        (default: 'INFO')
```