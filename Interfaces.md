# Interfaces

Topic and service names are configured in `config/topics.yaml`. The names below
are the common defaults.

## Core Telemetry Topics

- `/psdk/core/status`
- `/psdk/core/subscriptions_status`
- `/psdk/runtime/core/heartbeat`
- `/psdk/core/manifest`
- `/psdk/telemetry/rc`
- `/psdk/telemetry/battery/aggregate/state`
- `/psdk/telemetry/control_authority`
- `/psdk/telemetry/flight_state`
- `/psdk/telemetry/display_mode`
- `/psdk/telemetry/home_point`
- `/psdk/telemetry/takeoff_home_point`
- `/psdk/telemetry/altitude`
- `/psdk/telemetry/relative_altitude`
- `/psdk/telemetry/position`
- `/psdk/telemetry/position/vo`
- `/psdk/telemetry/position/cartesian`
- `/psdk/telemetry/velocity`
- `/psdk/telemetry/avoidance`
- `/psdk/telemetry/quaternion`
- `/psdk/telemetry/euler_angles`
- `/psdk/telemetry/angular_velocity`
- `/psdk/telemetry/acceleration`
- `/psdk/telemetry/compass`
- `/psdk/health/flight_anomaly`
- `/psdk/health/hms_info_table`

## Health Topics

- `/psdk/health/status`
- `/psdk/health/fault`
- `/psdk/health/heartbeat`
- `/psdk/health/battery_checks`
- `/psdk/health/flight_checks`
- `/psdk/health/navigation_checks`
- `/psdk/health/sensor_checks`
- `/psdk/health/danger_checks`
- `/psdk/health/motor_checks`
- `/psdk/health/camera_checks`

## Safety Topics

- `/psdk/safety_guard/status`
- `/psdk/safety_guard/faults`
- `/psdk/safety_guard/events`
- `/psdk/safety_guard/joystick/safe`
- `/psdk/safety_guard/emergency_active`
- `/psdk/safety_guard/satellites_safe`
- `/psdk/safety_guard/vo_axes_safe`
- `/psdk/safety_guard/joystick_control_mode`

## Control and Pilot Topics

- `/psdk/control/status`
- `/psdk/control/joystick`
- `/psdk/control/waypoint_reached`
- `/psdk/control/scenario_1_state`
- `/psdk/control/scenario_2_state`
- `/psdk/control/target`
- `/psdk/pilot/waypoint`
- `/psdk/pilot/joystick_control_mode`
- `/psdk/pilot/scenario_1_active`
- `/psdk/pilot/scenario_2_active`
- `/psdk/pilot/scenario_3_active`
- `/psdk/pilot/scenario_4_active`

## Safety Services

- `/psdk/safety_guard/obtain_authority`
- `/psdk/safety_guard/release_authority`
- `/psdk/safety_guard/takeoff`
- `/psdk/safety_guard/land`
- `/psdk/safety_guard/arm`
- `/psdk/safety_guard/disarm`
- `/psdk/safety_guard/reset_faults`
- `/psdk/safety_guard/estop`
- `/psdk/safety_guard/set_joystick_mode`
- `/psdk/safety_guard/set_runtime_origin`
- `/psdk/safety_guard/set_runtime_takeoff_point`

## Flight Manager Services

- `/psdk/flight/obtain_authority`
- `/psdk/flight/release_authority`
- `/psdk/flight/set_rc_lost_action`
- `/psdk/flight/set_home_gps`
- `/psdk/flight/set_home_current`
- `/psdk/flight/set_avoidance_profile`
- `/psdk/flight/set_joystick_mode`
- `/psdk/flight/execute_joystick_action`
- `/psdk/flight/takeoff`
- `/psdk/flight/land`
- `/psdk/flight/go_home`
- `/psdk/flight/emergency_brake`
- `/psdk/flight/emergency_stop_motor`
- `/psdk/flight/turn_on_motors`
- `/psdk/flight/turn_off_motors`

## Important Messages

- `PsdkWaypoint`
- `PsdkJoystickCommand`
- `PsdkJoystickControlMode`
- `PsdkControlAuthority`
- `PsdkFlightState`
- `PsdkAvoidance`
- `PsdkCoreManifest`
- `PsdkHealthStatus`
- `PsdkFlightAnomaly`
- `PsdkCameraInfo`
- `PsdkCameraCapabilities`

## Actions

- `RecordForDuration`
- `CaptureForInterval`
