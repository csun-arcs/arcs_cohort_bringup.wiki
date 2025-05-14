# `sensor_preprocessor_bringup.launch.py`

**Path**: `src/arcs_cohort_sensor_preprocessor/launch/sensor_preprocessor_bringup.launch.py`

```
Arguments (pass arguments as '<name>:=<value>'):

    'namespace':
        Namespace under which to bring up nodes, topics, etc.
        (default: '')

    'prefix':
        A prefix for the names of joints, links, etc. in the robot model). E.g. 'base_link' will become 'cohort1_base_link' if prefix is set to 'cohort1'.
        (default: '')

    'config_file':
        Path to the sensor preprocessor YAML configuration file.
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_sensor_preprocessor/share/arcs_cohort_sensor_preprocessor/config/sensor_preprocessor.yaml')

    'log_level':
        Set the log level for nodes.
        (default: 'INFO')
```