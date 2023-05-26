# ROS2 Teleop and MeshCat Visualizer
## Introduction
Our main goal was to use ROS2 Humble and python to control Franka Emika Panda robot in a software enviroment by using simple teleoperation (keyboard or game controller inputs) and to create our own visualization displaying the generated data. We used software enviroment for our Demo due to issues concerning running MoveIt2 Servo on real Panda robot.
## Software used
### MoveIt2
We used MoveIt2 robotic manipulation platform for ROS2. MoveIt Servo enabled us to stream end effector velocity commands in real time to our robot visualization and execute them using fake Panda robot controllers.
### Rviz2
The graphical tool Rviz2 was used to display the Panda robot using MoveIt2 Servo control.
### Pynput and sshkeyboard
To be able to control the visualization we used the Pynput library to monitor the keyboard inputs under Linux. To control the keyboard under WSL2 we introduced the sshkeyboard library.
### Pinocchio and MeshCat
To create our own visualization we used the MeshCat Visualizer from the Pinocchio library and MeshCat library. This allowed us to build our robot model from URDF files, create axes for the robot joints and compute forward kinematics updating their positions.
## Architecture overview:
![Node Diagram](https://github.com/JuliusTomsa/RoboDemos/blob/32f5eb28507434fc14268c9c3561924670eb6935/docs/ROS2_Teleop_diagram.png)
### Panda2 MoveIt Config
This launch configuration initializes the MoveIt2 Servo including a Rviz2 visualization. When receiving velocity commands for the end effector this configuration executes them using fake Panda robot controllers. The velocity commands are sent in "TwistStamped" message and include linear and angular velocities for the end effector. The configuration further publishes "JointState" message which from which other nodes can read the current robot position.
### ROS2 Joy
This ROS2 package is used to interface a generic Linux controller. The node publishes a "Joy" message including the current state of all controller buttons and joysticks.
### Keyboard Control
This node is responsible for reading user keyboard inputs and publishing "KeyboardState" message containing the current keyboard state. Depending on launch options the according library for monitoring keyboard inputs is used.
### ROS2 Teleop
This node subscribes to the "Joy" and "KeyboardState" messages. It includes bindings for keyboard and controller including linear and angular speed settings. Further the node publishes generated "TwistStamped" messages via the MoveIt2 Servo giving velocity commands to the robots end effector and executing them in parallel.
### MeshCat Visualizer
This node visualizes the Panda robot in a browser interface using MeshCat. It is subsribed by default to the "/joint_states" topic from which it reads robot joints positions. Using launch options custom messages can be read instead (ex. bagfiles). The robot model is created from an URDF which is loaded using an included config. The robot axes for each joint and end effector are created using MeshCats geometry module. Firstly, scene groups consisting of center spheres and 3 cylindrical axes are generated for each joint and end effector. Their positions are calculated and updated using MeshCat transformation module. For each set of axes the transformation matrix is calculated from combining the according rotation and translation matrices.  The robot model position is calculated by using forward kinematics from Pinocchio.
## Launch configurations
### ROS2 Launch File
A ROS2 launch file was included to enable the launch of several ROS2 nodes at once including multiple launch arguments controlling the launch configuration. The launch arguments control the selection of keyboard monitoring library, the start of controller monitoring node, the start of the implemented MeshCat Visualizer and the selection of displayed topic. A bash script was created to pass the launch arguments easily. 
## Conclusion
To conclude the implementation of a ROS2 Teleop controlling the visualization of Panda robot from Franka Emika was a success. The Demo achieves to control such visualization using keyboard or controller input. We have overcome the initial problem of Pynput library not working under WSL2 by introducing a optional launch configuration implementing sshkeyboard library. Opposed to initial attempts to generate the robot position from velocity commands for the end effector we included MoveIt2 Servo which generates the Panda robot positions by using fake controllers. The creation of our visualizer using Meshcat Visualizer from Pinocchio library was a success. The visualizer has some limitations regarding the precise position of displayed Panda robot joint axes. There have been a few issues with callbacks controlling keyboard and controller input and how they are executed concurrently. They were resolved by creating conditions for when and how the callback functions are activated. This removed the issue and enabled the flawless execution of multiple possible launch configurations.
## Links:
* https://pynput.readthedocs.io/en/latest/keyboard.html
* https://www.franka.de/
* https://moveit.picknik.ai/main/index.html
* https://moveit.ros.org/moveit/ros2/servo/jog/2020/09/09/moveit2-servo.html
* https://sshkeyboard.readthedocs.io/en/latest/#
* https://gepettoweb.laas.fr/doc/stack-of-tasks/pinocchio/master/doxygen-html/
* https://github.com/rdeits/meshcat