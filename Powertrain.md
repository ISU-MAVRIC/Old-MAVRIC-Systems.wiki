# Batteries
High-current devices such as the motors are supplied by two 6500mah 4s LiPo Batteries. These particular batteries are hazardous and should be kept in a fire cabinet.

# Scarab
## Motors
Scarab uses 10 [Neo 550 Motors](https://www.revrobotics.com/rev-21-1651/), one for each wheel, and one for each rotation corner. They are out-runner BLDC motors with 3-phase hall sensors that allow for precise rotational measurements when used in point position mode. They are designed to handle 12V, with a Kv rating of 917. Each motor can pull a maximum of 100A stall current, so the whole drive system can pull well over 600 amps when fully engaged. The corner steering motors don't pull as much current while idle, but when pinned up against surfaces while attempting to turn the wheel can draw high amps. The drive motors are reduced with a 20:1 gear ratio ([am-4006_020](https://www.andymark.com/products/57-sport-options)), and the steering is reduced with a 100:1 ratio ([am-4006_100](https://www.andymark.com/products/57-sport-options)).

## CAN Bus
To communicate with the [SPARK MAX Motor Controllers](https://www.revrobotics.com/rev-11-2158/), we use a CAN bus. Every controller can be configured by simply connecting to one in the loop and pushing changes to specific CAN ID's. The Jetson is able to interface with this can bus through a [CANable](https://canable.io/). 

