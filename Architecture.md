# Architecture

`dji_psdk_ros` is split into focused ROS nodes. The usual full launch is
`psdk_bringup.launch`, which starts environment, core, health, safety, and
control nodes.

## Node Responsibilities

### `psdk_env_node`

Checks and prepares the PSDK runtime environment and publishes
`/psdk/env/status`.

### `psdk_core_node`

Initializes DJI PSDK, publishes telemetry, exposes core metadata, and provides
direct flight-manager and camera service wrappers.

### `psdk_health_node`

Aggregates environment, core, telemetry, battery, flight, navigation, sensor,
motor, danger, and camera checks into health status topics.

### `psdk_safety_node`

Acts as the command safety gate. It consumes health and telemetry, validates
operator/control commands, applies geofence and obstacle limits, handles
emergency state, and forwards safe commands to flight-manager services.

### `psdk_control_node`

Consumes pilot waypoints and scenario commands, tracks cartesian position and
yaw, and publishes joystick commands to the safety guard.

### `psdk_pilot_hud_node.py`

Terminal HUD for operators. Displays state and exposes key bindings for
authority, arm/disarm, takeoff/land, set origin, set takeoff point, select
control mode, and publish waypoints.

### `psdk_keyboard_node.py`

Keyboard joystick command tool for manual testing and experiments.

## Data Flow

```text
DJI PSDK
  -> psdk_core_node
  -> telemetry topics
  -> psdk_health_node
  -> psdk_safety_node
  -> psdk_control_node / pilot tools
  -> safety-gated joystick or flight services
  -> DJI flight controller
```

## Launch Groups

Most launch files place nodes under the `psdk_core` namespace. The environment
node is placed under `psdk_env`.

## Extension Points

- Add or rename topics in `config/topics.yaml`.
- Add telemetry subscriptions in `config/psdk_core_config.yaml`.
- Add safety checks inside `psdk_safety_node`.
- Add control behavior inside `psdk_control_node`.
- Add operator workflows inside `psdk_pilot_hud_node.py`.
