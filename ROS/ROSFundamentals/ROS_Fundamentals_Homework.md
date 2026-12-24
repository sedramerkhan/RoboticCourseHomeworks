# ROS Homework (Sedra Merkhan)

## Q1. What is ROS? Why do robotics engineers use it instead of developing everything from scratch?

ROS is a layer above the operating system, we can consider it as middleware between the OS and its packages, like any other application.

- It provides tools that help developers build complex modules easier.
- It provides an interface to communicate with robot hardware, and easier simulation.

## Q2. What is a ROS node? Give three examples of nodes that could exist in a mobile robot.

A node is a process, the smallest unit in the system.

Examples:
- Capturing images
- Increasing image quality
- Analyzing images
- LiDAR Node
- Motor Node

## Q3. What is the difference between a publisher and a subscriber in ROS?

- **Publisher:** sends data over a topic.
- **Subscriber:** receives data from the topic.

## Q4. Which communication mechanism is more suitable for each of the following, Topic or Service? Explain why.

| Case | Mechanism |
|---|---|
| Continuously publishing camera images | Topic |
| Requesting the battery percentage once | Service |
| Continuously publishing the robot's position | Topic |
| Requesting a robot to reset its configuration | Service |

## Q5. State whether each statement is True or False and correct the false statements.

| Statement | Answer |
|---|---|
| A ROS topic can have multiple subscribers. | True |
| UDP guarantees the delivery of every packet. | False, UDP is not reliable. TCP guarantees delivery. |
| TCP establishes a connection before transferring data. | True |
| A ROS node can be both a publisher and a subscriber. | True |
| ROS services are designed primarily for continuous data streaming. | False, this is Topic. Services are for request/response. |

## Q6. Explain the difference between topic-based communication and service-based communication in terms of: communication model, response mechanism, suitable applications.

### Topic based

- It is used for streaming data. A topic is unidirectional: data goes from the publisher to the subscriber only. A topic has a message data type.
- The subscriber receives the published continuous data and can do something according to a condition, like when the battery is less than 20%.
- Suitable for streaming, like always sending robot battery changes, always sending captured images and processing them, LiDAR data for real time walking.
- It is async.

### Service based

- It is a client-server mechanism where the client asks and the server responds.
- It is bidirectional.
- It is sync (blocking).
- Suitable for one time asks like reset, toggle ...

## Q7. Compare TCP and UDP by completing the following table.

| Feature | TCP | UDP |
|---|---|---|
| Connection establishment | 3-way handshake to establish the connection | No handshake (connectionless), so no trust that it receives the full data |
| Guaranteed delivery under normal connection operation | Yes | No |
| Packet ordering | Yes | No |
| Retransmission | Yes | No |
| Communication overhead | Included (high) | Low |

> **Note:** Communication overhead means the extra work and extra data a protocol needs on top of the actual message, like header size, acknowledgements, connection setup, ordering, and retransmission.

## Q8. A LiDAR sensor generates 20 scans every second. Three different nodes need to receive these scans: Localization node, Mapping node, Obstacle detection node. Draw a ROS communication diagram showing the nodes, topics and direction of data flow.

![LiDAR Scan Communication](LiDARScanCommunication.png)

## Q9. What is DDS, and what role does it play in ROS 2? Can two ROS 2 nodes running on different computers communicate with each other? Explain.

DDS is a layer between the operating system and the code (middleware).
It handles discovery and transport without a central ROS Master.
It runs over UDP, and the DDS gathers the benefits of both UDP and TCP using QoS, by toggling to enable trust (reliable) or no (best effort).

Yes, they should use the same network.
Nodes should use the same ROS_DOMAIN_ID and no blocker on the network like a firewall.
Nodes multicast presence/topic info on the network (Discovery).

## Q10. A robot sends live camera images over an unreliable wireless network. Some network packets are lost.

- What could happen if TCP is used?
- What could happen if UDP is used?
- Which protocol would you prefer if receiving the latest image with minimum delay is your priority? Why?

- **TCP:** makes receiving images slow, so the processing will be slow. It is slower because of the 3-way handshake (only once at the start of the connection) and the overhead to guarantee receiving the full data. There is a mechanism to check errors (acknowledgment), and if it fails then it retransmits.
- **UDP:** will be faster, but data packets could be lost.
- **Preferred:** DDS with best-effort QoS. it's fast like UDP (which it runs on), lost frames aren't resent, and history depth 1 keeps only the latest image..

