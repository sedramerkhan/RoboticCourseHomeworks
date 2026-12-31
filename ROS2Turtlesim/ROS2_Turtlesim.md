# ROS 2 Turtlesim Notes

## Contents

**Part 1**

- [Question 1: Starting your first simulation](#question-1-starting-your-first-simulation)
- [Question 2: Exploring ROS 2 nodes](#question-2-exploring-ros-2-nodes)
- [Question 3: Understanding ROS 2 topics](#question-3-understanding-ros-2-topics)
- [Question 4: Understanding ROS 2 interfaces](#question-4-understanding-ros-2-interfaces)
- [Question 5: True or False](#question-5-true-or-false)

**Part 2**

- [Question 6: Moving the turtle without a keyboard](#question-6-moving-the-turtle-without-a-keyboard)
- [Question 7: Investigating live communication](#question-7-investigating-live-communication)
- [Question 8: Exploring and calling services](#question-8-exploring-and-calling-services)
- [Question 9: Managing Multiple Turtles](#question-9-managing-multiple-turtles)
- [Question 10: Reading ROS 2 message interfaces](#question-10-reading-ros-2-message-interfaces)

**Part 3**

- [Question 11: ROS 2 Actions](#question-11-ros-2-actions)
- [Question 12: Topic, Service or Action?](#question-12-topic-service-or-action)
- [Question 13: DDS Discovery and Networking](#question-13-dds-discovery-and-networking)
- [Question 14: Troubleshooting a ROS 2 system](#question-14-troubleshooting-a-ros-2-system)
- [Question 15: Final Practical Challenge (Multi-Robot Mission)](#question-15-final-practical-challenge-multi-robot-mission)

---

# Part 1

## Question 1: Starting your first simulation

You have just opened your Ubuntu computer and want to control a turtle using your keyboard.

### 1.1 Write the command to start the Turtlesim node.

```bash
ros2 run turtlesim turtlesim_node
```

### 1.2 Write the command to start the keyboard control node.

```bash
ros2 run turtlesim turtle_teleop_key
```

### 1.3 Which terminal must be active to control the turtle?

Keyboard terminal should be focused, so the arrow actions are published to the topic cmd_vel, which the turtle subscribes to.

### 1.4 What happens if you close the keyboard control terminal while Turtlesim is still running?

If keyboard terminal is closed then cmd_vel will not receive messages from this publisher, so the keyboard actions will not make the turtle move.

---

## Question 2: Exploring ROS 2 nodes

Assume that Turtlesim and the keyboard controller are running.

### 2.1 Write the command to display all active ROS 2 nodes.

```bash
ros2 node list
```

Output:

```text
/teleop_turtle
/turtlesim
```

### 2.2 Write the command to display detailed information about the Turtlesim node.

```bash
ros2 node info /turtlesim
```

> **Note for me:** why ros2 run uses turtlesim_node while ros2 node info uses /turtlesim
> - `ros2 run turtlesim turtlesim_node` takes a package (turtlesim) and an executable/binary name (turtlesim_node).
> - Inside turtlesim_node's code, ROS 2 names the node /turtlesim by default (unless you override it with `--ros-args -r __node:=my_name`).

### 2.3 Identify one publisher and one subscriber belonging to the Turtlesim node.

The turtlesim node subscribes to `cmd_vel` and publishes to `color_sensor` and `pose`.

Output of `ros2 node info /turtlesim`:

```text
/turtlesim
  Subscribers:
    /parameter_events: rcl_interfaces/msg/ParameterEvent
    /turtle1/cmd_vel: geometry_msgs/msg/Twist
  Publishers:
    /parameter_events: rcl_interfaces/msg/ParameterEvent
    /rosout: rcl_interfaces/msg/Log
    /turtle1/color_sensor: turtlesim/msg/Color
    /turtle1/pose: turtlesim/msg/Pose
  Service Servers:
    /clear: std_srvs/srv/Empty
    /kill: turtlesim/srv/Kill
    /reset: std_srvs/srv/Empty
    /spawn: turtlesim/srv/Spawn
    /turtle1/set_pen: turtlesim/srv/SetPen
    /turtle1/teleport_absolute: turtlesim/srv/TeleportAbsolute
    /turtle1/teleport_relative: turtlesim/srv/TeleportRelative
    /turtlesim/describe_parameters: rcl_interfaces/srv/DescribeParameters
    /turtlesim/get_parameter_types: rcl_interfaces/srv/GetParameterTypes
    /turtlesim/get_parameters: rcl_interfaces/srv/GetParameters
    /turtlesim/get_type_description: type_description_interfaces/srv/GetTypeDescription
    /turtlesim/list_parameters: rcl_interfaces/srv/ListParameters
    /turtlesim/set_parameters: rcl_interfaces/srv/SetParameters
    /turtlesim/set_parameters_atomically: rcl_interfaces/srv/SetParametersAtomically
  Service Clients:

  Action Servers:
    /turtle1/rotate_absolute: turtlesim/action/RotateAbsolute
  Action Clients:
```

### 2.4 Can a single ROS 2 node be a publisher, subscriber, service server and action server simultaneously?

Yes, a node can be all of these. It is not limited to one type of communication.

For example, a velocity decision node could publish the velocity over a topic and subscribe to another topic such as a distance/width checker. Another node can ask it about the current velocity (service server), and it can also give feedback on how the velocity is updated while it works on a goal (action server).

We can also see this in the 2.3 output of the turtlesim node:

- it subscribes to `cmd_vel`
- it publishes to `color_sensor` and `pose`
- it is a service server for `clear`, `kill`, ...
- and an action server for `rotate_absolute`

---

## Question 3: Understanding ROS 2 topics

Write the appropriate command to perform each task.

| Task | Command |
|---|---|
| Display all available topics | `ros2 topic list` |
| Display all topics with their message types | `ros2 topic list -t` |
| Display information about `/turtle1/cmd_vel` | `ros2 topic info /turtle1/cmd_vel` |
| Print messages published on `/turtle1/cmd_vel` | `ros2 topic echo /turtle1/cmd_vel` |
| Measure the frequency of `/turtle1/pose` | `ros2 topic hz /turtle1/pose` |

Output of `ros2 topic info /turtle1/cmd_vel`:

```text
Type: geometry_msgs/msg/Twist
Publisher count: 1
Subscription count: 1
```

Output of `ros2 topic list -t`:

```text
/parameter_events [rcl_interfaces/msg/ParameterEvent]
/rosout [rcl_interfaces/msg/Log]
/turtle1/cmd_vel [geometry_msgs/msg/Twist]
/turtle1/color_sensor [turtlesim/msg/Color]
/turtle1/pose [turtlesim/msg/Pose]
```

---

## Question 4: Understanding ROS 2 interfaces

A robot receives the following message on its velocity topic.

```yaml
linear:
  x: 2.0
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 1.0
```

### 4.1 What is the complete ROS 2 message type?

`geometry_msgs/msg/Twist`

### 4.2 Write the command to display its interface definition.

```bash
ros2 interface show geometry_msgs/msg/Twist
```

Output:

```text
# This expresses velocity in free space broken into its linear and angular parts.

Vector3  linear
	float64 x
	float64 y
	float64 z
Vector3  angular
	float64 x
	float64 y
	float64 z
```

### 4.3 What does linear.x represent?

It is the linear velocity on the x axis (forward).

### 4.4 What does angular.z represent?

It is the angular velocity (rotation) around the z axis.

### 4.5 Describe the expected movement of the turtle if this message is continuously published.

It goes forward while rotating to the left (counterclockwise), so it moves in a circle.

Command used to test it:

```bash
ros2 topic pub -r 10 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 1.0}}"
```

Result in Turtlesim:

![Turtle moving in a circle](images/turtle_circle.png)

---

## Question 5: True or False

Correct the false statements.

| Statement | True / False | Explanation |
|---|---|---|
| A ROS 2 action can provide feedback before completing its goal. | True | The feedback is meant to be sent while reaching the goal. |
| `ros2 topic echo` publishes messages to a topic. | False | `echo` shows what is being published, but it is not a publisher. |
| A ROS 2 topic can have multiple publishers. | True | |
| `ros2 node list` displays all available topics. | False | It displays nodes, not topics. |
| A ROS 2 service supports continuous intermediate feedback as part of a single request. | False | It is an action that does this. |
| Multicast sends data to a group of receivers. | True | |
| Every ROS 2 node must run on the same computer. | False | Nodes can run on different computers on the same network. |
| `ros2 interface show` can display a service definition. | True | An interface can be a service, msg or action. |

---

# Part 2

## Question 6: Moving the turtle without a keyboard

Your keyboard controller is unavailable. You must control the turtle using terminal commands only.

### Move forward

```bash
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 0.0}}"
```

### Move backward

```bash
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: -2.0}, angular: {z: 0.0}}"
```

### Rotate counterclockwise

```bash
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 1.5}}"
```

### Rotate clockwise

```bash
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: -1.5}}"
```

### Move in a circle

```bash
ros2 topic pub --rate 10 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 1.0}}"
```

This one uses `--rate` instead of `--once`, because Turtlesim stops the turtle about 1 second after the last message. With `--once` it only draws a short arc, not a full circle.

### Stop moving

```bash
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
```

### Difference between the publishing options

- `--once` publishes one message and then exits.
- `--rate 5` publishes 5 messages per second until stopped with Ctrl+C.
- `--rate 10` publishes 10 messages per second until stopped with Ctrl+C.

> **Note for me: `--times` and `--rate` are different**
> - `--times 10` is **how many** messages to publish, then it stops.
> - `--rate 5` is **how fast**: 5 messages per second.
> - `--times 10 --rate 5` sends 10 messages in about 2 seconds.

### Command structure

```bash
ros2 topic pub [options] <topic_name> <message_type> "<message_values>"
```

Example:

```bash
ros2 topic pub --times 10 --rate 5 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 1.0}}"
```

| Part | In the example | Meaning |
|---|---|---|
| Options | `--times 10 --rate 5` | how many times and how fast |
| Topic name | `/turtle1/cmd_vel` | where to publish |
| Message type | `geometry_msgs/msg/Twist` | the kind of message (defined in a `.msg` file) |
| Message values | `"{linear: {x: 2.0}, angular: {z: 1.0}}"` | the actual data |

---

## Question 7: Investigating live communication

### 7.1 Print the velocity commands in a separate terminal.

```bash
ros2 topic echo /turtle1/cmd_vel
```

### 7.2 Press the forward arrow key and record the message.

```yaml
linear:
  x: 2.0
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.0
```

### 7.3 Press the left arrow key and record the message.

```yaml
linear:
  x: 0.0
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 2.0
```

### 7.4 Print the turtle's current position in another terminal.

```bash
ros2 topic echo /turtle1/pose --once
```

Output:

```yaml
x: 6.504444599151611
y: 5.544444561004639
theta: 2.0160000324249268
linear_velocity: 0.0
angular_velocity: 0.0
```

> **Note for me: what is `Empty`?**
> To reset the turtle I used:
>
> ```bash
> ros2 service call /reset std_srvs/srv/Empty
> ```
>
> `std_srvs/srv/Empty` is a service type with no data in the request and no data in the response. Calling the service is enough to make it do its job.

### 7.5 Measure the publishing frequency of the pose topic.

```bash
ros2 topic hz /turtle1/pose
```

Output:

```text
average rate: 62.525
	min: 0.015s max: 0.017s std dev: 0.00055s window: 64
average rate: 62.485
	min: 0.015s max: 0.017s std dev: 0.00052s window: 127
average rate: 62.490
	min: 0.015s max: 0.017s std dev: 0.00052s window: 190
```

The frequency is about 62.5 Hz.

### 7.6 Explain why the pose topic continues publishing while the turtle is stationary, but the keyboard velocity topic may remain silent.

`pose` gives the current position, and the turtlesim node publishes it all the time, even when the turtle is stationary. `cmd_vel` gives the velocity command, and the keyboard node publishes to it only when a key is pressed. So when no action is given, `cmd_vel` does not receive anything from a publisher.

---

## Question 8: Exploring and calling services

You want to create a second turtle. Before calling any service, investigate the ROS 2 system using terminal commands.

| Parameter | Value |
|---|---|
| Name | `robot2` |
| X | 3.0 |
| Y | 7.0 |
| Theta | 1.57 |

### 8.1 Display all available services.

```bash
ros2 service list
```

Output:

```text
/clear
/kill
/reset
/spawn
/teleop_turtle/describe_parameters
/teleop_turtle/get_parameter_types
/teleop_turtle/get_parameters
/teleop_turtle/get_type_description
/teleop_turtle/list_parameters
/teleop_turtle/set_parameters
/teleop_turtle/set_parameters_atomically
/turtle1/set_pen
/turtle1/teleport_absolute
/turtle1/teleport_relative
/turtlesim/describe_parameters
/turtlesim/get_parameter_types
/turtlesim/get_parameters
/turtlesim/get_type_description
/turtlesim/list_parameters
/turtlesim/set_parameters
/turtlesim/set_parameters_atomically
```

### 8.2 Display all services with their interface types.

```bash
ros2 service list -t
```

Output:

```text
/clear [std_srvs/srv/Empty]
/kill [turtlesim/srv/Kill]
/reset [std_srvs/srv/Empty]
/spawn [turtlesim/srv/Spawn]
/teleop_turtle/describe_parameters [rcl_interfaces/srv/DescribeParameters]
/teleop_turtle/get_parameter_types [rcl_interfaces/srv/GetParameterTypes]
/teleop_turtle/get_parameters [rcl_interfaces/srv/GetParameters]
/teleop_turtle/get_type_description [type_description_interfaces/srv/GetTypeDescription]
/teleop_turtle/list_parameters [rcl_interfaces/srv/ListParameters]
/teleop_turtle/set_parameters [rcl_interfaces/srv/SetParameters]
/teleop_turtle/set_parameters_atomically [rcl_interfaces/srv/SetParametersAtomically]
/turtle1/set_pen [turtlesim/srv/SetPen]
/turtle1/teleport_absolute [turtlesim/srv/TeleportAbsolute]
/turtle1/teleport_relative [turtlesim/srv/TeleportRelative]
/turtlesim/describe_parameters [rcl_interfaces/srv/DescribeParameters]
/turtlesim/get_parameter_types [rcl_interfaces/srv/GetParameterTypes]
/turtlesim/get_parameters [rcl_interfaces/srv/GetParameters]
/turtlesim/get_type_description [type_description_interfaces/srv/GetTypeDescription]
/turtlesim/list_parameters [rcl_interfaces/srv/ListParameters]
/turtlesim/set_parameters [rcl_interfaces/srv/SetParameters]
/turtlesim/set_parameters_atomically [rcl_interfaces/srv/SetParametersAtomically]
```

### 8.3 Find the interface type of /spawn.

```bash
ros2 service type /spawn
```

The type is `turtlesim/srv/Spawn`.

It can also be checked in the 8.2 output, since `/spawn` is the 4th service in the list: `/spawn [turtlesim/srv/Spawn]`.

### 8.4 Display detailed information about /spawn.

```bash
ros2 service info /spawn
```

Output:

```text
Type: turtlesim/srv/Spawn
Clients count: 0
Services count: 1

```
### 8.5 Display its request and response structure.

```bash
ros2 interface show turtlesim/srv/Spawn
```

Output:

```text
float32 x
float32 y
float32 theta
string name # Optional.  A unique name will be created and returned if this is empty
---
string name
```

### 8.6 Explain the meaning of the `---` separator in a service interface.

The `---` separator divides a service interface into its **request** (above `---`, sent by the client) and its **response** (below `---`, returned by the server as the output). For `/spawn`, the client sends `x`, `y`, `theta`, and an optional `name`, and the server returns the spawned turtle's `name`.

### 8.7 Call the service to create `robot2`.

```bash
ros2 service call /spawn turtlesim/srv/Spawn "{x: 3.0, y: 7.0, theta: 1.57, name: 'robot2'}"
```

**Controlling the spawned turtle (`robot2`)**

- `robot2` is **not a separate node**. It is a second turtle inside the existing `/turtlesim` node, and its name is used as a prefix (namespace) for its topics, services and action.
- To control it with the keyboard, remap the teleop velocity topic from `turtle1/cmd_vel` to `robot2/cmd_vel`:

```bash
ros2 run turtlesim turtle_teleop_key --ros-args --remap turtle1/cmd_vel:=robot2/cmd_vel
```

---

## Question 9: Managing Multiple Turtles

```text
  Y
 11 ┌───────────────────────────┐
    │                           │
  7 │       ▲ robot2            │
    │                           │
  5 │             ► turtle1     │
    │                           │
    │                           │
  0 └───────────────────────────┘ X
    0       3     5            11
```

### 9.1 New Topics After Spawning `robot2`

```bash
ros2 topic list | grep robot2
```

- `/robot2/cmd_vel`
- `/robot2/color_sensor`
- `/robot2/pose`

### 9.2 Move `robot2` Forward Without Moving `turtle1`

```bash
ros2 topic pub --once /robot2/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"
```

Keyboard teleop alternative (keep that terminal focused and press the up arrow):

```bash
ros2 run turtlesim turtle_teleop_key --ros-args --remap turtle1/cmd_vel:=robot2/cmd_vel
```

### 9.3 Print Current Position of `robot2`

```bash
ros2 topic echo /robot2/pose --once
```

- Note: `--once` can be placed before or after the topic name (`ros2 topic echo --once /robot2/pose` or `ros2 topic echo /robot2/pose --once`).

### 9.4 Remove `turtle1` Using a Service

```bash
ros2 service call /kill turtlesim/srv/Kill "{name: 'turtle1'}"
```

### 9.5 Clear Background Trails Without Removing `robot2`

```bash
ros2 service call /clear std_srvs/srv/Empty "{}"
```

- Removes the drawn trails left while turtles move, without deleting `robot2`.

### 9.6 Reset the Entire Simulation

```bash
ros2 service call /reset std_srvs/srv/Empty "{}"
```

- Restores `turtle1` to the default state, clears trails, and removes spawned turtles like `robot2`.

### 9.7 Difference Between `/kill`, `/clear`, and `/reset`

- `/kill`: Deletes one named turtle and leaves the rest of the scene intact.
- `/clear`: Wipes the movement trails on the canvas and keeps existing turtles where they are.
- `/reset`: Returns the whole simulation to its initial state (clears trails, removes extra turtles, brings back `turtle1`).

---

## Question 10: Reading ROS 2 message interfaces

You are working with a robot equipped with a camera, LiDAR and IMU. Complete the following table using ROS 2 interface commands.

| Interface | Purpose | Main fields |
| --- | --- | --- |
| std_msgs/msg/String | Carries plain text messages | data (string) |
| std_msgs/msg/Float32 | Carries a single 32-bit floating-point value | data (float32) |
| geometry_msgs/msg/Twist | Carries linear and angular velocity commands | linear (Vector3: x, y, z), angular (Vector3: x, y, z) |
| geometry_msgs/msg/Point | Represents a 3D point in space | x (float64), y (float64), z (float64) |
| sensor_msgs/msg/LaserScan | Represents 2D planar LiDAR range measurements | header, angle_min, angle_max, angle_increment, range_min, range_max, ranges, intensities |
| sensor_msgs/msg/Imu | IMU sensor readings (orientation, angular velocity, linear acceleration) | header, orientation (x, y, z, w), orientation_covariance, angular_velocity (x, y, z), angular_velocity_covariance, linear_acceleration (x, y, z), linear_acceleration_covariance |
| sensor_msgs/msg/Image | Uncompressed 2D camera frame | header, height, width, encoding, is_bigendian, step, data |

**`sensor_msgs/msg/Imu` Interface**

```text
# This is a message to hold data from an IMU (Inertial Measurement Unit)
#
# Accelerations should be in m/s^2 (not in g's), and rotational velocity should be in rad/sec
#
# If the covariance of the measurement is known, it should be filled in (if all you know is the
# variance of each measurement, e.g. from the datasheet, just put those along the diagonal)
# A covariance matrix of all zeros will be interpreted as "covariance unknown", and to use the
# data a covariance will have to be assumed or gotten from some other source
#
# If you have no estimate for one of the data elements (e.g. your IMU doesn't produce an
# orientation estimate), please set element 0 of the associated covariance matrix to -1
# If you are interpreting this message, please check for a value of -1 in the first element of each
# covariance matrix, and disregard the associated estimate.

std_msgs/Header header
	builtin_interfaces/Time stamp
		int32 sec
		uint32 nanosec
	string frame_id

geometry_msgs/Quaternion orientation
	float64 x 0
	float64 y 0
	float64 z 0
	float64 w 1
float64[9] orientation_covariance # Row major about x, y, z axes

geometry_msgs/Vector3 angular_velocity
	float64 x
	float64 y
	float64 z
float64[9] angular_velocity_covariance # Row major about x, y, z axes

geometry_msgs/Vector3 linear_acceleration
	float64 x
	float64 y
	float64 z
float64[9] linear_acceleration_covariance # Row major x, y z
```

### 10.1 Which command displays all available ROS 2 interfaces?

- `ros2 interface list`

### 10.2 Which field contains distance measurements in `LaserScan`?

- `ranges` (an array of `float32` distances in meters; ignore or filter out any reading below `range_min` or above `range_max` because it is outside the sensor's valid detection range: too close, or too far / no return)

```text
# Single scan from a planar laser range-finder
#
# If you have another ranging device with different behavior (e.g. a sonar
# array), please find or create a different message, since applications
# will make fairly laser-specific assumptions about this data

std_msgs/Header header # timestamp in the header is the acquisition time of
	builtin_interfaces/Time stamp
		int32 sec
		uint32 nanosec
	string frame_id
                             # the first ray in the scan.
                             #
                             # in frame frame_id, angles are measured around
                             # the positive Z axis (counterclockwise, if Z is up)
                             # with zero angle being forward along the x axis

float32 angle_min            # start angle of the scan [rad]
float32 angle_max            # end angle of the scan [rad]
float32 angle_increment      # angular distance between measurements [rad]

float32 time_increment       # time between measurements [seconds] - if your scanner
                             # is moving, this will be used in interpolating position
                             # of 3d points
float32 scan_time            # time between scans [seconds]

float32 range_min            # minimum range value [m]
float32 range_max            # maximum range value [m]

float32[] ranges             # range data [m]
                             # (Note: values < range_min or > range_max should be discarded)
float32[] intensities        # intensity data [device-specific units].  If your
                             # device does not provide intensities, please leave
                             # the array empty.
```

### 10.3 Which field contains angular velocity in `Imu`?

- `angular_velocity` (type `geometry_msgs/Vector3`, with `x`, `y`, and `z` in `rad/sec`, meaning radians per second, the rotation speed around each axis, where 2π rad = 360°)

### 10.4 What is the difference between `float32` and `float32[]`?

- `float32` is a single 32-bit floating-point number.
- `float32[]` is a dynamic list/array of `float32` values (length can vary per message).

### 10.5 Why does ROS 2 provide different message packages instead of using a single message type for everything?

- **Lighter builds & fewer dependencies:** You only pull and compile what your node actually needs (e.g., a simple velocity node doesn't depend on heavy camera/image definitions).
- **Easier reuse across robots & projects:** You can reuse standard packages like `geometry_msgs` or `sensor_msgs` as-is in other robots or simulations without dragging around unrelated fields.
- **Clearer organization & safer debugging:** The package name immediately tells you which domain owns a message, making it easier to debug mismatches and update one part of your robot without affecting the rest.

---

# Part 3

## Question 11: ROS 2 Actions

A turtle must rotate until it reaches a specific orientation. During the rotation, you want to monitor its progress and have the ability to cancel the operation.

```text
┌────────────────┐                  ┌────────────────┐
│                │ ──── Goal ─────► │                │
│                │                  │                │
│ Action Client  │ ◄── Feedback ─── │ Action Server  │
│                │                  │                │
│                │ ◄─── Result ──── │                │
└────────────────┘                  └────────────────┘
```

### 11.1 Why is an action suitable for this task?

- It is a long-running goal-based task where you need **continuous progress updates (feedback)** while rotating, **a final outcome (result)** when finished, and **cancellation support** if the orientation must be aborted mid-rotation.

### 11.2 List all available actions

```bash
ros2 action list
```

### 11.3 Display all actions with their interface types

```bash
ros2 action list -t
```

Output:

```text
/turtle1/rotate_absolute [turtlesim/action/RotateAbsolute]
```

### 11.4 Display detailed information about `/turtle1/rotate_absolute`

```bash
ros2 action info /turtle1/rotate_absolute
```

Output:

```text
Action: /turtle1/rotate_absolute
Action clients: 1
    /teleop_turtle
Action servers: 1
    /turtlesim
```

### 11.5 Display its complete interface definition

```bash
ros2 interface show turtlesim/action/RotateAbsolute
```

Output:

```text
# The desired heading in radians
float32 theta
---
# The angular displacement in radians to the starting position
float32 delta
---
# The remaining rotation in radians
float32 remaining
```

- Note: `ros2 action info` only shows active clients and servers, not the `.action` fields. Use `ros2 interface show` to inspect the full definition, where `---` separates **Goal**, **Result**, and **Feedback**.

### 11.6 Identify the goal, result, and feedback fields

- **Goal** (before first `---`): `theta` (`float32`), target heading in radians.
- **Result** (between `---` and `---`): `delta` (`float32`), angular displacement in radians relative to the starting position once finished.
- **Feedback** (after second `---`): `remaining` (`float32`), remaining rotation in radians while the action is executing.

### 11.7 Send a goal to rotate to 3.14 radians while displaying feedback

```bash
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 3.14}" --feedback
```

### 11.8 Difference between feedback and result

- **Feedback:** Sent repeatedly **while** the action is running to track ongoing progress. The goal can still be canceled at this stage.
- **Result:** Sent **once at the end** when the action finishes (succeeded, canceled, or aborted) with the final outcome data.

---

## Question 12: Topic, Service or Action?

You are designing a warehouse delivery robot. Choose the most suitable ROS 2 communication mechanism for each situation and justify your choice.

| Situation | Mechanism | Reason |
| --- | --- | --- |
| Streaming camera images at 30 FPS | Topic | Continuous data stream |
| Requesting the current battery percentage once | Service | One-time request |
| Navigating to a destination 100 meters away with progress updates | Action | Progress updates needed |
| Continuously publishing IMU measurements | Topic | Continuous publishing |
| Resetting the robot's configuration | Service | One-time reset request |
| Moving a robotic arm while monitoring progress | Action | Progress monitoring needed |
| Publishing velocity commands continuously | Topic | Continuous publishing |
| Creating a new turtle in Turtlesim | Service | One-time create request |
| Rotating a turtle to a target orientation with cancellation support | Action | Cancellation support needed for the process |
| Continuously monitoring the robot's position | Topic | Continuous monitoring (no goal to execute or cancel) |

### Can you implement a long-running operation using a service? Limitations vs. an action?

- **Yes:** You can trigger a task and poll a status/progress service periodically, though it is a workaround rather than a clean fit.
- **Limitations compared with an action:**
  - **Polling overhead:** Repeatedly sending requests in a short window adds unnecessary communication/CPU load on the robot.
  - **No real cancellation:** Stopping your polling loop only stops reading updates. It does **not** cancel the running task on the server unless you add a separate cancel service/mechanism.
  - **No built-in feedback stream or lifecycle:** You lack native progress callbacks, goal tracking, preemption, and standardized completion/abort states.

---

## Question 13: DDS Discovery and Networking

Consider two computers connected to the same local network. Both are running ROS 2 with DDS-based middleware.

```text
          Computer A                  Computer B
       192.168.1.10                 192.168.1.20

    ┌─────────────────┐          ┌─────────────────┐
    │ Camera Node     │          │ Processing Node │
    │                 │          │                 │
    │   Publisher     │          │   Subscriber    │
    └────────┬────────┘          └────────┬────────┘
             │                            │
             └──────────┐      ┌──────────┘
                        │      │
                   ┌────┴──────┴────┐
                   │ Network Switch │
                   └────────────────┘
```

Both nodes use the topic `/camera/image_raw` and a compatible message type.

### 13.1 How can the two nodes discover each other without manually entering their IP addresses?

By the DDS discovery feature, since both nodes are on the same network. Each node announces itself, so there is no central server and no need to enter the IP addresses.

### 13.2 What is the role of multicast during DDS discovery?

It makes the nodes know each other. A node announces "I am here" to the multicast group, so the other nodes can see it and connect to it, even though their addresses are not known yet.

### 13.3 What is the difference between unicast, multicast and broadcast?

- **Unicast:** one to one, sent to one receiver only.
- **Multicast:** one to many, sent to the group of receivers that joined it.
- **Broadcast:** sent to every device on the local network, without caring who the receiver is (wider than multicast).

### 13.4 Does DDS always use multicast to transfer actual topic messages? Explain.

No. Multicast is mainly used for discovery (to say that the node is here). After the nodes are connected, the data is normally sent by unicast to the nodes subscribed to the topic, because their addresses are already known. Multicast can be used for data too, but it usually has to be configured.

### 13.5 What could happen if the network blocks multicast traffic during default multicast-based discovery?

The two nodes will not see each other, because the announcement does not arrive. Both nodes keep running and no error is shown, but the subscriber does not receive the images.

### 13.6 What happens if the two computers use different `ROS_DOMAIN_ID` values under normal DDS discovery?

They will not see each other. Discovery works only between nodes with the same `ROS_DOMAIN_ID`, because each ID uses different network ports. So the announcement is sent, but the other computer is listening on another port.

### 13.7 Can communication still be configured if multicast is unavailable? Explain conceptually.

Yes, by manually adding the IP address of the other computer in the ROS 2/DDS settings (static peers). Then the nodes can find each other without multicast.

---

## Question 14: Troubleshooting a ROS 2 system

A student starts Turtlesim and attempts to move the turtle using the following command.

```bash
ros2 topic pub --rate 10 /turtle/cmd_vel geometry_msgs/msg/Twist \
"{linear: {x: 2.0}, angular: {z: 1.0}}"
```

The terminal continuously displays publishing messages, but the turtle does not move.

The student investigates the system and obtains the following output.

```text
$ ros2 topic list

/parameter_events
/rosout
/turtle/cmd_vel
/turtle1/cmd_vel
/turtle1/color_sensor
/turtle1/pose
```

```text
$ ros2 topic info /turtle/cmd_vel

Type: geometry_msgs/msg/Twist
Publisher count: 1
Subscription count: 0
```

```text
$ ros2 topic info /turtle1/cmd_vel

Type: geometry_msgs/msg/Twist
Publisher count: 0
Subscription count: 1
```

### 14.1 Identify the problem.

No turtle is subscribed to the `cmd_vel` topic that the student is publishing to. The student wrote `/turtle/cmd_vel`, but Turtlesim is subscribed to `/turtle1/cmd_vel` (the `1` is missing).

### 14.2 Why does ROS 2 allow the publisher to publish messages without reporting an error?

There is no issue with publishing to a topic that no node is subscribed to, or the other way around. Publishers and subscribers are independent, so having zero subscribers is not an error.

### 14.3 Why was a new topic created?

Because of the typo in the topic name. ROS 2 creates a topic when a node uses its name, and it does not know that `/turtle/cmd_vel` is a mistake, so it treats it as a new topic. It is not related to creating a turtle before.

### 14.4 Write the corrected publishing command.

```bash
ros2 topic pub --rate 10 /turtle1/cmd_vel geometry_msgs/msg/Twist \
"{linear: {x: 2.0}, angular: {z: 1.0}}"
```

### 14.5 Which command would you use to verify that messages are being received on the correct topic by a terminal subscriber?

```bash
ros2 topic echo /turtle1/cmd_vel
```

### 14.6 Which command would you use to identify the names of the publishing and subscribing nodes?

```bash
ros2 topic info /turtle1/cmd_vel --verbose
```

### 14.7 What would happen to the subscription count if you opened another terminal and executed `ros2 topic echo` on the correct topic?

It increases from 1 to 2. `echo` does not publish, it shows what is published over the topic, so it is a subscriber. The two subscribers are Turtlesim and `echo`.

---

## Question 15: Final Practical Challenge (Multi-Robot Mission)

You are responsible for controlling three autonomous turtles in the same simulation environment.
Your objective is to create, control, monitor and manage all three turtles using ROS 2 terminal commands only.

### Mission 1: Initialize the environment

Start Turtlesim and create the following configuration.

| Turtle | X | Y | Theta |
| --- | --- | --- | --- |
| turtle1 | Default | Default | Default |
| robot2 | 2.0 | 8.0 | 0.0 |
| robot3 | 8.0 | 2.0 | 1.57 |

#### Commands

1. Start Turtlesim (`turtle1` is spawned automatically at the default center pose):

```bash
ros2 run turtlesim turtlesim_node
```

2. Spawn `robot2`:

```bash
ros2 service call /spawn turtlesim/srv/Spawn "{x: 2.0, y: 8.0, theta: 0.0, name: 'robot2'}"
```

3. Spawn `robot3`:

```bash
ros2 service call /spawn turtlesim/srv/Spawn "{x: 8.0, y: 2.0, theta: 1.57, name: 'robot3'}"
```

4. Verify all three turtles exist (optional check):

```bash
ros2 topic list
```

Result:

![turtle1, robot2 and robot3 at their starting positions](images/mission1_three_turtles.png)

### Mission 2: Explore the system

#### 1. List all running nodes

```bash
ros2 node list
```

Output:

```text
/turtlesim
```

#### 2. List all topics (and their message types)

```bash
ros2 topic list -t
```

```text
parameter_events [rcl_interfaces/msg/ParameterEvent]
/robot2/cmd_vel [geometry_msgs/msg/Twist]
/robot2/color_sensor [turtlesim/msg/Color]
/robot2/pose [turtlesim/msg/Pose]
/robot3/cmd_vel [geometry_msgs/msg/Twist]
/robot3/color_sensor [turtlesim/msg/Color]
/robot3/pose [turtlesim/msg/Pose]
/rosout [rcl_interfaces/msg/Log]
/turtle1/cmd_vel [geometry_msgs/msg/Twist]
/turtle1/color_sensor [turtlesim/msg/Color]
/turtle1/pose [turtlesim/msg/Pose]
```

#### 3. List all available services

```bash
ros2 service list
```

Output:

```text
/clear
/kill
/reset
/robot2/set_pen
/robot2/teleport_absolute
/robot2/teleport_relative
/robot3/set_pen
/robot3/teleport_absolute
/robot3/teleport_relative
/spawn
/turtle1/set_pen
/turtle1/teleport_absolute
/turtle1/teleport_relative
/turtlesim/describe_parameters
/turtlesim/get_parameter_types
/turtlesim/get_parameters
/turtlesim/get_type_description
/turtlesim/list_parameters
/turtlesim/set_parameters
/turtlesim/set_parameters_atomically
```

#### 4. List all available actions

```bash
ros2 action list
```

Output:

```text
/robot2/rotate_absolute
/robot3/rotate_absolute
/turtle1/rotate_absolute
```

#### 5. Does spawning two additional turtles create two additional ROS 2 nodes?

- **No.** `ros2 node list` still shows only `/turtlesim`. Spawning `robot2` and `robot3` adds **name prefixes (namespaces)** (`/robot2/...` and `/robot3/...`) to the topics, services, and actions exposed by that single `/turtlesim` node rather than launching new nodes.

> **Note for me: does spawning create new topics?**
> Yes. Each new turtle gets its own topics, services and action, for example `/robot2/cmd_vel`, `/robot2/set_pen` and `/robot2/rotate_absolute`. All of them are inside the same `/turtlesim` node, so there is no new node.

### Mission 3: Control the robots

| Turtle | Required movement | Control method |
| --- | --- | --- |
| turtle1 | Manual movement | Keyboard |
| robot2 | Continuous circular movement | Topic publishing |
| robot3 | Rotate to an absolute orientation of 3.14 radians | Action |

Run each command in its own terminal so all three turtles execute simultaneously:

#### 1. `turtle1`: Manual movement (Keyboard)

```bash
ros2 run turtlesim turtle_teleop_key
```

#### 2. `robot2`: Continuous circular movement (Topic publishing)

```bash
ros2 topic pub /robot2/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.0}}"
```

#### 3. `robot3`: Rotate to 3.14 radians (Action)

```bash
ros2 action send_goal /robot3/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 3.14}" --feedback
```

Result:

![Trails of turtle1 and robot2, and robot3 after rotating](images/mission3_movements.png)

We can see from the screenshot:

- `turtle1`: Manual movement verified (short straight trail from center).
- `robot2`: Continuous circular movement verified (it starts at `(2.0, 8.0)`, touches the top wall, and the wall shifts its path, which is why there are two overlapping circles).
- `robot3`: Action rotation verified (it stays at `(8.0, 2.0)` and now faces left).

### Mission 4: Monitor the robots

#### 1. Print the position of `robot2`

```bash
ros2 topic echo /robot2/pose --once
```

Output:

```text
x: 0.4857281446456909
y: 10.395390510559082
theta: -2.290670871734619
linear_velocity: 2.0
angular_velocity: 1.0
```

> **Note for me: is `echo` a subscriber to `pose` here?**
> Yes. `ros2 topic echo` subscribes to `/robot2/pose` to receive the messages and print them.

#### 2. Measure the publishing frequency of its pose topic

```bash
ros2 topic hz /robot2/pose
```

Output:

```text
average rate: 62.511
	min: 0.015s max: 0.017s std dev: 0.00047s window: 64
```

> **Note for me:** `ros2 topic hz` is a subscriber too, because it must receive the messages to count them.

#### 3. Display the velocity commands sent to `turtle1`

```bash
ros2 topic echo /turtle1/cmd_vel
```

#### 4. Monitor the action feedback of `robot3`

```bash
ros2 action send_goal /robot3/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 3.14}" --feedback
```

Output:

```text
Waiting for an action server to become available...
Sending goal:
     theta: 3.14

Goal accepted with ID: eea7cb0e0f7041d9ae9cdda99d7c5a48

Feedback:
    remaining: 0.018000125885009766

Result:
    delta: 0.0

Goal finished with status: SUCCEEDED
```

#### 5. Identify the publisher and subscriber of `robot2`'s velocity topic

```bash
ros2 topic info /robot2/cmd_vel --verbose
```

Output:

```text
Type: geometry_msgs/msg/Twist

Publisher count: 1

Node name: _ros2cli_20037
Node namespace: /
Topic type: geometry_msgs/msg/Twist
Topic type hash: RIHS01_9c45bf16fe0983d80e3cfe750d6835843d265a9a6c46bd2e609fcddde6fb8d2a
Endpoint type: PUBLISHER
GID: 01.0f.1d.8b.45.4e.19.9a.00.00.00.00.00.00.07.03
QoS profile:
  Reliability: RELIABLE
  History (Depth): UNKNOWN
  Durability: VOLATILE
  Lifespan: Infinite
  Deadline: Infinite
  Liveliness: AUTOMATIC
  Liveliness lease duration: Infinite

Subscription count: 1

Node name: turtlesim
Node namespace: /
Topic type: geometry_msgs/msg/Twist
Topic type hash: RIHS01_9c45bf16fe0983d80e3cfe750d6835843d265a9a6c46bd2e609fcddde6fb8d2a
Endpoint type: SUBSCRIPTION
GID: 01.0f.1d.8b.8c.4a.8c.ff.00.00.00.00.00.00.2e.04
QoS profile:
  Reliability: RELIABLE
  History (Depth): UNKNOWN
  Durability: VOLATILE
  Lifespan: Infinite
  Deadline: Infinite
  Liveliness: AUTOMATIC
  Liveliness lease duration: Infinite
```

- **Publisher:** `_ros2cli_20037` (the `ros2 topic pub` CLI node)
- **Subscriber:** `turtlesim`
- **Note on `--verbose`:** Without `--verbose`, `ros2 topic info` only prints the type and publisher/subscription counts, not node names or QoS profiles.

### Mission 5: Recover and clean up

#### 1. Stop the continuous movement of `robot2`

Press `Ctrl+C` in the terminal running `ros2 topic pub`.

#### 2. Remove `robot3` without affecting the other turtles

```bash
ros2 service call /kill turtlesim/srv/Kill "{name: 'robot3'}"
```

#### 3. Clear all drawing trails

```bash
ros2 service call /clear std_srvs/srv/Empty "{}"
```

#### 4. Reset the simulation

```bash
ros2 service call /reset std_srvs/srv/Empty "{}"
```

### Mission 6: Explain the architecture

#### 1. ROS 2 communication diagram (before cleanup)

![ROS 2 communication diagram](images/mission6_architecture.png)


| Name | Type | From | To |
|---|---|---|---|
| `/turtle1/cmd_vel` | Topic | `/teleop_turtle` (publisher) | `/turtlesim` (subscriber) |
| `/robot2/cmd_vel` | Topic | `ros2 topic pub` (publisher) | `/turtlesim` (subscriber) |
| `/robot2/pose` | Topic | `/turtlesim` (publisher) | `ros2 topic echo` (subscriber) |
| `/spawn` | Service | `ros2 service call` (client) | `/turtlesim` (server) |
| `/robot3/rotate_absolute` | Action | `ros2 action send_goal` (client) | `/turtlesim` (server) |

- The three turtles are not nodes. They are all inside the `/turtlesim` node.
- The diagram shows only what was used in the missions. Each turtle has its own `cmd_vel`, `pose`, `color_sensor`, services and `rotate_absolute` action.

#### 2. How does DDS support communication between the different components?

DDS makes the nodes see each other and allows data transfer across topics, services and actions. The nodes find each other by multicast discovery, then the data is normally sent by unicast.
