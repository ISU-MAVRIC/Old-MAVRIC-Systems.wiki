# Rocket M5 Radio
## Overview
MAVRIC uses the Ubiquiti Rocket M5 radio and supported antennas for our rovers. A Rocket M5 5GHz radio is used at the base station and on each rover to establish a 5GHz wireless LAN link. The base station uses a 16-20dBi sector antenna which is pointed at the rover, while the rovers use a 13dBi omni antenna to facilitate communication no matter what direction the rover is facing.

Rocket M5 radios establish a wireless LAN network, essentially acting like wireless Ethernet cables that let devices on the same network talk to each other. They allow a base station laptop to SSH into rover computers, view webcam streams... anything that can be done over TCP on a normal WiFi network. 

All MAVRIC radios and computers operate in the **192.168.1.x** address range. If your device does not have an IP address starting with 192.168.1, your device will not be able to talk to MAVRIC devices. You can force your device into this address space by setting a static IP address for the Ethernet adapter on your computer (for example, Brady's laptop Ethernet is configured with the static IP address 192.168.1.5) so that, whenever your computer is connected to a network over Ethernet, it will always have the same IP address. Of course, setting a static IP address may cause conflicts if you connect to a different router through your Ethernet port and want to access the Internet--consider using a dedicated computer when accessing MAVRIC devices.

## Software Requirements & Configuration
All Rocket M5 radios must have the same firmware version to connect with each other. This means every time a new rover is developed, all the old rovers' radios will have to have their firmware updated to match the version of the newest antenna. Additionally, certain older Rocket radios use firmware with the "**XM**" designation, while newer Rocket radios use firmware labeled "**XW**". Before updating a radio's firmware, check which designation that radio will need to ensure incompatible firmware is not uploaded.

Rocket radios can be configured from a browser by typing their IP address into the address bar, then logging in with a username and password. The default IP address is **192.168.1.20**. If a radio is not showing up, you can use the command `arp -a` in Windows to list all IP addresses on the current network and figure out which IP address it is. Of course, new radios should be assigned a unique IP address during configuration.

### Base Station
IP Address: **192.168.1.21**

Firmware Type: **XM**

Radio Name: **Rocket - Base Station**


### Phoenix
IP Address: **192.168.1.20**

Firmware Type: **XM**

Radio Name: **Rocket - Phoenix**


### Scarab
IP Address: **192.168.1.22**

Firmware Type: **XW**

Radio Name: **Rocket - Scarab**


### Static IP Setup - Mac OSX

When configuring a static IP for a computer, make sure that you have first checked to see if the IP is free and update the "Networking Configuration" spreadsheet in CyBox. 

Open `System Preferences -> Network` and select your ethernet adapter on the left interfaces list.

Configure the interface with the following settings:

`Configure IPv4: Manually` \
`IP Address: 192.168.1.x` \
`Subnet Mask: 255.255.255.0` \
`Router: 192.168.1.1` 

You may need to either restart your computer or disable and enable your network adapter for the changes to take effect.

### Static IP Setup - Windows 10

When configuring a static IP for a computer, make sure that you have first checked to see if the IP is free and update the "Networking Configuration" spreadsheet in CyBox. 

Open `Settings -> Network & Internet -> Ethernet` and select your ethernet adapter from the list.

Scroll down and select the Edit IP Assignment under `IP Settings` 

Change from `Automatic (DHCP)` to `Manual`

Toggle IPv4 to on

Configure the interface with the following settings:

`IP Address: 192.168.1.x` \
`Subnet prefix length: 255.255.255.0` \
`Gateway: 192.168.1.1` 


You may need to either restart your computer or disable and enable your network adapter for the changes to take effect.

When configuring a static IP for a computer, make sure that you have first checked to see if the IP is free and update the "Networking Configuration" spreadsheet in CyBox. 

## Power Requirements
The Rocket M5 radio receives power via the Ethernet port, using pins 4 and 5 for V+ and pins 7 and 8 for GND. The radio receives passive power over Ethernet (PoE), so [power can be supplied directly at 10.5V-25V](http://dl.ubnt.com/wiki/UBNT-AOS_prod-specs-gen_5.pdf) with no additional circuitry. A fully charged 6S LiPo battery outputs 25.2V, so any slightly-less-than-fully-charged MAVRIC battery is capable of powering the Rocket M5. For safety, a voltage regulator can be used to ensure the radio will never be overvolted. To avoid unexpected behavior, the voltage should be set to something  just below the batteries minimum voltage.

### Base Station
A custom splitter cable or a PoE injector block can be used to provide the Rocket M5 with passive PoE. The injector requires 120V AC from an outlet, which is acceptable for lab testing or operating the rover from a trailer, ubt is not ideal for testing when the base station must be mobile. In such a testing situation, a custom splitter cable can be used to power the Rocket M5 off a 6S Systems LiPo battery. The radio is powered directly from the LiPo battery, so care must be taken not to exceed the radio's input voltage.

### Phoenix
A custom splitter cable is used to provide the Rocket M5 with passive PoE.

### Scarab
A Ubiquiti active PoE to passive PoE adapter is used to power the Rocket M5. Active PoE is provided from the network switch to devices that request it. The Ubiquiti adapter requests PoE from the network switch and converts it into the passive PoE that the Rocket M5 is expecting. This allows the Rocket M5 to operate off a single Ethernet cable, requiring no custom splitter cables.
