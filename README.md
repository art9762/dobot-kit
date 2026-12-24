# ![Dobot Kit — Python control for the DOBOT Magician over USB](https://raw.githubusercontent.com/art9762/dobot-kit/main/.github/readme/cover.svg)

[Installation and examples](https://art9762.github.io/dobot-kit/guide.html) · [Python API](https://art9762.github.io/dobot-kit/api.html) · [Controller behavior](https://art9762.github.io/dobot-kit/behavior.html) · [PyPI](https://pypi.org/project/dobot-usb/0.3.0a4/)

**Dobot Kit** connects Python to the four-axis **DOBOT Magician** over USB. Start by reading the coordinates without moving the arm. Then plan a path, draw a shape, control the suction cup or gripper, or read the color sensor.

Requires **Python 3.11+**. Install **`dobot-usb`** with pip and import **`dobot_usb`** in Python.

## Read the current position

Power on the robot, connect the USB cable and release the port in DobotStudio. Run these commands in your active Python environment.

```sh
python -m pip install --upgrade dobot-usb==0.3.0a4
python -m serial.tools.list_ports
```

Replace `COM3` with the port in the list. On macOS, look for a path like `/dev/cu.…`. On Linux it may be `/dev/ttyUSB…`. The first example only reads the position. Exiting the `with` block releases the port even if an exception occurs.

```python
from dobot_usb import Dobot

with Dobot("COM3") as robot:
    x, y, z, angle = robot.position()
    print(f"X={x:.1f}  Y={y:.1f}  Z={z:.1f} mm, angle={angle:.1f}°")
```

> [!CAUTION]
> Before issuing a motion command, clear the entire path of the arm and choose coordinates suitable for your setup. Calling `home()` starts a controller routine that physically moves the arm.

## Coordinates and motion

Use millimeters for X, Y and Z and degrees for the angle. Call `calibrate()` before relative moves.

- **Absolute target.** `move(x, y, z, angle=None)` preserves the current angle when omitted. To change just one coordinate, use `set_x(x)`, `set_y(y)`, `set_z(z)` or `set_angle(angle)`.
- **Reference point.** `calibrate(position=None)` stores a reference pose in the open Python object. With no argument it reads the current pose. The `origin` property returns the saved pose.
- **Single-axis offset.** `move_x(offset)`, `move_y(offset)`, `move_z(offset)` and `move_angle(offset)` add an offset to the saved origin for one axis. The other coordinates keep their current values.
- **Four-axis offset.** `move_relative(dx=0, dy=0, dz=0, dangle=0)` sets all four coordinates relative to the origin. Axes with a zero offset return to their saved coordinates.

If the saved Z is 50 mm, `move_z(2)` targets 52 mm. Calling it again still targets 52 mm. [Coordinates and calibration](https://art9762.github.io/dobot-kit/api.html#calibrate)

`speed(percent)` sets point-to-point speed and acceleration from 1 to 100 percent. Before its first queued action, the library stops and clears commands left by the previous session. After a move it checks the target against two consecutive controller readings. [Queue and motion confirmation](https://art9762.github.io/dobot-kit/behavior.html#queue)

### Drawing

```text
draw_line(start, end)
draw_rectangle(start, width, height, *, plane="xy")
draw_square(start, side, *, plane="xy")
draw_triangle(start, side, *, plane="xy")
draw_circle(start, radius, *, segments=72, plane="xy")
```

Coordinates are absolute. The arm moves straight to `start` before tracing the outline. For a first trial, choose a clear height above the table and check the full path.

For example, `robot.draw_square(robot.position(), 5, plane="xy")` draws a 5 × 5 mm square from the current pose toward increasing X and Y. The available planes are `"xy"`, `"xz"` and `"yz"`. For circles, `start` lies on the circumference. Your program must lift the pen between shapes. [Geometry and parameters](https://art9762.github.io/dobot-kit/api.html#drawing)

## Suction cup and gripper

`robot.suck(True)` turns suction on. `robot.suck(False)` turns it off. Both calls take a Python `bool`. Attach the suction cup and keep the object supported for this example.

```python
from dobot_usb import Dobot

with Dobot("COM3") as robot:
    robot.suck(True)
    try:
        input("Keep the object supported and press Enter to turn suction off. ")
    finally:
        robot.suck(False)
```

Use `gripper_open()`, `gripper_close()` and `gripper_off()` for the gripper. The last call disables the control output. Verify the grip before lifting. Older programs can keep using `suction_on()` and `suction_off()`. [Tool control](https://art9762.github.io/dobot-kit/api.html#tools)

## Recover from a controller alarm

If an alarm interrupts motion, call `robot.stop()` to stop and clear the queue. Resolve the cause before calling `robot.clear()` on the open connection. This reads the alarm flags after the reset and returns `None` if no flags remain. Any active codes are available through `error.alarms`.

```python
from dobot_usb import Dobot
from dobot_usb.errors import RobotAlarmError

with Dobot("COM3") as robot:
    try:
        robot.clear()
    except RobotAlarmError as error:
        print("Active alarm codes", error.alarms)
        raise
```

Movement requires a new command after the reset. Both `close()` and exiting a `with` block release the USB port. To stop the queue or disable a tool output, call the corresponding method explicitly. [Fault recovery](https://art9762.github.io/dobot-kit/behavior.html#recovery)

## Color sensor

Select the physical port and generation of the Magician sensor. Valid ports are `GP1`, `GP2`, `GP4` and `GP5`. The library supports sensor generations 1 and 2. This example uses a second-generation sensor on GP2.

```python
from dobot_usb import Dobot

with Dobot("COM3") as robot:
    robot.color_sensor(port="GP2", version=2)
    try:
        print(robot.read_color())  # (R, G, B), each channel ranges from 0 to 255
    finally:
        robot.color_sensor(False, port="GP2", version=2)
```

Use `watch_color(handler)` for polling. By default, the handler receives the first reading and each subsequent RGB change. Return `False` from the handler to stop polling. Zero RGB alone cannot tell you whether the sensor is connected.

[Polling options](https://art9762.github.io/dobot-kit/api.html#color) · [Sensor compatibility](https://github.com/art9762/dobot-kit/blob/v0.3.0a4/docs/color-sensor-research.md)

## Examples and verification

The repository and source distribution include `examples/check_robot.py`. Install the library and run the commands from the source root.

**Read and remember the pose** for the lifetime of the program.

```sh
python examples/check_robot.py --port COM3 position
```

**Read ten RGB samples** from the selected sensor.

```sh
python examples/check_robot.py --port COM3 color \
  --sensor-port GP2 --sensor-version 2
```

**Preview a motion test.** The script prints the target and requests the confirmation word `MOVE`. Confirm only after checking clearance. It sets speed and acceleration to 5%, performs the offset and returns to the original position. Both settings remain at 5%.

```sh
python examples/check_robot.py --port COM3 motion \
  --axis z --offset 2
```

### Hardware validation

Release **0.3.0a4** updates the documentation for the **0.3.0a3** API. Automated tests use simulated USB. Commands from 0.3.0a2 were previously tested on a physical Magician with firmware 4.0.3. The `clear()` and `suck()` exchanges were tested separately with a simulator.

[Results and limitations](https://art9762.github.io/dobot-kit/development.html#verification) · [Release history](https://github.com/art9762/dobot-kit/blob/v0.3.0a4/CHANGELOG.md)

## Development

```sh
uv sync --locked
uv run pytest
uv run ruff check .
uv run ruff format --check .
uv run mypy
uv build
```

[Library layout](https://art9762.github.io/dobot-kit/development.html#layout) · [USB protocol](https://art9762.github.io/dobot-kit/protocol.html) · [MIT license](https://github.com/art9762/dobot-kit/blob/v0.3.0a4/LICENSE)
