# Interfaces
The system will have several different interfaces, each assigned their own port and running in their own ROS node. For example, the drive system will communicate on port 1024. Currently (and for the foreseeable future) the system will support only one connection to each interface. Port numbers may be reassigned as needed if conflicts with existing services arise. Each interface has a heartbeat signal and so may require a null packet. If a null packet is specified, its parameters will be unused, and its reception will reset the heartbeat timer.

## List of Interfaces
| Name/Subsystem | Port |
|----------------|------|
|  Drive System  | 1024 |

# Communication Formats
These are subject to change (especially as we get into the refinement milestone). The syntax used here will consist of packets (`<...>`) enumerations (`{...}`) and parameters (`param_name`).


## Drive System
The drive system packet: `<{null, direct, steering}, param1, param2>`.

|  Type  | Param1 Interpretation | Param2 Interpretation | 
|--------|-----------------------|-----------------------|
|  null  | [unused]              | [unused]              |
| Direct | Left Wheel            | Right Wheel           |
|Steering| Velocity of Center    | Turn Radius           |

A null packet is used to clear the heartbeat timer, preventing a loss of communication error.
