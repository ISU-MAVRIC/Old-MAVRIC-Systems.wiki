# Table of Contents
 * [Overview](#overview)
   * [Structure](#structure)
   * [Data Formats and Assumptions](#data-formats-and-assumptions)

 * [System-specific Information](#system-specific-information)
   * [GPS Navigation](#gps-navigation)

# Overview
## Structure
![autonomous_flowchart](https://github.com/m2i/MAVRIC-Electrical/blob/master/Control%20Systems/autonomous_flowchart.png)

The autonomous mode operates as a ROS publisher node, with a code structure modeled after the above flowchart. It receives data from external sensors and the base station, performs some calculations, then outputs command strings to control the rover's subsystems. As of now, it is designed to drive the rover to a series of GPS coordinates provided by the base station.

The program flows according to this format:
 * Receive data from sensors, base station
 * Perform calculations based on data
 * Pass calculations to PID controllers
 * Publish PID controller outputs to ROS

In other words, all data collection should be performed first, followed by data manipulation, etc.

## Data Formats and Assumptions
The autonomous receives GPS data from the GPS HAT ** via the gps.py ** module. It requests a latitude-longitude pair in `signed decimal degrees` from the base station every time it arrives at its previous GPS target.
The rover's current heading and bearing to its target are calculated in `clockwise degrees`, then converted to `counterclockwise degrees` to adhere to the right-hand-rule. Distances are expressed in `meters` whenever possible.

# System-specific Information
## GPS Navigation