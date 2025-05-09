# `simulation_bringup.launch.py`

**Path**: `install/arcs_cohort_bringup/share/arcs_cohort_bringup/launch/simulation_bringup.launch.py`

```
[ERROR] Failed to show args for `/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_bringup/share/arcs_cohort_bringup/launch/simulation_bringup.launch.py`:
Traceback (most recent call last):
  File "/opt/ros/jazzy/lib/python3.12/site-packages/launch/launch_description_sources/any_launch_file_utilities.py", line 58, in get_launch_description_from_any_launch_file
    return loader(launch_file_path)
           ^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/ros/jazzy/lib/python3.12/site-packages/launch/launch_description_sources/python_launch_file_utilities.py", line 64, in get_launch_description_from_python_launch_file
    launch_file_module = load_python_launch_file_as_module(python_launch_file_path)
                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/ros/jazzy/lib/python3.12/site-packages/launch/launch_description_sources/python_launch_file_utilities.py", line 39, in load_python_launch_file_as_module
    loader.exec_module(mod)
  File "<frozen importlib._bootstrap_external>", line 995, in exec_module
  File "<frozen importlib._bootstrap>", line 488, in _call_with_frames_removed
  File "/home/runner/work/arcs_cohort_bringup/arcs_cohort_bringup/ros_ws/install/arcs_cohort_bringup/share/arcs_cohort_bringup/launch/simulation_bringup.launch.py", line 20, in <module>
    from nav2_common.launch import ReplaceString
ModuleNotFoundError: No module named 'nav2_common'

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
 - ModuleNotFoundError: No module named 'nav2_common'
 - InvalidFrontendLaunchFileError: The launch file may have a syntax error, or its format is unknown

```