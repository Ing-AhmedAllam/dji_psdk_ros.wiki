# Safety and Operations

This package can command a real drone. Treat all flight operations as
safety-critical.

## Operator Checklist

Before flight:

1. Confirm the aircraft, payload, and onboard computer are physically secure.
2. Confirm RC takeover works.
3. Confirm GPS/RTK/VO source and local origin behavior.
4. Confirm `/psdk/env/status` is OK.
5. Confirm `/psdk/core/status` is OK.
6. Confirm `/psdk/health/status` is READY or acceptable for the test.
7. Confirm `/psdk/safety_guard/status` is OK.
8. Confirm safety limits in `psdk_safety_config.yaml`.
9. Confirm control mode and command source.

## Safety Guard

The safety node gates operator and control commands. It handles:

- Authority request/release.
- Arm/disarm.
- Takeoff/land.
- Emergency stop/brake state.
- Runtime origin and takeoff point services.
- Joystick command timeouts.
- Rate limiting.
- Geofence constraints.
- Obstacle-aware command clamping.
- RC override checks.

## Preferred Command Path

For flight tests, prefer:

```text
pilot/control command
  -> /psdk/control/joystick or /psdk/pilot/waypoint
  -> psdk_safety_node
  -> /psdk/safety_guard/joystick/safe
  -> flight-manager execute joystick service
```

Avoid bypassing the safety guard unless you are debugging a specific lower-level
flight-manager behavior.

## Emergency Behavior

Keep emergency procedures ready:

- RC takeover.
- Safety guard estop service.
- DJI emergency brake/cancel emergency brake.
- Land or go-home where appropriate.

## Conservative Defaults

Tune these first for indoor or constrained environments:

- `max_altitude_m_`
- `max_velocity_mps_`
- `max_position_command_m_`
- `max_z_distance_m_`
- `max_yaw_rate_dps_`
- `geofence_side_m_`
- Obstacle distance thresholds.

## Pilot HUD

Launch:

```bash
roslaunch dji_psdk_ros psdk_pilot.launch
```

Use the HUD to monitor:

- Safety level and recent events.
- Control authority.
- Flight state.
- Local position and attitude.
- Selected control mode.
- Current waypoint target.
- Scenario status.
