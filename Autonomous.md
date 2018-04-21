# Table of Contents
 * [Overview](#overview)
   * [Structure](#structure)
   * [Data Formats and Assumptions](#data-formats-and-assumptions)

 * [System-specific Information](#system-specific-information)
   * [GPS Navigation](#gps-navigation)
   * [Computer Vision](#computer-vision)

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
The autonomous manipulates GPS coordinates as latitude-longitude pairs in `signed decimal degrees`. The rover's current heading and bearing to its target are calculated in `clockwise degrees relative to true north`, then converted to `counterclockwise degrees` to adhere to the right-hand-rule. Distances are expressed in `meters` whenever possible. Time is expressed in `seconds`.

# System-specific Information
## GPS Navigation
The rover receives GPS position data from the GPS HAT ** via the gps.py ** module. It also requests a latitude-longitude pair from the base station every time it arrives at its previous GPS target (i.e. every time it finishes moving to a waypoint). The autonomous takes these two GPS points and, based on the WGS-84 ellipsoid model of Earth, solves the inverse geodesic and expresses its length as the `linear_error` in meters. This process is used to ensure maximum accuracy; GPS will be the primary navigation method, so it must be as accurate as we can manage.

The rover also receives heading data from the GPS HAT **. Heading is calculated internally by the HAT based on the HAT's change in GPS position, so it is only valid while the rover is moving. Based on preliminary tests, the HAT must move approximately five meters before the heading is accurate. The autonomous takes this heading and the two GPS points and, based on a spherical Earth model, uses trigonometry to determine the bearing to the target point. This angle is expressed as the`angular_error` in counterclockwise degrees.

The values `linear_error` and `angular_error` are passed to two separate PID controllers tuned to try and minimize these values. The outputs of these PID controllers are summed and published to ROS as a command string for the drivetrain subscriber node.

## Computer Vision
The URC challenge guidelines describe a computer vision portion of the autonomous. While this implementation does not support a computer vision interface, it may be added in the future.
