# How does a Brushed DC motor work (short, practical version)
A Brushed DC motor has internal mechanics that convert electrical current into mechanical output (torque). The motor also builds up an internal voltage when it is turning. As the motor spins faster, it generates more voltage, and the current decreases because there is less voltage drop between the source and the motor. The current generates a magnetic field that applies a torque on the output shaft.

# How do we determine how the motor will behave?
We can create a (heavily simplified) model that tells us how fast a motor will spin under a specific load, and how much current it will pull as it does. The current is directly proportional to the load (including friction in the motor and gearbox). By determining the proportion of torque to current, and the proportion of generated voltage to the speed of the motor and the motor resistance, we can describe how the motor behaves.

# Do I have to do all this manually?
No. Use the power budget spreadsheet 'Motor Characterization' sheet to get the equation. For the AndyMark 9015 motor, the model is: `Vin=(0.00084093309V/RPM)*RPM +(198.98052011798A/Nm)*(0.16845645492Ohm)*(Load Nm)`

# What do I do with this?
Use this equation to determine how much current will be pulled and at what speed the motor will run under a given load. This applies to the final speed of the motor, not how fast the motor will ramp.