# Hardware Overview
This page covers basic information about the hardware we are currently using with the sensor box. This includes general information about each of the components we use and specifics about the current status of each box.

## Overall System
The sensor box system includes a [raspberry pi](https://github.com/airpartners/logger/wiki/hardware-overview#raspberry-pi), an [MCPC particle counter](https://github.com/airpartners/logger/wiki/hardware-overview#MCPC), and a [motor controller with connected three-way valve](https://github.com/airpartners/logger/wiki/hardware-overview#motor-controller). The block diagram below provides a general illustration of how each of the components receive power and signal.

![system block diagram](https://github.com/airpartners/logger/blob/master/images/diagrams/hardware-components.jpg)

When stored in a box and deployed in the field, it might look something like this (note that the MCPC is in the box on top and the raspberry pi and valve are in the box below.

![sensor box overall setup](https://github.com/airpartners/logger/blob/master/images/photos/overall_setup.JPG)

## Components
### Raspberry Pi
Both sensor boxes use a  Raspberry Pi 2 Model B with Raspbian buster. Their login details are available in this [document](https://docs.google.com/document/d/1njFb1QFZ62jWAXV00XRzt5vZCRQDa_PW3KYcA1t3EAE/edit?usp=sharing), which should be accessible to any member of the air partners google drive.

### Motor Controller
Both boards use the BS1010 board by Peter Norberg Consulting. While the organization no longer exists and the website is no longer available, we have this [documentation](https://drive.google.com/file/d/10m2YmRpfCjHfoIVr7AgrPIBy6qJceiNQ/view?usp=sharing) for the board. This [folder](https://drive.google.com/file/d/1ZFJOA9pqZtoaNlTyxmYGY-dxe52Six3E/view?usp=sharing) contains some test code in Visual Basic and additional data. 

### MCPC
We have [this manual](https://drive.google.com/file/d/1SEZQxQ8lscoIVZOBdvK0lwJb1oB6gX-C/view?usp=sharing) for the particle counter within each box. 

## Current State (as of Dec 2020)
### Sensor Box 1 
Sensor box 1 was having some motor-controller related failures that we were able to solve by swapping the motor controller board with the board from sensor box 2, at which point we started to see the [sensor box 2 resetting failure](https://github.com/airpartners/logger/issues/1). It does have a PiJuice UPS which is useful for soft shutdown.

### Sensor Box 2
Sensor box 2 has some motor controller related failures (see the associated [GitHub issue](https://github.com/airpartners/logger/issues/2)) and still needs a pijuice UPS (buy it [here](https://www.digikey.com/en/products/detail/pi-supply/PIS-0212/8136038?s=N4IgjCBcoLQdIDGUAuAnArgUwDQgPZQDa4AnGAAwgC6AvrXgEzEgAKAkgMowWNjN0gA)). 

### Both
Both boxes have issues involving their individual motor controllers and MCPC logging failures. Furthermore, both boxes could benefit from additional power management, wire/port consolidation, and additional testing. See some of the [next steps](https://github.com/airpartners/logger/wiki/next-steps) for additional details. 