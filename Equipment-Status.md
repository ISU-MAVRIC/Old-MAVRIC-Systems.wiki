# Equipment Status
Tracks the status of tested equipment. Most of the information on this page relates to the Phoenix rover.

# Power Systems

## Step-Down Regulators
![Step-down regulators](https://raw.githubusercontent.com/m2i/MAVRIC-Electrical/master/Electrical/Images%20of%20Components/Step-Down.jpg)

These have been tested with variable, resistive loads.

| Vin | Vout | Max I_in  | I_out at Max I_in |
|-----|------|-----------|-------------------|
| 12  | 5    | 3 A       | 5.8 A             |

## Step-Up regulators
![Step-up regulator](https://raw.githubusercontent.com/m2i/MAVRIC-Electrical/master/Electrical/Images%20of%20Components/Step-Up.jpg)

| Vin | Vout | Max I_in | I_out at Max I_in |
|-----|------|----------|-------------------|
| 12  | 24   | 2.2 A    | 5 A               |

# Controllers

## Talon SRX Motor Controllers
![Talon SRX](https://github.com/m2i/MAVRIC-Electrical/blob/master/Electrical/Images%20of%20Components/TalonSRX.jpg)

[Talon SRX Datasheet](https://www.ctr-electronics.com/Talon%20SRX%20User's%20Guide.pdf)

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

## Raspberry Pi PWM Hat
![RPi PWM Hat](https://github.com/m2i/MAVRIC-Electrical/blob/master/Electrical/Images%20of%20Components/Pi-PWM-hat.jpg)

[Adafruit PWM Hat Guide](https://learn.adafruit.com/adafruit-16-channel-servo-driver-with-raspberry-pi?view=all)

Tested according to procedures in the Adafruit product guide. Although the product used in this guide is different, it uses the same PWM IC as the hat we are using. Used a servo to verify that PWM pulses were being generated. The internal oscillator is not immensely accurate, so generating a specific pulse width requires calibration.

Notably, the PCA9685 is unable to generate frequencies greater than **1.6kHz**! This is sufficient for servo or Talon SRX control, but is nearly insufficient for controlling cooling fans (which require 15-25kHz update rate). More research into a better PWM generation chip would be beneficial.

Important functions from the Adafruit library:  
`import Adafruit_PCA9685`  
Imports the PWM hat library  

`pwm = Adafruit_PCA9685.PCA9685()`  
Creates a PWM object using the hat's default I2C address `0x40`. Can be changed by passing it `address=0xNN`.  

`pwm.set_pwm_freq(freq)`  
Sets the number of full pulses generated per second. `freq` is in Hz, from 40 to 1000.  

`pwm.set_pwm(channel, on, off)`  
Configures the PWM for channel `channel`, from 0 to 15. `on` sets the tick (from 0 to 4095) when the signal should go high, `off` sets the tick (from 0 to 4095) when the signal should go low again. Each full pulse consists of 4096 ticks, so different values of `on` and `off` effectively correspond to different % values.  

The hat does not connect to the Pi VCC, so an external power supply is required to drive servos and other high-current devices.