# Table of Contents
 * [System Architecture](#system-architecture)
   * [Electrical](#electrical)
   * [ROS](#ros)
   * [Communication Systems](#communication-systems)


# System Architecture

## Overview - General
The electrical architecture defines the power distribution, connectors, and modules of the rover. We do not yet have a working power budget, but it is in development. MAVRIC rovers are powered by two separate batteries: the Drive battery and the Systems battery. The Drive battery, which powers motors and other high-current devices, is a [12000mAh 6S LiPo battery](https://www.amazon.com/Tattu-Smart-Battery-12000mAh-Integrated/dp/B01LL29BGE/). The Systems battery, which powers the main computers and other supporting devices, is a 4000mAh(?) 6S LiPo battery. The Drive battery has a power switch that can be used to disable power to the motors when driving is not desired. The Systems battery has an emergency stop that can be hit to quickly disconnect power from the main computer and cease rover operation. If the main computer is disabled while motors are still powered, the motor controllers will fail-safe and prevent motion until the computer systems are brought back online.

## Phoenix

# Electrical
![Electrical Architecture Diagram](https://raw.githubusercontent.com/m2i/MAVRIC-Electrical/master/Electrical/ElectricalArchitecture.png)

# Control Structure
The control system is designed as modules, so that they can be later upgraded individually. The Master board handles communications with the base station, and is a central point for rover-general operations. The Arm board is responsible for all arm control; it receives data from the Master board and manipulates the actuator control signals to affect the command. The Drive board is responsible for wheel control, including any wheel pivoting, turn restrictions, or traction control. The science board is responsible for soil collection and analysis.

## Scarab
# Electrical
![Electrical Architecture Diagram](https://raw.githubusercontent.com/m2i/MAVRIC-Electrical/master/Electrical/WiringDiagram.png)

# Control Structure


## ROS
![Firmware Architecture Diagram](https://raw.githubusercontent.com/m2i/MAVRIC-Electrical/master/Firmware/ROS_Architecture.png)
We are using ROS on Raspberry Pi boards (or ROSberry Pi boards if you will). The architecture is broken up by the boards from the [electrical design section](#electrical), and then by the nodes that will run within them. Generally, each subsystem will have an interface module that will open a server for access by the base station. These nodes will parse the commands and publish them as topic messages. This opens up debugging options in that all internal communication can be captured and simulated. The communication between boards will be handled by a local network. In the lab we can use an Ethernet cable (set your NIC to use 192.168.1.100 or so) to connecct to the rover, or the Rocket M antennas.

## Communication Systems
### Internal Communication
We will be using Ethernet between modules (Raspberry Pi's) within the rover, and most likely SPI/I2C for communication with devices on the HATs. I do not anticipate heavy usage of UART serial comms. The exception is the GPS module which communicates over UART.

### External Communication
Communications with the base station will occur between the base station and the Master control board via a Ubiquity Rocket M antenna pair. We have a RM5 set, but are looking at RM3's for the increased range and better nlos operation.

Due to communications problems in the past, the protocol will not assume anything about responses. If a command requires a response, and none is received, another request should be sent. If a command should only happen once it must include a 'sequence number' that is not changed in repeated attempts of the same request. If the rover receives a request with a previously-seen sequence number, it is ignored. If we use a network bridge, the size and checksum fields may be omitted from the application layer (the network stack should handle data integrity, right?). For example, the drive system does not need a sequence number as sending a command to move the wheels at the same speed twice has no different effect from sending the command once. However if there is a command to 'take a soil sample' then that should have one to avoid spending the time taking a second sample.