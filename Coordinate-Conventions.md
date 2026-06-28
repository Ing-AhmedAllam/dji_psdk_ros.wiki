# Coordinate Conventions

## Local Cartesian Frame

The local cartesian position convention is:

```text
x = East
y = North
z = Up / altitude
```

This applies to `/psdk/telemetry/position/cartesian` and waypoint/control
targets that use local cartesian coordinates.

## Yaw Convention

Yaw is kept in DJI/compass convention:

```text
0 deg   = North
90 deg  = East
180 deg = South
270 deg = West
```

This is different from standard ROS ENU yaw, where `0 deg` usually points East
and positive yaw rotates counter-clockwise.

## Body Axis Projection

With `x = East`, `y = North`, and DJI compass yaw, body axes in the ground plane
are:

```text
front = (sin(yaw),  cos(yaw))
right = (cos(yaw), -sin(yaw))
```

Examples:

```text
yaw 0 deg   -> front north -> (0, 1)
yaw 90 deg  -> front east  -> (1, 0)
```

## Roll and Pitch

Roll and pitch are body attitude angles from the DJI quaternion. They are not
swapped when the local horizontal map axes are changed between north/east and
east/north.

## Euler Topic

`/psdk/telemetry/euler_angles` publishes:

```text
vector.x = roll  radians
vector.y = pitch radians
vector.z = yaw   radians
```

The pilot HUD converts these to degrees for display.
