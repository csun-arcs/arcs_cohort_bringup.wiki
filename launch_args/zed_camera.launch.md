# `zed_camera.launch.py`

**Path**: `src/zed-ros2-wrapper/zed_wrapper/launch/zed_camera.launch.py`

```
Arguments (pass arguments as '<name>:=<value>'):

    'camera_name':
        The name of the camera. It can be different from the camera model and it will be used as node `namespace`.
        (default: 'zed')

    'camera_model':
        [REQUIRED] The model of the camera. Using a wrong camera model can disable camera features. Valid choices are: ['zed', 'zedm', 'zed2', 'zed2i', 'zedx', 'zedxm', 'virtual', 'zedxonegs', 'zedxone4k']

    'container_name':
        The name of the container to be used to load the ZED component. If empty (default) a new container will be created.
        (default: '')

    'namespace':
        The namespace of the node. If empty (default) the camera name is used.
        (default: '')

    'node_name':
        The name of the zed_wrapper node. All the topic will have the same prefix: `/<camera_name>/<node_name>/`. If a namespace is specified, the node name is replaced by the camera name.
        (default: 'zed_node')

    'ros_params_override_path':
        The path to an additional parameters file to override the default values.
        (default: '')

    'ffmpeg_config_path':
        Path to the YAML configuration file for the FFMPEG parameters when using FFMPEG image transport plugin.
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/zed_wrapper/share/zed_wrapper/config/ffmpeg.yaml')

    'serial_number':
        The serial number of the camera to be opened. It is mandatory to use this parameter or camera ID in multi-camera rigs to distinguish between different cameras. Use `ZED_Explorer -a` to retrieve the serial number of all the connected cameras.
        (default: '0')

    'camera_id':
        The ID of the camera to be opened. It is mandatory to use this parameter or serial number in multi-camera rigs to distinguish between different cameras.  Use `ZED_Explorer -a` to retrieve the ID of all the connected cameras.
        (default: '-1')

    'publish_urdf':
        Enable URDF processing and starts Robot State Published to propagate static TF. Valid choices are: ['true', 'false']
        (default: 'true')

    'publish_tf':
        Enable publication of the `odom -> camera_link` TF. Valid choices are: ['true', 'false']
        (default: 'true')

    'publish_map_tf':
        Enable publication of the `map -> odom` TF. Note: Ignored if `publish_tf` is False. Valid choices are: ['true', 'false']
        (default: 'true')

    'publish_imu_tf':
        Enable publication of the IMU TF. Note: Ignored if `publish_tf` is False. Valid choices are: ['true', 'false']
        (default: 'false')

    'xacro_path':
        Path to the camera URDF file as a xacro file.
        (default: '/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/zed_wrapper/share/zed_wrapper/urdf/zed_descr.urdf.xacro')

    'svo_path':
        Path to an input SVO file.
        (default: 'live')

    'publish_svo_clock':
        If set to `true` the node will act as a clock server publishing the SVO timestamp. This is useful for node synchronization
        (default: 'false')

    'enable_gnss':
        Enable GNSS fusion to fix positional tracking pose with GNSS data from messages of type `sensor_msgs::msg::NavSatFix`. The fix topic can be customized in `common_stereo.yaml`. Valid choices are: ['true', 'false']
        (default: 'false')

    'gnss_antenna_offset':
        Position of the GNSS antenna with respect to the mounting point of the ZED camera. Format: [x,y,z]
        (default: '[]')

    'use_sim_time':
        If set to `true` the node will wait for messages on the `/clock` topic to start and will use this information as the timestamp reference. Valid choices are: ['true', 'false']
        (default: 'false')

    'sim_mode':
        Enable simulation mode. Set `sim_address` and `sim_port` to configure the simulator input. Valid choices are: ['true', 'false']
        (default: 'false')

    'sim_address':
        The connection address of the simulation server. See the documentation of the supported simulation plugins for more information.
        (default: '127.0.0.1')

    'sim_port':
        The connection port of the simulation server. See the documentation of the supported simulation plugins for more information.
        (default: '30000')

    'stream_address':
        The connection address of the input streaming server.
        (default: '')

    'stream_port':
        The connection port of the input streaming server.
        (default: '30000')

    'custom_baseline':
        Distance between the center of ZED X One cameras in a custom stereo rig.
        (default: '0.0')
```