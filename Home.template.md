# {{ repo_name }} Package Documentation

The `{{ repo_name }}` package provides unified launch files and configuration entrypoints for deploying the CoHORT multi-rover autonomy stack both in simulation and in real-world setups. It orchestrates the initialization of perception, navigation, control, and simulation components across other packages in the stack.

## Launch Files

Below is a list of available launch files in this package:

{% for file in launch_docs %}
- `{{ file.title }}`: [{{ file.name[:-3] }}]({{ file.name[:-3] }})
{% else %}
_No launch files found._
{% endfor %}