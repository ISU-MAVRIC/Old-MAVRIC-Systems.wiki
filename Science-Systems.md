# Table of Contents
 - [Definition/Bounds](#definitionbounds)
 - [Ownership](#ownership)
 - [Research](#research)
 - (add items as needed)

# Definition/Bounds
The science system

# Research

## Science Instruments
We worked on integrating the different sensors from the science team and get them so they will output information to the Pis. We got analog feedback from the Enviro pHAT that allowed us to get the voltage that was flowing through it at the time. We also found libraries and set up a code so that when we do get access to the temperature sensor we would quickly and efficiently be able to incorporate it into the system.

We learned a lot by working with these sensors and figuring out the best way to get information from them and how we want it to be outputting. 

For the Enviro pHAT we used [this link](https://learn.pimoroni.com/tutorial/sandyj/getting-started-with-enviro-phat) to find all sorts of code that we can use to get any of the information we would need and get it to nicely output to the Pi. 

For the DS18B20 temp sensor we found [this link](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-11-ds18b20-temperature-sensing?view=all) that explains the setup and code to use to get feedback from the sensor. This code was implemented and we were able to get a stable and sensible output from the temperature sensor which was printed with a python script allowing to easy access for integrating this sensor in the future with ROS throughout the rest of the rover. An image of the running script and output can be found at the following link: https://photos.app.goo.gl/dUdCR5XWt5jXEblL2