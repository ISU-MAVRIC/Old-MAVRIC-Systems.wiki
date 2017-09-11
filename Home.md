# Table of Contents
 * [System Architecture](#system-architecture)
   * [Electrical](#electrical)
   * [ROS](#ros)
   * [Communication Systems](#communication-systems)


# System Architecture
## Electrical
![Electrical Architecture Diagram](https://raw.githubusercontent.com/m2i/MAVRIC-Electrical/master/Electrical/ElectricalArchitecture.png)

The electrical architecture defines the power distribution, connectors, and modules of the rover. We do not yet have a working power budget, but it is coming. We intend to have a kill switch that cuts power to the various actuators of the rover. Previously, we had a logic-power kill switch, which often causes the arm to 'seizure' when the control lines were left floating.

The control system is designed as modules, so that they can be later upgraded individually. The Master board handles communications with the base station, and is a central point for rover-general operations. The Arm board is responsible for all arm control; it receives data from the Master board and manipulates the actuator control signals to affect the command. The Drive board is responsible for wheel control, including any wheel pivoting, turn restrictions, or traction control.

## ROS
![Firmware Architecture Diagram](https://raw.githubusercontent.com/m2i/MAVRIC-Electrical/master/Firmware/ROS_Architecture.png)
We are using ROS on Raspberry Pi boards (or ROSberry Pi boards if you will). The architecture is broken up by the boards from the [electrical design section](#electrical), and then by the nodes that will run within them. Generally, each board will have an interface module that will expose the relevant topics to the parent namespace (either `/mavric` or `/`). To receive data, the node subscribes to the relevant topic, which anyone can then publish to. This opens up debugging options in that all communication can be captured and simulated. The communication between boards will be handled by a local network. In the lab we may use a wi-fi enabled router for debugging with a laptop.

## Communication Systems
### Internal Communication
We will be using ethernet between modules (Raspberry Pi's) within the rover, and most likely SPI/I2C for communication with devices on the HATs. I do not anticipate heavy usage of UART serial comms.

### External Communication
Communications with the base station will occur between the base station and the Master control board via a radio of some sort. This may be an RFD900, or a Rocket transceiver. Communications will be packet-ized with the following general format

| size | command # | data | checksum |
|------|-----------|------|----------|

Due to communications problems in the past, the protocol will not assume anything about responses. If a command requires a response, and none is received, another request should be sent. If a command should only happen once it must include a 'sequence number' that is not changed in repeated attempts of the same request. If the rover receives a request with a previously-seen sequence number, it is ignored. If we use a network bridge, the size and checksum fields may be omitted from the application layer (the network stack should handle data integrity, right?).