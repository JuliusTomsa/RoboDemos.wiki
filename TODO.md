* https://github.com/ros-teleop/teleop_twist_keyboard (ROS1 with Twist Stamped)
* https://github.com/rohbotics/ros2_teleop_keyboard (ROS2 with Twist)
MOVEIT2 SERVO ENABLE and DISABLE METHODS
self.__start_service = self._node.create_client(
            srv_type=Trigger,
            srv_name="/servo_node/start_servo",
            callback_group=callback_group,
        )
ros2 service call /servo_node/start_servo std_srvs/srv/Trigger {}