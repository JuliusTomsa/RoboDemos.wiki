```bash
ros2 topic echo /motion_plan_request
```

```
workspace_parameters:
  header:
    stamp:
      sec: 1681203020
      nanosec: 167004242
    frame_id: panda_link0
  min_corner:
    x: -1.0
    y: -1.0
    z: -1.0
  max_corner:
    x: 1.0
    y: 1.0
    z: 1.0
start_state:
  joint_state:
    header:
      stamp:
        sec: 0
        nanosec: 0
      frame_id: ''
    name: []
    position: []
    velocity: []
    effort: []
  multi_dof_joint_state:
    header:
      stamp:
        sec: 0
        nanosec: 0
      frame_id: ''
    joint_names: []
    transforms: []
    twist: []
    wrench: []
  attached_collision_objects: []
  is_diff: true
goal_constraints:
- name: ''
  joint_constraints:
  - joint_name: panda_joint1
    position: 0.789207260445997
    tolerance_above: 0.0001
    tolerance_below: 0.0001
    weight: 1.0
  - joint_name: panda_joint2
    position: -1.1913792286982037
    tolerance_above: 0.0001
    tolerance_below: 0.0001
    weight: 1.0
  - joint_name: panda_joint3
    position: -0.43909578309677016
    tolerance_above: 0.0001
    tolerance_below: 0.0001
    weight: 1.0
  - joint_name: panda_joint4
    position: -2.750489598484598
    tolerance_above: 0.0001
    tolerance_below: 0.0001
    weight: 1.0
  - joint_name: panda_joint5
    position: 1.0767967001296788
    tolerance_above: 0.0001
    tolerance_below: 0.0001
    weight: 1.0
  - joint_name: panda_joint6
    position: 2.982065067997467
    tolerance_above: 0.0001
    tolerance_below: 0.0001
    weight: 1.0
  - joint_name: panda_joint7
    position: 0.08337329019746566
    tolerance_above: 0.0001
    tolerance_below: 0.0001
    weight: 1.0
  position_constraints: []
  orientation_constraints: []
  visibility_constraints: []
path_constraints:
  name: ''
  joint_constraints: []
  position_constraints: []
  orientation_constraints: []
  visibility_constraints: []
trajectory_constraints:
  constraints: []
reference_trajectories: []
pipeline_id: move_group
planner_id: ''
group_name: panda_manipulator
num_planning_attempts: 10
allowed_planning_time: 5.0
max_velocity_scaling_factor: 0.1
max_acceleration_scaling_factor: 0.1
cartesian_speed_end_effector_link: ''
max_cartesian_speed: 0.0
```