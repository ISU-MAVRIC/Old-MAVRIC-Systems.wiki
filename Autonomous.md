# Table of Contents
 * [Overview](#overview)
   * [Structure](#structure)

# Overview
## Structure
![autonomous_flowchart](https://github.com/m2i/MAVRIC-Electrical/blob/master/Control%20Systems/autonomous_flowchart.png)

The autonomous mode operates as a ROS publisher node, with a code structure modeled after the above flowchart. It receives data from external sensors and the base station, performs some calculations, then outputs a command string to the drivetrain ROS subscriber node. It is designed to drive the rover to a series of GPS coordinates provided by the base station.

The program flows according to this format:
 * Receive data from sensors, GPS, base station
 * Perform calculations based on data
 * Pass calculations to PID controllers
 * Publish PID controller outputs to the drivetrain ROS node

In other words, all data collection should be performed first, followed by data manipulation, etc.

## Data Formats
The autonomous receives GPS data from the GPS HAT ** via the gps.py ** module. It also requests a