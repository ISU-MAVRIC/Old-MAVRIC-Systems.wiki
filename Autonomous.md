# Table of Contents
 * [Overview](#overview)

# Overview
The autonomous mode operates as a ROS publisher node, with a code structure modeled after the above flowchart. It receives data from external sensors and the base station, performs some calculations, then outputs a command string to the drivetrain ROS subscriber node.

The program flow is loosely as follows: 
 *Receive data from sensors, GPS, base station 
 *Perform calculations based on data 
 *Pass calculations to PID controllers 
 *Publish PID controller outputs to the drivetrain ROS node 

