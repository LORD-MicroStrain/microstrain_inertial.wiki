The `microstrain_inertial` package contains the following ROS packages:

* [`microstrain_inertial_driver`](https://github.com/LORD-MicroStrain/microstrain_inertial/tree/ros2/microstrain_inertial_driver) -- ROS node that will communicate with the devices
* [`microstrain_inertial_msgs`](https://github.com/LORD-MicroStrain/microstrain_inertial/tree/ros2/microstrain_inertial_msgs) -- Collection of messages produced by the `microstrain_inertial_driver` node
* [`microstrain_inretial_examples`](https://github.com/LORD-MicroStrain/microstrain_inertial/tree/ros2/microstrain_inertial_examples) -- Collection of examples that show how to interact with the `microstrain_inertial_driver` node.
* [`microstrain_inertial_rqt`](https://github.com/LORD-MicroStrain/microstrain_inertial/tree/ros2/microstrain_inertial_rqt) -- Collection of RQT plugins to view the status of inertial devices when running the `microstrain_inertial_driver`

### Supported Devices

[3DM-GQ7](https://www.microstrain.com/inertial-sensors/3dm-gq7),
[3DM-CV7-INS](https://microstrain.com/inertial-sensors/3dm-cv7-ins),
[3DM-GV7-INS](https://www.microstrain.com/inertial-sensors/3dm-gv7-ins),
[3DM-CV7-AHRS](https://www.microstrain.com/inertial-sensors/3dmcv7-ahrs),
[3DM-GV7-AHRS](https://www.microstrain.com/inertial-sensors/3DM-GV7-AHRS),
[3DM-GX5-45](https://www.microstrain.com/inertial-sensors/3dm-gx5-45),
[3DM-GX5-25](https://www.microstrain.com/inertial-sensors/3dm-gx5-25),
[3DM-GX5-15](https://www.microstrain.com/inertial-sensors/3dm-gx5-15)

### ROS vs ROS 2 Versions

There is a branch for each ROS version. The [`ros`](https://github.com/LORD-MicroStrain/microstrain_inertial/tree/ros) branch contains the ROS implementation, and the [`ros2`](https://github.com/LORD-MicroStrain/microstrain_inertial/tree/ros2) branch contains the ROS 2 implementation.

### Shared codebases

Both the `ros` and `ros2` branches share most of their code by using git submodules. The following submodules contain most of the actual implementations:

* [microstrain_inertial_driver_common](https://github.com/LORD-MicroStrain/microstrain_inertial_driver_common/tree/main) submoduled at `microstrain_inertial_driver/microstrain_inertial_driver_common`
* [microstrain_inertial_msgs_common](https://github.com/LORD-MicroStrain/microstrain_inertial_msgs_common/tree/main) submoduled at `microstrain_inertial_msgs/microstrain_inertial_msgs_common`
* [microstrain_inertial_rqt_common](https://github.com/LORD-MicroStrain/microstrain_inertial_rqt_common/tree/main) submoduled at `microstrain_inertial_rqt/microstrain_inertial_rqt_common`

## Previous Versions

Previous versions of the driver were released as [tags](https://github.com/LORD-MicroStrain/microstrain_inertial/tags) on Github. They can also be found in specific branches:

* [`ros2-3.x.x`](https://github.com/LORD-MicroStrain/microstrain_inertial/tree/ros2-3.x.x) contains the most recent code before the standardizing refactor
* [`ros2-2.x.x`](https://github.com/LORD-MicroStrain/microstrain_inertial/tree/ros2-2.x.x) contains the most recent code before the MIP SDK refactor
