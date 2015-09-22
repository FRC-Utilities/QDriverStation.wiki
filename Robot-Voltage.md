The DS can calculate the robot voltage because the roboRIO sends a packet with diagnostic information periodically (about every 20ms or 50 times per second).

This packet has the following features:

- It is 8 bytes long
- Sent at a rate of **50 Hz**:
     - Sent by the robot from port **1110**
     - The packet arrives at port **1150** to the client
- It contains the battery voltage of the robot
- It contains a confirmation byte (which represents the current control mode, such as TeleOp or Auto)

### Notes

Before reading this, I recommend you to get familiarized with hexadecimal numbers, you can read an about it by clicking [here](http://www.learning-about-computers.com/tutorials/binary_and_hexidecimal.shtml).

### Packet Data

| Byte | Meaning                                                 |
|------|---------------------------------------------------------|
| 1    | Packet Count                                            |
| 2    | Packet Count                                            |
| 3    | Section Header: Rio Status : always 0x01                |
| 4    | Confirmation of control byte                            |
| 5    | Unknown (0x31 with tested conditions)                   |
| 6    | Whole numbers in battery voltage (e.g. **12** in 12.04) |
| 7    | Decimals in battery voltage (e.g. **04** in 12.04)      |
| 8    | Unknown (0x00 with tested conditions)                   |

### Example 1

Say that you receive a packet with the following data:

| **Byte** | 1        | 2        | 3        | 4        | 5        | 6        | 7        | 8        |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| **Data** | 0x00     | 0x06     | 0x01     | 0x00     | 0x31     | 0x0b     | 0xdb     | 0x00     |

We can observe that:

- This is the sixth packet sent by the robot (0x00 and 0x06)
- The robot is disabled (look at the 0x00 in the fourth place, [check this page](https://github.com/WinT-3794/QDriverStation/wiki/Control-Bytes) to see more about control bytes)
- The battery voltage is 11.219 Volts (0x0b and 0xdb)

### Example 2

Say that you receive a packet with the following data:

| **Byte** | 1        | 2        | 3        | 4        | 5        | 6        | 7        | 8        |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| **Data** | 0x01     | 0xca     | 0x01     | 0x04     | 0x31     | 0x0c     | 0xfc     | 0x00     |

We can observe that:

- This is the 458th packet sent by the robot (0x01 and 0xca)
- The robot is in TeleOp (look at the 0x04 in the fourth place, [check this page](https://github.com/WinT-3794/QDriverStation/wiki/Control-Bytes) to see more about control bytes)
- The battery voltage is 12.252 Volts (0x0c and 0xfc)