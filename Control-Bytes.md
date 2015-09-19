The robot has different control modes that are used by the drivers to move the robot:

| Name           | Robot Behavior                                                                        | Control Byte |
|----------------|---------------------------------------------------------------------------------------|--------------|
| TeleOperated   | The robot uses joystick input from the drivers to move                                | 0x04         |
| Autonomous     | The robot uses pre-programmed commands to move without input from the drivers         | 0x06           |
| Test           | The drivers can enable each component/actuator separately using the LiveWindow        | 0x05         |
| Disabled       | The robot does not move and all of its components are disabled                        | 0x00         |
| Emergency Stop | The robot program is stopped and the roboRIO needs to be rebooted to enable the robot | 0x80         |
