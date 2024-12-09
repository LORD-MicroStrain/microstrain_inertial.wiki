> [!NOTE]
If installing from the buildfarm, the udev rules will be installed automatically

This driver comes with [udev rules](https://wiki.debian.org/udev) that will create a symlink for all microstrain devices.
To install the rules. Download the [udev](./microstrain_inertial_driver/debian/udev) file from this repo and copy it to
`/etc/udev/rules.d/100-microstrain.rules`

Once the udev rules are installed, the devices will appear as follows in the file system, where {serial} is the serial number of the device:

* `/dev/microstrain_main` - Most recent non-GQ7 device, or the main port of a GQ7 connected. **NOTE**: Do not use this rule with multiple devices as it gets overridden with multiple devices.
* `/dev/microstrain_aux` - Most recent GQ7 aux port connected. **NOTE**: Do not use this rule with multiple devices as it gets overridden with multiple devices.
* `/dev/microstrain_main_{serial}` - All non-GQ7 devices, and the main port of GQ7 devices
* `/dev/microstrain_aux_{serial}` - The aux port of GQ7 devices