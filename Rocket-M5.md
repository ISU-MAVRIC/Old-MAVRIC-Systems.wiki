## Overview
MAVRIC uses the Ubiquiti Rocket M5 radio and supported antennas for our rovers. A Rocket M5 5GHz radio is used at the base station and on each rover to establish a 5GHz wireless LAN link. The base station uses a 16-20dBi sector antenna which is pointed at the rover, while the rovers use a 13dBi omni antenna to facilitate communication no matter what direction the rover is facing.

## Power Requirements
The Rocket M5 radio receives power via the Ethernet port, using pins 4 and 5 for V+ and pins 7 and 8 for GND. The radio receives passive power over Ethernet (PoE), so [power can be supplied directly at 10.5V-25V](http://dl.ubnt.com/wiki/UBNT-AOS_prod-specs-gen_5.pdf) with no additional circuitry. A fully charged 6S LiPo battery outputs 25.2V, so any slightly-less-than-fully-charged MAVRIC battery is capable of powering the Rocket M5. For safety, a voltage regulator can be used to ensure the radio will never be overvoltaged. To avoid unexpected behavior, the voltage should be set to something  just below the batteries minimum voltage.

### Base Station
A custom splitter cable or a PoE injector block can be used to provide the Rocket M5 with passive PoE. The injector requires 120V AC from an outlet, which is acceptable for lab testing or operating the rover from a trailer, ubt is not ideal for testing when the base station must be mobile. In such a testing situation, a custom splitter cable can be used to power the Rocket M5 off a 6S Systems LiPo battery. The radio is powered directly from the LiPo battery, so care must be taken not to exceed the radio's input voltage.

### Phoenix
A custom splitter cable is used to provide the Rocket M5 with passive PoE.

### Scarab
A Ubiquiti active PoE to passive PoE adapter is used to power the Rocket M5. Active PoE is provided from the network switch to devices that request it. The Ubiquiti adapter requests PoE from the network switch and converts it into the passive PoE that the Rocket M5 is expecting. This allows the Rocket M5 to operate off a single Ethernet cable, requiring no custom splitter cables.
