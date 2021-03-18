# Hardware Overview
This page covers basic information about the hardware we are currently using with the logger. This includes general information about each of the components we use and specifics about the current status of the hardware we have.

## Overall System
The sensor box system includes a [raspberry pi](https://github.com/airpartners/logger/wiki/hardware-overview#raspberry-pi), an [MCPC particle counter](https://github.com/airpartners/logger/wiki/hardware-overview#MCPC), and a [motor controller with connected three-way valve](https://github.com/airpartners/logger/wiki/hardware-overview#motor-controller-and-valve). The block diagram below provides a general illustration of how each of the components receive power and signal.

![system block diagram](https://github.com/airpartners/logger/blob/master/images/diagrams/hardware-components.jpg)

When stored in a box and deployed in the field, it might look something like this (note that the MCPC is in the box on top and the raspberry pi and valve are in the box below.

![sensor box overall setup](https://github.com/airpartners/logger/blob/master/images/photos/overall_setup.JPG)

## Components
### Raspberry Pi
We currently use a Raspberry Pi 2 Model B with Raspbian buster. Their login details are available in this [document](https://docs.google.com/document/d/1njFb1QFZ62jWAXV00XRzt5vZCRQDa_PW3KYcA1t3EAE/edit?usp=sharing), which should be accessible to any member of the air partners google drive. The [[provisioning]] and [[runbook]] sections of this wiki provide additional insight into how to connect to and run code on the raspberry pi. The raspberry pi should also have a [PiJuice UPS]](https://github.com/airpartners/logger/wiki/provisioning#setup-and-configure-pijuice-service) installed on it to allow for soft shutdown in the case of a power failure.

The image below shows the Raspberry Pi (without the UPS) with its connections labeled.

![sensor box overall setup](https://github.com/airpartners/logger/blob/master/images/photos/raspi_connections.JPG)

### Motor Controller and Valve
We currently use a controller by Peter Norberg Consulting and its associated three-way valve motor. While the organization no longer exists and the website is no longer available, we have this [documentation](https://drive.google.com/file/d/10m2YmRpfCjHfoIVr7AgrPIBy6qJceiNQ/view?usp=sharing) for the board. This [folder](https://drive.google.com/file/d/1ZFJOA9pqZtoaNlTyxmYGY-dxe52Six3E/view?usp=sharing) contains some test code in Visual Basic and additional data. The picture below shows the BS1010 with its connections labeled.

![sensor box overall setup](https://github.com/airpartners/logger/blob/master/images/photos/bs1010_connections.JPG)

The three-way valve contains a small dial which moves based on the motor position and also has two limit switches on it to provide the raspberry pi and motor controller board with information about the absolute position of the motor at a given time. the image below shows a (very rough) picture of the three-way valve with its connections labeled.

![three-way valve overall setup](https://github.com/airpartners/logger/blob/master/images/photos/valve_connections.JPG)

### MCPC
We have [this manual](https://drive.google.com/file/d/1SEZQxQ8lscoIVZOBdvK0lwJb1oB6gX-C/view?usp=sharing) for the particle counter within each box. The MCPC is very fragile and sensitive. It has both its own onboard logging to an SD card and it sends data back to the raspberry pi over serial. The diagram below shows the MCPC with its connection labeled.

![three-way valve overall setup](https://github.com/airpartners/logger/blob/master/images/photos/mcpc_connections.JPG)

## Current State (as of March 2021)
We currently have one complete sensor box (with MCPC, BS1010, valve, and raspberry pi) deployed in the field. We also have a variety of components in the air partners lab that we need to validate and prepare so that we can have a second sensor box. See [issue 37](https://github.com/airpartners/logger/issues/37) for additional context and updates.