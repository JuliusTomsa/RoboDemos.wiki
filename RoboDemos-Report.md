# ROS 2 Teleop and MeshCat Visualizer
## Introduction
Our main goal was to use [ROS 2 Humble](https://docs.ros.org/en/humble/index.html) and Python to control [Franka Emika](https://www.franka.de/) Panda robot in a software enviroment by using simple teleoperation (keyboard or game controller inputs) and to create our own visualization displaying the generated data. We used software enviroment for our [Demo](https://github.com/JuliusTomsa/RoboDemos) due to issues concerning running [MoveIt2 Servo](https://moveit.ros.org/moveit/ros2/servo/jog/2020/09/09/moveit2-servo.html) on real Panda robot.
## Software used
### MoveIt2
We used [MoveIt2](https://moveit.picknik.ai/main/index.html) robotic manipulation platform for ROS 2. [MoveIt2 Servo](https://moveit.ros.org/moveit/ros2/servo/jog/2020/09/09/moveit2-servo.html) enabled us to stream end effector velocity commands in real time to our robot visualization and execute them using fake Panda robot controllers.
### Rviz2
The graphical tool [Rviz2](https://github.com/ros2/rviz) was used to display the Panda robot using [MoveIt2 Servo](https://moveit.ros.org/moveit/ros2/servo/jog/2020/09/09/moveit2-servo.html) control.
### Pynput and Sshkeyboard
To be able to control the visualization we used the [Pynput](https://pynput.readthedocs.io/en/latest/keyboard.html) library to monitor the keyboard inputs under Linux (Ubuntu 22.04). To control the keyboard under WSL2 (Windows 10) we introduced the [Sshkeyboard](https://sshkeyboard.readthedocs.io/en/latest/#) library.
### Pinocchio and MeshCat
To create [our own visualization](https://github.com/JuliusTomsa/RoboDemos/tree/4cee762578d5a30a120e1a01abfa5ce688b7d5e6/ROS2_packages/meshcat_visualizer) we used the [MeshCat Visualizer](https://gepettoweb.laas.fr/doc/stack-of-tasks/pinocchio/master/doxygen-html/md_doc_b-examples_display_b-meshcat-viewer.html) from the [Pinocchio](https://gepettoweb.laas.fr/doc/stack-of-tasks/pinocchio/master/doxygen-html/) library and [MeshCat](https://github.com/rdeits/meshcat) library. This allowed us to build our robot model from URDF files, create axes for the robot joints and compute forward kinematics updating their positions.
## Architecture overview:
![Node Diagram](https://github.com/JuliusTomsa/RoboDemos/blob/32f5eb28507434fc14268c9c3561924670eb6935/docs/ROS2_Teleop_diagram.png)
### Panda2 MoveIt Config
This launch configuration initializes the [MoveIt2 Servo](https://moveit.ros.org/moveit/ros2/servo/jog/2020/09/09/moveit2-servo.html) including a [Rviz2](https://github.com/ros2/rviz) visualization. When receiving velocity commands for the end effector this configuration executes them using fake Panda robot controllers. The velocity commands are sent in `TwistStamped` message and include linear and angular velocities for the end effector. The configuration further publishes `JointState` message which from which other nodes can read the current robot position.
![Rviz2](https://github.com/JuliusTomsa/RoboDemos/blob/4cee762578d5a30a120e1a01abfa5ce688b7d5e6/docs/rviz2.png)
### ROS 2 Joy
The [ROS 2 Joy](https://github.com/ros-drivers/joystick_drivers/tree/main/joy) package is used to interface a generic Linux controller. The node publishes a `Joy` message including the current state of all controller buttons and joysticks.
### Keyboard Control
[This node](https://github.com/JuliusTomsa/RoboDemos/blob/4cee762578d5a30a120e1a01abfa5ce688b7d5e6/ROS2_packages/ros2_teleop/ros2_teleop/keyboard_control.py) is responsible for reading user keyboard inputs and publishing custom [`KeyboardState`](https://github.com/JuliusTomsa/RoboDemos/tree/4cee762578d5a30a120e1a01abfa5ce688b7d5e6/ROS2_packages/keyboard_msgs) message containing the current keyboard state. Depending on launch options the according library for monitoring keyboard inputs is used.
### ROS 2 Teleop
[This node](https://github.com/JuliusTomsa/RoboDemos/blob/4cee762578d5a30a120e1a01abfa5ce688b7d5e6/ROS2_packages/ros2_teleop/ros2_teleop/ros2_teleop_pymoveit2.py) subscribes to the `Joy` and [`KeyboardState`](https://github.com/JuliusTomsa/RoboDemos/tree/4cee762578d5a30a120e1a01abfa5ce688b7d5e6/ROS2_packages/keyboard_msgs) messages. It includes bindings for keyboard and controller including linear and angular speed settings. Further the node publishes generated `TwistStamped` messages via the [MoveIt2 Servo](https://moveit.ros.org/moveit/ros2/servo/jog/2020/09/09/moveit2-servo.html) giving velocity commands to the robots end effector.
### MeshCat Visualizer
[This node](https://github.com/JuliusTomsa/RoboDemos/tree/4cee762578d5a30a120e1a01abfa5ce688b7d5e6/ROS2_packages/meshcat_visualizer) visualizes the Panda robot in a browser interface using [MeshCat](https://github.com/rdeits/meshcat) and [Pinocchio](https://gepettoweb.laas.fr/doc/stack-of-tasks/pinocchio/master/doxygen-html/) library. It is subsribed by default to `/joint_states` topic from which it reads robot joints positions. By using launch options custom messages can be read instead (ex. bagfiles). The robot model is created from an URDF which is loaded by using an included config. The robot coordinate system for each joint and end effector are created using [MeshCat](https://github.com/rdeits/meshcat) geometry module. Firstly, scene groups consisting of center spheres and 3 cylindrical axes are generated for each joint and end effector. Their positions are calculated and updated using [MeshCat](https://github.com/rdeits/meshcat) transformation module. For each group of axes the transformation matrix is calculated from combining the according rotation and translation matrices.  The robot model position is calculated by using [Pinocchio](https://gepettoweb.laas.fr/doc/stack-of-tasks/pinocchio/master/doxygen-html/) forward kinematics.
![MeshCat Visualizer](https://github.com/JuliusTomsa/RoboDemos/blob/516356ed726bdc1896c37f49d129ff4f6e9e429d/docs/meshcat.png)
## Launch configurations
### ROS 2 Launch File
A [ROS 2 launch file](https://github.com/JuliusTomsa/RoboDemos/blob/4cee762578d5a30a120e1a01abfa5ce688b7d5e6/ROS2_packages/ros2_teleop/launch/ros2_teleop_launch.py) was included to enable the launch of several ROS 2 nodes at once including multiple launch arguments controlling the launch configuration. The launch arguments control the selection of keyboard monitoring library, the start of controller monitoring node, the start of the implemented [MeshCat Visualizer](https://github.com/JuliusTomsa/RoboDemos/tree/4cee762578d5a30a120e1a01abfa5ce688b7d5e6/ROS2_packages/meshcat_visualizer) and the selection of displayed topic. A [bash script](https://github.com/JuliusTomsa/RoboDemos/blob/4cee762578d5a30a120e1a01abfa5ce688b7d5e6/scripts/ros2_teleop.sh) was created to pass the launch arguments easily.
```bash
# Launch Panda2 MoveIt Config
ros2 launch panda2_moveit_config ex_fake_control.launch.py
# ROS 2 Teleop launch script
ros2_teleop.sh
# Script arguments passed to launch:
	-b {true}	                        # Builds the package
	-p {true(default)/false}        	# Use Pynput or Sshkeyboard
	-j {true(default)/false}	        # Starts ROS 2 Joystick Node
	-m {true/false(default)}	        # Starts MeshCat Visualizer
	-t {my_topic/joint_states(default)}	# Select topic for MeshCat
	-c {config_path}			# Select path to URDF config
# example usage:
ros2_teleop -b true -p true -j false -m true -c /home/ros/ros2_ws/src/ros2_teleop/config/config.yaml
```
## Conclusion
To conclude, the implementation of a ROS 2 Teleop for controlling the visualization of the Panda robot from [Franka Emika](https://www.franka.de/) was successful. The Demo successfully enables the control of the visualization using keyboard or controller input. We encountered an initial problem with the [Pynput](https://pynput.readthedocs.io/en/latest/keyboard.html) library not functioning under WSL2. However, we overcame this issue by introducing an optional launch configuration that incorporates the [Sshkeyboard](https://sshkeyboard.readthedocs.io/en/latest/#) library. Instead of relying solely on velocity commands to generate the robot's position for the end effector, we incorporated [MoveIt2 Servo](https://moveit.ros.org/moveit/ros2/servo/jog/2020/09/09/moveit2-servo.html), which utilizes fake controllers to generate the Panda robot positions. The creation of [our visualizer]([MeshCat Visualizer](https://github.com/JuliusTomsa/RoboDemos/tree/4cee762578d5a30a120e1a01abfa5ce688b7d5e6/ROS2_packages/meshcat_visualizer)) using the [MeshCat Visualizer](https://gepettoweb.laas.fr/doc/stack-of-tasks/pinocchio/master/doxygen-html/md_doc_b-examples_display_b-meshcat-viewer.html) and [Pinocchio](https://gepettoweb.laas.fr/doc/stack-of-tasks/pinocchio/master/doxygen-html/) library was also successful. However, the [visualizer]([MeshCat Visualizer](https://github.com/JuliusTomsa/RoboDemos/tree/4cee762578d5a30a120e1a01abfa5ce688b7d5e6/ROS2_packages/meshcat_visualizer)) has certain limitations when it comes to accurately displaying the precise positions of the Panda robot's joint axes. We encountered some issues with callbacks that control keyboard and controller input and how they are executed concurrently. These issues were resolved by implementing conditions to determine when and how the callback functions are activated. This solution eliminated the problem and enabled multiple possible launch configurations.
### Future Work
Possible future work will be aimed on implementing new control tools for the Panda robot and connecting MoveIt2 Servo to the real robot.
## Links:
* ROS 2 Humble: https://docs.ros.org/en/humble/index.html
* Pynput: https://pynput.readthedocs.io/en/latest/keyboard.html
* Sshkeyboard: https://sshkeyboard.readthedocs.io/en/latest/#
* Franka Emika: https://www.franka.de/
* MoveIt2: https://moveit.picknik.ai/main/index.html
* MoveIt2 Servo: https://moveit.ros.org/moveit/ros2/servo/jog/2020/09/09/moveit2-servo.html
* Pinocchio: https://gepettoweb.laas.fr/doc/stack-of-tasks/pinocchio/master/doxygen-html/
* MeshCat: https://github.com/rdeits/meshcat
* Rviz2: https://github.com/ros2/rviz