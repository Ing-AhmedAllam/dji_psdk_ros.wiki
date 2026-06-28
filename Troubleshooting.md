# Troubleshooting

## `PSDK_PLATFORM is not set`

Configure catkin with the vendor platform:

```bash
catkin config --install --cmake-args -DPSDK_PLATFORM=nvidia_jetson
```

or with `catkin_make`:

```bash
catkin_make -DPSDK_PLATFORM=nvidia_jetson
```

## Missing `dji_psdk_vendor`

`dji_psdk_ros` depends on:

- [dji_psdk_vendor](https://github.com/Ing-AhmedAllam/dji_psdk_vendor)

Clone it into the same workspace:

```bash
cd ~/catkin_ws/src
git clone git@github.com:Ing-AhmedAllam/dji_psdk_vendor.git
```

## GStreamer Not Found

Install the GStreamer development packages used by `pkg-config`:

```bash
sudo apt-get update
sudo apt-get install -y \
  libgstreamer1.0-dev \
  libgstreamer-plugins-base1.0-dev
```

## Vendor FFmpeg or USB Dependency Errors

Check the `dji_psdk_vendor` README for its system package list. It documents
FFmpeg/libav, USB, and platform-specific build requirements.

## No Core Telemetry

Check:

- `/psdk/env/status`
- `/psdk/core/status`
- `/psdk/core/subscriptions_status`
- `config/psdk_core_config.yaml`
- PSDK app credentials.
- USB/UART transport settings.
- Aircraft compatibility and firmware state.

## Safety Guard Rejects Commands

Check:

- `/psdk/safety_guard/status`
- `/psdk/safety_guard/events`
- `/psdk/health/status`
- `/psdk/telemetry/control_authority`
- `/psdk/telemetry/flight_state`
- `/psdk/telemetry/avoidance`
- `/psdk/telemetry/position/cartesian`

Common causes:

- No onboard control authority.
- Health status is faulted or stale.
- Command timeout.
- Geofence violation.
- Obstacle too close.
- RC override.
- Missing or stale position/attitude telemetry.

## Position or Direction Looks Rotated

Remember this stack uses:

```text
x = East
y = North
yaw 0 deg = North
```

See [Coordinate Conventions](Coordinate-Conventions).