## Q11. Consider the following ROS system:

```
            LiDAR Node
                |
              /scan
       _________|_________
      |         |         |
Localization  Mapping  Obstacle detection
```

- What happens if the mapping node crashes?
- What happens if the LiDAR node crashes?
- Can another subscriber join the /scan topic while the system is running?

**Mapping node crashes:** It will not affect other nodes, since it is not linked to other nodes in a way that stops them, so localization and obstacle detection keep going.

**LiDAR node crashes:** The other nodes will not crash, but they will stop receiving new scan data, since LiDAR is the main node that the scan happens from, so localization / mapping and obstacle detection cannot work correctly.

**New subscriber:** Yes, sure, like the 3 ones, if it is on the same network, and the publisher does not care about how many subscribers receive from it.

## Q12. A robot continuously receives velocity commands from a controller. A network delay causes an old velocity command to arrive after a new command.

- Why could this be dangerous?
- How could TCP and UDP behave differently in this situation?
- Why might guaranteed delivery alone be insufficient for a real-time robotic system?

**Why dangerous:** This could be dangerous because it will affect the robot movement in a wrong way. The robot may go in a wrong path. In line follower questions it may miss the line completely.

**TCP vs UDP:**
- TCP guarantees receiving values in order but with delay, which is bad especially if the robot is walking fast.
- UDP will not guarantee receiving data or receiving ordered data, but less delay.

**Guaranteed delivery alone:** Because if the command is old, the robot will work on a wrong velocity that may cause going through an obstacle or losing the path. It should be guaranteed and fast.

## Q13. Two ROS 2 robots are connected to the same Wi-Fi network. Each robot runs its own camera, localization and navigation nodes.

- How can nodes on different robots discover each other?
- What problem could occur if both robots publish different data to the same topic name?
- How would you organize their communication to avoid this problem?

**Discovery:** Using DDS (Discovery feature), since there is no need for a master node in ROS 2, and they are on the same network.

**Same topic name problem:** If 2 robots publish on the same topic, their subscribers will receive both data and do not know which is their data actually.

**Organizing communication:** Using the ROS feature namespaces will be helpful here. It works like putting each robot's topics in its own folder:

```
/robot1/camera    /robot1/odom
/robot2/camera    /robot2/odom
```

Or changing ROS_DOMAIN_ID so the subscriber only gets data from the right publisher, even on the same topic.

## Q14. A student makes the following statements: Topics are always asynchronous, services are always synchronous, TCP is always better than UDP, and DDS is another transport protocol like TCP. Identify and explain the incorrect or oversimplified statements.

**TCP is always better than UDP:** Incorrect. Not one is better than the other, it depends on the use case: needing real time delivery, or receiving full ordered packets should be guaranteed.

**DDS is another transport protocol like TCP:** Incorrect, DDS is not a transport protocol, it is middleware. It is built on UDP/IP, and with a toggle it will be reliable like TCP (QoS).

**Services are always synchronous:** Oversimplified, a service could use both ways (sync or async).

**Topics are always asynchronous:** Correct, publishers do not wait, so it is async, since it is used for a stream of data.

## Q15. System Design Challenge

You are designing an autonomous delivery robot with: Camera, LiDAR, IMU, Localization system, Navigation system, Motor controller, Battery monitoring system, Emergency stop system.

### 1. ROS nodes

**Perception**
- Camera node
- LiDAR node
- IMU node
- Obstacle detection node
- Localization node

**Planning**
- Path planner node
- Width / distance checker node
- Steering / velocity decision node

**Control**
- Motor controller node

**Safety / Monitoring**
- Battery monitor node
- Emergency stop node

**Outside the robot**
- Delivery app / operator (sends the destination)

### 2. Topics and services

**Topics**

