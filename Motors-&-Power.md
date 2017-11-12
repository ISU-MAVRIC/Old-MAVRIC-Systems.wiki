 Table of Contents
 - [Definition/Bounds](#definitionbounds)
 - [Ownership](#ownership)
 - [Research](#research)
   - (add items as needed)
 - (add items as needed)

# Definition/Bounds
Motors: We plan to use brushless motors, which may require external control. Additionally, they may have unique power characteristics. The torque of our motors under different conditions and their current capacity will inform the control systems design.
Power: The Rover will need to provide consistent power to its systems (wheels, arm, science, control). To facilitate this, we will need power supplies and regulators to supply power to the systems that use different voltages. The motor power lines will probably be electrically noisy due to the load of the motors, and this may affect power supply selection.

# Ownership
The motors & power domain is owned by Jake Raymer (@jraymer1).

# Research
Instead of using brushless motors we are now using brushed motors. The specific drive motors selected by the mechanical team are the AndyMark 9015 DC Motors. The performance curve for these specific motors can be found [here](http://files.andymark.com/CCL-9015-motor-curve-am-0912.pdf). While there were many websites I used to develop a basic understanding of electrical systems and how motors perform the one that was most helpful was for robotics hobbyist and called [RobotShop.com](http://www.robotshop.com/blog/en/drive-motor-sizing-tutorial-3661).

The motor controllers that we are planning on using max out at 60amps while our motors stall at 63.745amps. So since we will not be running our motors at stall speed, our motor controllers will be able to handle the current our motors need.