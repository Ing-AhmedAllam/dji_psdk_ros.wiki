# dji_psdk_ros Wiki

Welcome to the `dji_psdk_ros` wiki. This package provides a ROS 1 interface
around DJI Payload SDK for telemetry, flight control, safety supervision,
health monitoring, camera/liveview access, and terminal pilot tools.

The package is designed for onboard Linux computers connected to DJI enterprise
aircraft such as the Matrice 350 RTK.

## Start Here

- [Getting Started](Getting-Started) - workspace setup, vendor dependency, and build.
- [Configuration](Configuration) - YAML files and runtime settings.
- [Architecture](Architecture) - node responsibilities and data flow.
- [Safety and Operations](Safety-and-Operations) - safety guard, operator flow, and flight cautions.
- [Interfaces](Interfaces) - major topics, services, messages, and actions.
- [Coordinate Conventions](Coordinate-Conventions) - local cartesian frame and DJI yaw.
- [Troubleshooting](Troubleshooting) - common build and runtime issues.
- [Public Release Checklist](Public-Release-Checklist) - items to sanitize before publishing.

## Required Companion Repository

This package depends on:

- [dji_psdk_vendor](https://github.com/Ing-AhmedAllam/dji_psdk_vendor)

`dji_psdk_vendor` vendors the DJI Payload SDK sources and exports the headers
and static libraries consumed by `dji_psdk_ros`. Both packages must be present
in the same catkin workspace.

## Safety Warning

This software can command a real aircraft. Test conservatively, keep an RC
pilot ready to take over, verify all safety limits before flight, and do not
run autonomous commands until telemetry, health, and safety status are known
good.