| Topic | Data | From → To |
|---|---|---|
| `/camera/image` | Camera images | Camera → Obstacle detection |
| `/scan` | LiDAR scan | LiDAR → Obstacle detection, Localization |
| `/imu/data` | IMU data | IMU → Localization |
| `/obstacles` | Detected obstacles | Obstacle detection → Distance checker, Path planner |
| `/robot_pose` | Robot current position | Localization → Distance checker, Path planner |
| `/path` | Path waypoints | Path planner → Distance checker |
| `/passable_directions` | Passable directions (angles) | Distance checker → Steering / velocity decision |
| `/cmd_vel` | Velocity and steering commands | Steering / velocity decision → Motor controller |
| `/odom` | Wheel odometry (feedback) | Motor controller → Localization |
| `/battery_state` | Battery level | Battery monitor → Steering / velocity decision, Emergency stop |
| `/emergency_stop` | Stop signal | Emergency stop → Motor controller |

First I named the topics myself, then I renamed them according to ROS naming conventions: a topic is named after the data it carries, and some data has standard names used in most robots (like `/scan`, `/cmd_vel`, `/odom`, `/battery_state`).

| My first name | Renamed to |
|---|---|
| `/camera/image` | `/camera/image` (kept) |
| `/lidar/data` | `/scan` |
| `/imu/data` | `/imu/data` (kept) |
| `/detector/odometry` | `/obstacles` |
| `/localization/odometry` | `/robot_pose` |
| `/path/odometry` | `/path` |
| `/checker/odometry` | `/passable_directions` |
| `/decider/data` | `/cmd_vel` |
| `/motor/odometry` | `/odom` |
| `/battery/data` | `/battery_state` |
| `/stop/data` | `/emergency_stop` |

**Services**

| Service | Client | Server |
|---|---|---|
| `/set_destination` | Delivery app / operator | Path planner |

Note: in a real robot, the destination would be better as an **action**, since it is a long task that can send progress feedback during the trip and can be cancelled. Here it is a service since it is asked once per delivery and needs a response.

### 3. Publishers and subscribers

| Node | Publishes | Subscribes |
|---|---|---|
| Camera | `/camera/image` | |
| LiDAR | `/scan` | |
| IMU | `/imu/data` | |
| Obstacle detection | `/obstacles` | `/camera/image`, `/scan` |
| Localization | `/robot_pose` | `/scan`, `/imu/data`, `/odom` |
| Path planner | `/path` | `/obstacles`, `/robot_pose` (+ `/set_destination` service server) |
| Width / distance checker | `/passable_directions` | `/obstacles`, `/robot_pose`, `/path` |
| Steering / velocity decision | `/cmd_vel` | `/passable_directions`, `/battery_state` |
| Motor controller | `/odom` | `/cmd_vel`, `/emergency_stop` |
| Battery monitor | `/battery_state` | |
| Emergency stop | `/emergency_stop` | `/battery_state` |

### 4. System communication diagram

![Autonomous Delivery Robot Communication](AutonomousDeliveryRobotCommunication.png)

### 5. Reliable delivery vs low latency

In ROS 2 we do not choose TCP or UDP directly. DDS runs over UDP, and we choose the behavior with QoS: reliable (lost messages are resent, like TCP) or best effort (lost messages are skipped, like UDP).

Reliable delivery is important for the emergency stop, because it happens rarely but if it is lost the robot will not stop. Also the destination needs to be accurate, otherwise the robot goes to the wrong place, and the path too, since the robot cannot follow a path with missing parts.

Low latency is more important for the camera and LiDAR data, because new data keeps coming, so a lost frame does not matter but a delayed one is already old.

Also **camera and LiDAR** together cover each other to reach the best path without delay in processing the data.

The same for **obstacles and passable directions**, old ones are not useful when the robot is moving.

The **velocity command** needs freshness, since an old command arriving late is dangerous like in Q12, and if one is lost a new one comes right after.

**Position, odometry and IMU data** are repeated continuously, so fast is more important than complete.

For **the battery**, it changes slowly and is published again and again, so losing one message is fine, and with good ranges like under 5% stop it is safe.

### 6. Role of DDS

The role of DDS is that the nodes find each other (Discovery) if they are connected to the same network, so with DDS no master node needs to be added to this system. Also the delivery app that sends the destination to the path planner is connected the same way, since they are on the same network they can find each other like the other robot nodes.

DDS also controls the communication to be reliable or best effort using QoS. It ensures reliable communication when it is needed, like the stop action, and best effort for the velocity value and the camera and LiDAR scanning data.

