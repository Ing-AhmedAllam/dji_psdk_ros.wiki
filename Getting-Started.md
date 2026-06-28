# Getting Started

## Workspace Layout

`dji_psdk_ros` depends on the companion vendor package:

- [dji_psdk_vendor](https://github.com/Ing-AhmedAllam/dji_psdk_vendor)

Use both packages in the same catkin workspace:

```text
catkin_ws/
`-- src/
    |-- dji_psdk_ros/
    `-- dji_psdk_vendor/
```

## Clone

```bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
git clone git@github.com:Ing-AhmedAllam/dji_psdk_vendor.git
git clone git@github.com:Ing-AhmedAllam/dji_psdk_ros.git
```

If you are publishing `dji_psdk_ros` publicly while keeping private branches
elsewhere, keep the public repo as a second remote and push only `main`.

## Dependencies

Install ROS dependencies from the workspace root:

```bash
cd ~/catkin_ws
rosdep install --from-paths src --ignore-src -r -y
```

`dji_psdk_vendor` also documents system dependencies such as FFmpeg/libav,
`libusb-1.0-0-dev`, and `pkg-config`. Check its README for the exact list.

## Build With catkin build

The vendor package needs `PSDK_PLATFORM`. The currently documented platform is
`nvidia_jetson`.

```bash
cd ~/catkin_ws
catkin config --install \
  --cmake-args \
  -DPSDK_PLATFORM=nvidia_jetson \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
catkin build
source install/setup.bash
```

## Build With catkin_make

```bash
cd ~/catkin_ws
catkin_make -DPSDK_PLATFORM=nvidia_jetson -DCMAKE_BUILD_TYPE=Release
source devel/setup.bash
```

## First Bringup

Start the full stack:

```bash
roslaunch dji_psdk_ros psdk_bringup.launch
```

Start the pilot HUD in another terminal:

```bash
roslaunch dji_psdk_ros psdk_pilot.launch
```

Watch these status topics before commanding the aircraft:

- `/psdk/env/status`
- `/psdk/core/status`
- `/psdk/health/status`
- `/psdk/safety_guard/status`

## Before Real Hardware

1. Replace `config/psdk_app_info.yaml` with your own DJI app credentials.
2. Confirm the aircraft capabilities in `config/psdk_core_config.yaml`.
3. Confirm the PSDK transport settings in `config/psdk_env_config.yaml`.
4. Tune safety limits in `config/psdk_safety_config.yaml`.
5. Use conservative control gains in `config/psdk_control_config.yaml`.
