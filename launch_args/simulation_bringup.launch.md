# `simulation_bringup.launch.py`

**Path**: `install/arcs_cohort_bringup/share/arcs_cohort_bringup/launch/simulation_bringup.launch.py`

```
[ERROR] Failed to show args for `/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_bringup/share/arcs_cohort_bringup/launch/simulation_bringup.launch.py`:
Traceback (most recent call last):
  File "/opt/ros/jazzy/lib/python3.12/site-packages/ament_index_python/packages.py", line 60, in get_package_prefix
    content, package_prefix = get_resource('packages', package_name)
                              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/ros/jazzy/lib/python3.12/site-packages/ament_index_python/resources.py", line 92, in get_resource
    raise LookupError(
LookupError: Could not find the resource 'arcs_cohort_gazebo_sim' of type 'packages'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/opt/ros/jazzy/lib/python3.12/site-packages/launch/launch_description_sources/any_launch_file_utilities.py", line 58, in get_launch_description_from_any_launch_file
    return loader(launch_file_path)
           ^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/ros/jazzy/lib/python3.12/site-packages/launch/launch_description_sources/python_launch_file_utilities.py", line 70, in get_launch_description_from_python_launch_file
    return getattr(launch_file_module, 'generate_launch_description')()
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_bringup/share/arcs_cohort_bringup/launch/simulation_bringup.launch.py", line 32, in generate_launch_description
    get_package_share_directory(gazebo_sim_pkg),
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/ros/jazzy/lib/python3.12/site-packages/ament_index_python/packages.py", line 82, in get_package_share_directory
    path = os.path.join(get_package_prefix(package_name), 'share', package_name)
                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/ros/jazzy/lib/python3.12/site-packages/ament_index_python/packages.py", line 62, in get_package_prefix
    raise PackageNotFoundError(
ament_index_python.packages.PackageNotFoundError: "package 'arcs_cohort_gazebo_sim' not found, searching: ['/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_bringup', '/opt/ros/jazzy']"

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "/opt/ros/jazzy/bin/ros2", line 33, in <module>
    sys.exit(load_entry_point('ros2cli==0.32.4', 'console_scripts', 'ros2')())
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/ros/jazzy/lib/python3.12/site-packages/ros2cli/cli.py", line 91, in main
    rc = extension.main(parser=parser, args=args)
         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/ros/jazzy/lib/python3.12/site-packages/ros2launch/command/launch.py", line 170, in main
    return print_arguments_of_launch_file(launch_file_path=path)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/ros/jazzy/lib/python3.12/site-packages/ros2launch/api/api.py", line 123, in print_arguments_of_launch_file
    launch_description = get_launch_description_from_any_launch_file(launch_file_path)
                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/ros/jazzy/lib/python3.12/site-packages/launch/launch_description_sources/any_launch_file_utilities.py", line 61, in get_launch_description_from_any_launch_file
    raise InvalidLaunchFileError(extension, likely_errors=exceptions)
launch.invalid_launch_file_error.InvalidLaunchFileError: Caught multiple exceptions when trying to load file of format [py]:
 - PackageNotFoundError: "package 'arcs_cohort_gazebo_sim' not found, searching: ['/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_bringup', '/opt/ros/jazzy']"
 - InvalidFrontendLaunchFileError: The launch file may have a syntax error, or its format is unknown

```