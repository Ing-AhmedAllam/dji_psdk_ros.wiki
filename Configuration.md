# Configuration

Runtime behavior is controlled by YAML files in `config/`.

## Main Files

| File | Purpose |
| --- | --- |
| `psdk_env_config.yaml` | USB bulk, UART, SDK version, and retry settings. |
| `psdk_app_info.yaml` | DJI app name, app ID, key, license, developer account, and baud rate. |
| `psdk_core_config.yaml` | Aircraft capabilities, subscriptions, telemetry sources, camera settings, and PSDK rates. |
| `psdk_safety_config.yaml` | Safety limits, geofence, obstacle thresholds, timeouts, and RC override. |
| `psdk_control_config.yaml` | Control gains, velocity/yaw limits, tolerances, and loop rate. |
| `topics.yaml` | Central topic and service map for the stack. |
| `tester_config.yaml` | Scenario/test thresholds. |

## Environment Config

`psdk_env_config.yaml` selects transport and SDK compatibility:

- USB bulk settings under `transport.usb_bulk`.
- UART device and enable flag under `transport.uart`.
- SDK version match behavior under `transport.sdk`.
- Retry count and delay under `transport.attempts`.

## App Info

`psdk_app_info.yaml` must contain valid credentials from the DJI developer
portal before running against hardware.

Do not publish real credentials. If real credentials were committed to a public
history, rotate them.

## Core Config

`psdk_core_config.yaml` defines:

- Aircraft capabilities such as RTK, gimbal, avoidance, VO, ESC feedback, and
  battery count.
- Required, enabled, and disabled telemetry subscriptions.
- Position, velocity, acceleration, and angular velocity sources.
- Live camera and payload camera behavior.
- PSDK to onboard data rates.

## Safety Config

`psdk_safety_config.yaml` controls:

- Maximum altitude, velocity, position command magnitude, and yaw rate.
- Geofence size.
- Takeoff height and obstacle thresholds.
- Joystick and command timeouts.
- RC override behavior.

Treat this file as flight-critical.

## Control Config

`psdk_control_config.yaml` controls waypoint and scenario tracking:

- Position and yaw gains.
- Minimum effective velocity/yaw commands.
- Velocity, acceleration, yaw-rate, and yaw-acceleration limits.
- Position and yaw tolerances.
- Control-loop rate.

## Topic Map

`topics.yaml` is the shared contract between nodes. Prefer changing names there
instead of hardcoding new topic or service strings in source files.
