## Build from Source

In case you want to build mpc_local_planner from source, make sure to install the dependencies first.
You might try to install dependencies using

``rosdep install mpc_local_planner``

The most crucial dependency is the [control_box_rst](https://github.com/rst-tu-dortmund/control_box_rst) package.
It is either available via `sudo apt install ros-DISTRO-mpc-local-planner`
or you need to build and install it from source following [this guide](https://github.com/rst-tu-dortmund/control_box_rst/wiki/Build-ROS-Package).

_The current package version also depends on the teb_local_planner package._

Afterward, clone and compile the mpc_local_planner package as every other ROS package.

## Install from the official Repos

If the mpc_local_planner is already released for your distribution, just invoke

``sudo apt install ros-DISTRO-mpc_local_planner``