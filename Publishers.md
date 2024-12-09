The main use of the ROS driver is to convert device data into ROS messages.
See below for a mapping between the ROS topics and messages to the MIP
messages that populate them

### Standard ROS Messages

The following topics contain standard ROS messages often used by other
nodes. Sensor data is often massaged or converted to be fit into what
the ROS standards dictate.

* **/imu/data_raw** [sensor_msgs/Imu](http://docs.ros.org/en/melodic/api/sensor_msgs/html/msg/Imu.html)
    * `angular_velocity` -> -> [Scaled Gyro(0x80,0x05)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/0x80/data/0x05.htm)
    * `linear_acceleration` -> -> [Scaled Accel (0x80,0x04)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/0x80/data/0x04.htm)
        * The x,y,z values are reported by the device in Gs, but are converted to m/s^2 for ROS.

* **/imu/data** [sensor_msgs/Imu](http://docs.ros.org/en/melodic/api/sensor_msgs/html/msg/Imu.html)
    * `orientation` -> -> [Complementary Filter Quaternion (0x80, 0x0A)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/sensor_data/data/mip_field_sensor_comp_quaternion.htm)
    * `angular_velocity` -> -> [Delta Theta (0x80, 0x07)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/sensor_data/data/mip_field_sensor_delta_theta.htm)
        * This measurement is the delta theta, so it is divided by the time since it was last sampled to get angular velocity
    * `linear_acceleration` -> -> [Delta Velocity(0x80, 0x08)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/sensor_data/data/mip_field_sensor_delta_velocity.htm)
        * The x,y,z values reported by the device are in Gs, but are converted to m/s^2 for ROS.
        * This measurement is the delta velocity, so it is divided by the time since it was last sampled to get linear acceleration.

* **/imu/mag** [sensor_msgs/MagneticField](http://docs.ros.org/en/api/sensor_msgs/html/msg/MagneticField.html)
    * `magnetic_field` -> [Scaled Mag (0x80, 0x06)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/sensor_data/data/mip_field_sensor_scaled_mag.htm)

* **/imu/pressure** [sensor_msgs/FluidPressure](https://docs.ros.org/en/api/sensor_msgs/html/msg/FluidPressure.html)
    * `fluid_pressure` -> [Scaled Pressure (0x80, 0x17)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/sensor_data/data/mip_field_sensor_scaled_pressure.htm)
        * The device reports data in mBar, but the data is converted into Pascals for ROS.

* **/imu/wheel_speed** [geometry_msgs/TwistWithCovarianceStamped](http://docs.ros.org/en/api/geometry_msgs/html/msg/TwistWithCovarianceStamped.html)
    * `twist.twist.linear.x` -> [Odometer Data (0x80, 0x40)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/sensor_data/data/mip_field_sensor_odometer_data.htm)
    * `twist.covariance[0]` -> [Odometer Data (0x80, 0x40)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/sensor_data/data/mip_field_sensor_odometer_data.htm)

* **/gnss_1/llh_position** [sensor_msgs/NavSatFix](http://docs.ros.org/en/api/sensor_msgs/html/msg/NavSatFix.html) -> [GNSS LLH Position (0x91, 0x03)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/gnss_recv_1/data/mip_field_gnss_llh_pos.htm)
* **/gnss_1/velocity** [geometry_msgs/TwistWithCovarianceStamped](http://docs.ros.org/en/api/geometry_msgs/html/msg/TwistWithCovarianceStamped.html) -> [GNSS NED Velocity (0x91, 0x05)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/gnss_recv_1/data/mip_field_gnss_ned_vel.htm)
* **/gnss_1/velocity_ecef** [geometry_msgs/TwistWithCovarianceStamped](http://docs.ros.org/en/api/geometry_msgs/html/msg/TwistWithCovarianceStamped.html) -> [GNSS ECEF Velocity (0x91, 0x06)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/gnss_recv_1/data/mip_field_gnss_ecef_vel.htm)
* **/gnss_1/odometry_earth** [nav_msgs/Odometry](http://docs.ros.org/en/api/nav_msgs/html/msg/Odometry.html)
    * `pose` -> [GNSS ECEF Position (0x91, 0x04)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/gnss_recv_1/data/mip_field_gnss_ecef_pos.htm)
    * `twist` -> [GNSS ECEF Velocity (0x91, 0x06)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/gnss_recv_1/data/mip_field_gnss_ecef_vel.htm)
* **/gnss_1/time** [sensor_msgs/TimeReference](https://docs.ros.org/en/api/sensor_msgs/html/msg/TimeReference.html) -> [GPS Timestamp (0x91, 0xD3)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/shared_data/data/mip_field_shared_gps_timestamp.htm)

* **/gnss_2/llh_position** [sensor_msgs/NavSatFix](http://docs.ros.org/en/api/sensor_msgs/html/msg/NavSatFix.html) -> [GNSS LLH Position (0x92, 0x03)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/gnss_recv_2/data/mip_field_gnss_llh_pos.htm)
* **/gnss_2/velocity** [geometry_msgs/TwistWithCovarianceStamped](http://docs.ros.org/en/api/geometry_msgs/html/msg/TwistWithCovarianceStamped.html) -> [GNSS NED Velocity (0x92, 0x05)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/gnss_recv_2/data/mip_field_gnss_ned_vel.htm)
* **/gnss_2/velocity_ecef** [geometry_msgs/TwistWithCovarianceStamped](http://docs.ros.org/en/api/geometry_msgs/html/msg/TwistWithCovarianceStamped.html) -> [GNSS ECEF Velocity (0x92, 0x06)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/gnss_recv_2/data/mip_field_gnss_ecef_vel.htm)
* **/gnss_2/odometry_earth** [nav_msgs/Odometry](http://docs.ros.org/en/api/nav_msgs/html/msg/Odometry.html)
    * `pose` -> [GNSS ECEF Position (0x92, 0x04)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/gnss_recv_2/data/mip_field_gnss_ecef_pos.htm)
    * `twist` -> [GNSS ECEF Velocity (0x92, 0x06)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/gnss_recv_2/data/mip_field_gnss_ecef_vel.htm)
* **/gnss_2/time** [sensor_msgs/TimeReference](https://docs.ros.org/en/api/sensor_msgs/html/msg/TimeReference.html) -> [GPS Timestamp (0x92, 0xD3)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/shared_data/data/mip_field_shared_gps_timestamp.htm)

* **/ekf/imu/data** [sensor_msgs/Imu](http://docs.ros.org/en/api/sensor_msgs/html/msg/Imu.html)
    * `orientation` -> [Attitude Quaternion (0x82, 0x03)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_attitude_quaternion.htm)
    * `orientation_covariance` -> [Euler Angles Uncertainty (0x82, 0x0A)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_euler_angles_uncertainty.htm)
    * `angular_velocity` -> [Compensated Angular Rate (0x82, 0x0E)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_comp_angular_rate.htm)
    * `linear_acceleration` -> [Compensated Acceleration (0x82, 0x1C)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_comp_accel.htm)

* **/ekf/llh_position** [sensor_msgs/NavSatFix](http://docs.ros.org/en/api/sensor_msgs/html/msg/NavSatFix.html)
    * `status` -> [GNSS Position Aiding Status (0x82, 0x43)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_gnss_pos_aid_status.htm)
    * `latitude` -> [LLH Position (0x82, 0x01)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_llh_pos.htm)
    * `longitude` -> [LLH Position (0x82, 0x01)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_llh_pos.htm)
    * `altitude` -> [LLH Position (0x82, 0x01)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_llh_pos.htm)
    * `position_covariance` -> [LLH Position Uncertainty (0x82, 0x08)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_llh_pos_uncertainty.htm)

* **/ekf/velocity** [geometry_msgs/TwistWithCovarianceStamped](http://docs.ros.org/en/api/geometry_msgs/html/msg/TwistWithCovarianceStamped.html)
    * `twist.covariance` -> [NED Velocity Uncertainty (0x82, 0x09)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_ned_vel_uncertainty.htm)
    * `twist.twist.linear` -> [NED Velocity (0x82, 0x02)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_ned_velocity.htm)
    * `twist.twist.angular` -> [Comp Angular Rate (0x82, 0x0E)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_comp_angular_rate.htm)

* **/ekf/velocity_ecef** [geometry_msgs/TwistWithCovarianceStamped](http://docs.ros.org/en/api/geometry_msgs/html/msg/TwistWithCovarianceStamped.html)
    * `twist.covariance` -> [ECEF Velocity Unvertainty (0x82, 0x37)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_ecef_vel_uncertainty.htm)
    * `twist.twist.linear` -> [ECEF Velocity (0x82, 0x41)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_ecef_vel.htm)
    * `twist.twist.angular` -> [Comp Angular Rate (0x82, 0x0E)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_comp_angular_rate.htm)

* **/ekf/odometry_earth** [nav_msgs/Odometry](http://docs.ros.org/en/api/nav_msgs/html/msg/Odometry.html)
    * `pose.covariance` -> [ECEF Position Uncertainty (0x82, 0x36)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_ecef_pos_uncertainty.htm) and [Euler Angles Uncertainty (0x82, 0x0A)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_euler_angles_uncertainty.htm)
    * `pose.pose.position` -> [ECEF Position (0x82, 0x40)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_ecef_pos.htm)
    * `pose.pose.orientation` -> [Attitude Quaternion (0x82, 0x03)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_attitude_quaternion.htm)
    * `twist.covariance` -> [ECEF Velocity Unvertainty (0x82, 0x37)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_ecef_vel_uncertainty.htm)
    * `twist.twist.linear` -> [ECEF Velocity (0x82, 0x41)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_ecef_vel.htm)
    * `twist.twist.angular` -> [Comp Angular Rate (0x82, 0x0E)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_comp_angular_rate.htm)

* **/ekf/odometry_map** [nav_msgs/Odometry](http://docs.ros.org/en/api/nav_msgs/html/msg/Odometry.html)
    * `pose.covariance` -> [LLH Position Uncertainty (0x82, 0x08)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_llh_pos_uncertainty.htm) and [Euler Angles Uncertainty (0x82, 0x0A)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_euler_angles_uncertainty.htm)
    * `pose.pose.position` -> [ECEF Position (0x82, 0x40)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_ecef_pos.htm)
        * The ECEF position is converted to a local position relative to the relative position configuration before populating this message
    * `pose.pose.orientation` [Attitude Quaternion (0x82, 0x03)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_attitude_quaternion.htm)
    * `twist.covariance` -> [NED Velocity Uncertainty (0x82, 0x09)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_ned_vel_uncertainty.htm)
    * `twist.twist.linear` -> [NED Velocity (0x82, 0x02)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_ned_velocity.htm)
    * `twist.twist.angular` -> [Comp Angular Rate (0x82, 0x0E)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_comp_angular_rate.htm)

* **/ekf/dual_antenna_heading** -\>[geometry_msgs/PoseWithCovarianceStamped](http://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/PoseWithCovarianceStamped.html)
    * `pose.pose.orientation` -> [GNSS Dual Antenna Status (0x82, 0x49)](https://files.microstrain.com/GQ7+User+Manual/external_content/dcp/Data/filter_data/data/mip_field_filter_gnss_dual_antenna_status.htm)
        * Only the rotation about the Z axis will be populated in the orientation.


### MIP Messages

The following topics contain messages that are exact copies of their MIP
counterparts. The topic format is

```
/mip/<descriptor_set_name>/<field_descriptor_name>
```

For more information on what `descriptor_set_name` and `field_descriptor_name`
mean, see the [MIP Protocol](https://files.microstrain.com/GQ7+User+Manual/dcp_content/introduction/MIP%20Protocol.htm)
page.

See the message definitions for links to their MIP fields as well as
field documentation

* **/mip/sensor/temperature_statistics** [microstrain_inertial_msgs/MipSensorTemperatureStatistics](http://docs.ros.org/en/api/microstrain_inertial_msgs/html/msg/MipSensorTemperatureStatistics.html)
* **/mip/sensor/overrange_status** [microstrain_inertial_msgs/MipSensorOverrangeStatus](http://docs.ros.org/en/api/microstrain_inertial_msgs/html/msg/MipSensorOverrangeStatus.html)
* **/mip/gnss_1/fix_info** [microstrain_inertial_msgs/MipGnssFixInfo](http://docs.ros.org/en/api/microstrain_inertial_msgs/html/msg/MipGnssFixInfo.html)
* **/mip/gnss_1/sbas_info** [microstrain_inertial_msgs/MipGnssSbasInfo](http://docs.ros.org/en/api/microstrain_inertial_msgs/html/msg/MipGnssSbasInfo.html)
* **/mip/gnss_1/rf_error_detection** [microstrain_inertial_msgs/MipGnssRfErrorDetection](http://docs.ros.org/en/api/microstrain_inertial_msgs/html/msg/MipGnssRfErrorDetection.html)
* **/mip/gnss_2/fix_info** [microstrain_inertial_msgs/MipGnssFixInfo](http://docs.ros.org/en/api/microstrain_inertial_msgs/html/msg/MipGnssFixInfo.html)
* **/mip/gnss_2/sbas_info** [microstrain_inertial_msgs/MipGnssSbasInfo](http://docs.ros.org/en/api/microstrain_inertial_msgs/html/msg/MipGnssSbasInfo.html)
* **/mip/gnss_2/rf_error_detection** [microstrain_inertial_msgs/MipGnssRfErrorDetection](http://docs.ros.org/en/api/microstrain_inertial_msgs/html/msg/MipGnssRfErrorDetection.html)
* **/mip/gnss_corrections/rtk_corrections_status** [microstrain_inertial_msgs/MipGnssCorrectionsRtkCorrectionsStatus](http://docs.ros.org/en/api/microstrain_inertial_msgs/html/msg/MipGnssCorrectionsRtkCorrectionsStatus.html)
* **/mip/ekf/status** [microstrain_inertial_msgs/MipFilterStatus](http://docs.ros.org/en/api/microstrain_inertial_msgs/html/msg/MipFilterStatus.html)
* **/mip/ekf/gnss_position_aiding_status** [microstrain_inertial_msgs/MipFilterGnssPositionAidingStatus](http://docs.ros.org/en/api/microstrain_inertial_msgs/html/msg/MipFilterGnssPositionAidingStatus.html)
* **/mip/ekf/multi_antenna_offset_correction** [microstrain_inertial_msgs/MipFilterMultiAntennaOffsetCorrection](http://docs.ros.org/en/api/microstrain_inertial_msgs/html/msg/MipFilterMultiAntennaOffsetCorrection.html)
* **/mip/ekf/gnss_dual_antenna_status** [microstrain_inertial_msgs/MipFilterGnssDualAntennaStatus](http://docs.ros.org/en/api/microstrain_inertial_msgs/html/msg/MipFilterGnssDualAntennaStatus.html)
* **/mip/ekf/aiding_measurement_summary** [microstrain_inertial_msgs/MipFilterAidingMeasurementSummary](http://docs.ros.org/en/api/microstrain_inertial_msgs/html/msg/MipFilterAidingMeasurementSummary.html)
* **/mip/system/built_in_test** [microstrain_inertial_msgs/MipSystemBuiltInTest](http://docs.ros.org/en/api/microstrain_inertial_msgs/html/msg/MipSystemBuiltInTest.html)

### Other Messages

The following topics do not fall into any of the above categories and
are likely addons to the device not specifically from the MIP protocol

* **/ekf/status** [microstrain\_inertial\_msgs/HumanReadableStatus](http://docs.ros.org/en/api/microstrain_inertial_msgs/html/msg/HumanReadableStatus.html "wikilink")
    * Human readable status of the device. This message will contain strings that should be easily readable, but **SHOULD NOT** be used in a production application
* **/nmea** [nmea\_msgs/Sentence](https://docs.ros.org/en/api/nmea_msgs/html/msg/Sentence.html "wikilink")
    * GGA NMEA sentences may be published from the aux port of a GQ7 if it is connected and the following configuration is set:
        ```
        aux_port: '/dev/ttyACM1'  # The serial port that the aux port is connected on
        ntrip_interface_enable: True  # Enable the sending of NMEA messages
        ```

    * Several types of NMEA sentences may be published from the main port of the GQ7 if [this section](https://github.com/LORD-MicroStrain/microstrain_inertial_driver_common/blob/main/config/params.yml#L420-L491 "wikilink") of config is configured to stream NMEA.