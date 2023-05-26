# ROS2 Teleop and MeshCat Visualizer
## Itroduction
Our main goal was to control a visualization Panda robot from Franka Emika using a keyboard or controller and create our own visualization displaying the generated data in ROS2 Humble.
## Software used
### MoveIt2
We used MoveIt2 robotic manipulation platform for ROS2. MoveIt Servo enabled us to stream end effector velocity commands in real time to our robot visualization and execute them using fake Panda robot controllers.
### Rviz2
The graphical interface Rviz2 was used to display the Panda robot in an isolated environment using MoveIt2.
### pynput and sshkeyboard
To be able to control the visualization we used the pynput library to monitor the keyboard inputs under Linux. To control the keyboard under WSL2 we introduced the sshkeyboard library.
### Pinocchio and MeshCat
To create our own visualization we used the MeshCat Visualizer from the Pinocchio library and MeshCat library. This allowed us to build our robot model from URDF files, create axes for the robot joints and compute forward kinematics updating their positions.
## Included ROS2 Nodes:
![Node Diagram](https://github.com/JuliusTomsa/RoboDemos/blob/32f5eb28507434fc14268c9c3561924670eb6935/docs/ROS2_Teleop_diagram.png)
### Panda2 MoveIt Config
This launch configuration initializes the MoveIt2 Servo including a Rviz2 visualization. When receiving velocity commands for the end effector this configuration executes them using fake Panda robot controllers. The velocity commands are sent in "TwistStamped" message and include linear and angular velocities for the end effector. The configuration further publishes "JointState" message which from which other nodes can read the current robot position.
### ROS2 Joy
This ROS2 package is used to interface a generic Linux controller. The node publishes a "Joy" message including the current state of all controller buttons and joysticks.
### Keyboard Control
This node is responsible for reading user keyboard inputs and publishing "KeyboardState" message containing the current keyboard state. Depending on launch options the according library for monitoring keyboard inputs is used.
### ROS2 Teleop
This node subsribes to the "Joy" and "KeyboardState" messages. It includes bindings for keyboard and controller including linear and angular speed settings. Further the node publishes generated "TwistStamped" messages via the MoveIt2 Servo giving velocity commands to the robots end effector and executing them in parallel.
### MeshCat Visualizer
This node visualizes the Panda robot in a browser interface using MeshCat from Pinocchio. It is subsribed by default to the "JointState" message from which it reads robot joints positions. Using launch options custom messages can be read instead. The robot model is created from an URDF which is loaded using an included config. The robot axes for each joint and end effector are created using MeshCats geometry module. Firstly sets consisting of center speheres and 3 cylindrical axes are generated for each joint and end effector. Their positions are calulated and updated using MeshCat transformation module. For each set of axes the transformation matrix is calculated from the according rotation and translation matrixes.  The robot model position is calculated by forward kinematics from Pinocchio and updated in parallel.
## Conclusion