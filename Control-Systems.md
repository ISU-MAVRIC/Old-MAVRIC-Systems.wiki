# Table of Contents
 - [Definition/Bounds](#definitionbounds)
 - [Ownership](#ownership)
 - [Research](#research)
 - (add items as needed)

# Definition/Bounds
Control Systems are the methods used to achieve some desired physical result, based on logical input. I.e. Control systems get from something like 'go forward at a speed of x' to the actual control signals that go to the motor controllers. This includes any safety/protection systems - such as to prevent the motors from shorting out from too much acceleration, as well as making the system human controllable (avoiding sudden jerks and such).

# Ownership
The control systems domain is owned by Jefferson O'Brien (@jeffo10).

# Research

# Arm Controls
The arm is planned to be designed as a 3-axis robotic arm with 2 of the joints acting to control the arm's distance from the rover and height in relation to it. The last joint acts to rotate the arm to provide the arm with 3 dimensional motion. In order to control these, a scheme has been devised where we will provide the inputs to the system in the form of rectangular coordinates which will be utilized as cylindrical coordinates within the code. Once the initial cylindrical coordinates have been determined, we will be able to immediately use the angle given to determine where the last joint at the base of the arm needs to rotate it to. For the r and z we will utilize reverse kinematics to calculate how much the first 2 joints must be manipulated to get them to the desired coordinates. By writing the program this way and integrating it with ROS, we will be able to implement software limits on the arm travel so as to avoid have issues with the arm hitting the robot or itself. Lastly, by providing the system input as rectangular coordinates we hope to use a more intuitive control system with the arm translating in a parallel fashion to the x, y, and z axes which will happen due to the reverse kinematics code and our planned input system of a flight control stick. In doing this planning we have learned a lot related to the difficulty of designing effective reverse kinematics code and also for how to implement a new function as a ROSCORE service so that it can be controlled easily from the base station.

## PID
PID controllers are very common throughout many different industries due to the simple philosophy behind them. PID stands for Proportional Integral Derivative. Basically it just breaks the controller into these three parts and then sums the results. These controllers are usually designed in the Laplace domain using the root locus philosophy. You may be familiar with the Laplace domain if you have taken a differential equations class (where they make you solve it by changing the variable to s using tables). Another way these controllers can be designed is in the frequency domain using Bode plots but we will not be using this as it requires a deeper understanding of the theory.

![PID Block Diagram](https://github.com/m2i/MAVRIC-Electrical/raw/master/Control%20Systems/PIDBlockDiagram.png)

## P (Proportional)
This part of the controller works by multiplying the Error by Kp. 

## I (Integral)
This part of the controller works by integrating the Error and then multiplying it by Ki.

## D (Derivative)
This part of the controller works by multiplying the derivative of the Error by Kd. 

## Results
Note that Kp, Ki, and Kd are just regular numbers. Integrating and taking the derivative of the Error may sound complicated but really they are just basic math. The integral is just summing the Error over time and the derivative is just the rate of change of the error. By changing these three numbers you can drastically change how your system responds. Also you don't always want or need all three components. PI controllers (Kd=0) are the most commonly used.