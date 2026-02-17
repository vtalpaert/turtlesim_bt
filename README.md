
# ROS2 Behavior Tree for Turtlesim - Class Exercise

This repository contains a ROS2 Behavior Tree exercise using a simulated turtle (`turtlesim`). Students will implement a complete behavior tree that controls the turtle's actions based on its battery level and environment.

> The code is based from another repository. Thanks a lot to the original author. I will add the link later so that the students do not reach the answer too easily !

## Exercise Overview

In this exercise, you will complete a Behavior Tree implementation that controls a turtle's decision-making behavior based on battery status. You are provided with a basic skeleton in `turtle_tree.xml` and need to implement the full behavior described below.

The turtle should execute different tasks by:

- **Checking battery level** and branching behavior accordingly
- **Navigating to specified goals** with custom parameters (speed, orientation, and duration)
- **Providing visual cues** via dynamic **pen** and **background color changes** to indicate operational state
- **Displaying status messages** to the console for easier debugging and state tracking

Your task is to modify `turtle_tree.xml` to implement the complete behavior tree logic.

## Desired Behavior

Your behavior tree should implement two major execution paths:

### 1. High Battery Path

Executed when the battery level is **above 50%**:

- Say: "Battery is good!"
- Navigate to the **first goal** (coordinates: x=1, y=1, linear_speed=1.0, angular_speed=0.7)
  - Set pen color to **green**
  - Set background to **pink-purple**
- Say arrival message
- Navigate to the **second goal** (coordinates: x=4, y=9, linear_speed=2.0, angular_speed=0.6)
  - Set pen color to **purple**
  - Set background to **light blue**
- Say arrival message
- Drain the battery

### 2. Low Battery Path

Executed when the battery is **below 50%**:

- Move to the charging station (coordinates: x=8, y=3, linear_speed=1.5, angular_speed=0.4)
  - Set pen color to **gold**
  - Set background to **dark slate gray**
- Say arrival message
- Charge the battery
- Say: "Battery charged!"

## Setup

1. **Install ROS2**: This package was tested on ROS2 Humble and Jazzy. Make sure that you have ROS2 (desktop version) installed on your machine.

2. **Dependencies**:
   - Install git and ZeroMQ: `sudo apt install git libzmq3-dev`
   - [`behaviortree_cpp`](https://github.com/BehaviorTree/BehaviorTree.CPP) will be installed by the recursive clone below
   - Optional, use [`Groot`](https://github.com/BehaviorTree/Groot) for visual editor and debugger for Behavior Trees if you have time left

3. **Clone the Repository**:
   Clone this repository to your workspace and build the package. **Important**: Use the `--recursive` flag to clone submodules.

   ```bash
   git clone --recursive https://github.com/vtalpaert/turtlesim_bt.git
   cd turtlesim_bt/
   source /opt/ros/<ROS_DISTRO>/setup.bash
   colcon build
   ```

4. **Source the Setup**:
   After building the package, source the workspace.

   ```bash
   source install/setup.bash
   ros2 launch turtlesim_bt launch_turtlesim_bt.launch.py
   ```

## Exercise Instructions

### Your Task

1. **Examine the provided skeleton**: Look at `src/turtlesim_bt/config/turtle_tree.xml` - this contains a basic structure with only battery checking and draining.

2. **Study the reference implementation**: Check `src/turtlesim_bt/src/turtle_bt.cpp` to see the all behaviors and their respective parameters.

3. **Implement the missing behavior**: Modify `turtle_tree.xml` to include:
   - Navigation to multiple goals with different parameters
   - Visual feedback (pen and background color changes)
   - Status messages using `SaySomething`
   - Proper use of Parallel nodes for concurrent actions

## Testing Your Implementation

Run your behavior tree with:

```bash
colcon build
ros2 launch turtlesim_bt launch_turtlesim_bt.launch.py
```

You should see the turtle moving, changing pen and background colors, and reacting to battery state changes dynamically.

## Hints

- Use **Parallel** nodes to execute multiple actions simultaneously (e.g., moving while changing colors)
- The `idgoal` parameter helps coordinate colors between different action nodes
- Use **Sequence** nodes for actions that must happen in order
- Use **Fallback** nodes to try the high battery path first, then fall back to low battery behavior
- The **Inverter** node can be useful for checking the opposite of a condition
- Consider using **SubTree** nodes to organize complex behavior into reusable components

### Using Groot (if time left)

**Groot** is a graphical interface developed by the BehaviorTree.CPP authors to:

- Design Behavior Trees visually using XML
- Monitor BT execution in **real time**
- Verify the logs
