# Equipment Status
Tracks the status of tested equipment.

# Power Systems

## Step-Down Regulators
![Step-down regulators](https://raw.githubusercontent.com/m2i/MAVRIC-Electrical/master/Electrical/Images%20of%20Components/Step-Down.jpg)

These have been tested with variable, resistive loads.

| Vin | Vout | Max(I_out) | I_in at Max(I_out) |
|-----|------|------------|--------------------|
| 12  | 5    | 3 A        | 5.8 A              |

Due to available equipment, they were not tested above 3 A out.

## Step-Up regulators
![Step-up regulator](https://raw.githubusercontent.com/m2i/MAVRIC-Electrical/master/Electrical/Images%20of%20Components/Step-Up.jpg)

| Vin | Vout | Max(I_out) | I_in at Max(I_out) |
|-----|------|------------|--------------------|
| 12  | 24   | 2.2 A      | 5 A                |

Due to available equipment, they were not tested above 1 A out.

# Control Systems

## Talon SRX Motor Controllers
![Talon SRX](https://raw.githubusercontent.com/m2i/MAVRIC-
Electrical/Electrical/Images of Components/TalonSRX.jpg)

![Talon SRX Datasheet](https://www.ctr-electronics.com/
Talon%20SRX%20User's%20Guide.pdf)

| Vin    | PWM Input Rate (Period) | PWM Input Pulse |
|--------|-------------------------|-----------------|
| 6-28 V | 2.8-100 ms              | 0.6-2.4 ms max  |

Vin should be connected to the red V+ and black GND wires.
The white M+ and green M- wires should be connected to
the output motor.

Note that the Talon SRX _does not have reverse polarity protection_,
so if it is connected backwards it will be destroyed.

If using PWM, only one pair of signal wires should be used.
Connect PWM Ground to the green wire and PWM Signal to the
yellow wire.

PWM values are from the datasheet, and were verified to work 
using a function generator to generate the PWM signal.