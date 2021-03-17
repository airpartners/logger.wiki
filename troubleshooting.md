# Troubleshooting
This page contains guidance about common failures and debugging techniques for the sensor box hardware and software.

## Common Failures
### Raspberry Pi does not respond/3-way valve never homes

The Raspberry Pi has probably failed to start correctly for one reason or another. Try each of these steps, in order, checking for results after each one:

1. Try removing the power, waiting briefly, and plugging the power back in.
2. Remove the power, remove the microSD card, reinsert the microSD card, and plug power back in.
3. Connect the serial cable and check for any output.
4. Connect a monitor and keyboard and check for any output.
5. Replace the microSD card with a new bootable image.

### Raspberry Pi boots but valve does not home

If the valve does not home but the Raspberry Pi _does boot correctly_, there is potentially a problem with the logging program or the wiring/connection of the motor controller (see [Logging Program Fails](#logging-program-fails)). Try starting the logging program manually after the Raspberry Pi boots up.

### 3-way valve does not stop homing/homes repeatedly

The program homes the 3-way valve every time it starts, so this probably means that the program is failing repeatedly (see [Logging Program Fails](#logging-program-fails)).

### Logging Program Fails

In this case the Python script is repeatedly failing for one reason or another. This is most likely due to a serial communication error - the MCPC or motor controller may not be connected, the connections may be misconfigured, or they may not be responding. See [Connecting to the Raspberry Pi](#connecting-to-the-raspberry-pi) and [Configuring Component Serial Connections](provisioning#connect-to-serial-devices), and [Monitoring the Logging Program Output](#monitoring-the-logging-program-output).

To see the output of the logging program, you can check if its running using `sudo systemctl status logger`. If it is running, run `journalctl -f -u logger` to see the current output. This should provide some insight into what particular line is failing (for example, if there is a limit switch error, the valve may just constantly reset). 

## Debugging Techniques
### MCPC Failures
The MCPC requires 12 Volts of power (it can either have a dedicated power supply or share a power rail with the Three-Way Valve motor controller), and it should also have a serial output that you can use an adapter cable to get from serial to USB for interfacing with the Raspberry Pi. It should also have onboard logging to a local MicroSD card. Be sure to validate all of these connections appear as expected (serial to adapter to Raspi, and 12 Volts to power) if the MCPC is not responding.

Most resolved MCPC failures encountered so far are due to a mismatch in the MCPC settings and the expectations in the program. To access the settings, long press on the circular knob on the MCPC below the display to view the settings (see [hardware overview](https://github.com/airpartners/logger/wiki/hardware-overview) for additional diagrams and documentation), and turn the dial to configure whether or not to send data over serial, whether or not to save data to the SD card, the baudrate of the serial interface, and more. 

### Three-Way Valve Failures
The three-way valve motor controller board requires a serial connection to the Raspberry Pi (with an an adapter cable to get from serial to USB), 12 Volts of power, and connections to the motor itself and the limit switches mounted on the motor. Be sure to validate these connections to the motor controller board and to the motor itself. See [hardware overview](https://github.com/airpartners/logger/wiki/hardware-overview) for additional diagrams and documentation).

Most resolved three-way valve failures encountered so far are due to faulty hardware. The limit switches, motor controller board, and actual motor can all fail. The [testing programs](https://github.com/airpartners/logger/tree/master/test) contain specific programs to isolate each individual component to validate that it is still working as expected. Testing with known good hardware (if available) also provides a quick way to check if a component need replacement.

### Testing Software
From there, there are a few [testing programs](https://github.com/airpartners/logger/tree/master/test) you can use to iteratively debug each component of the system, from the serial connection to the component itself. When running test code, be sure that you know what the status of the systemd process is, and if you are trying to do an isolated test, be sure to call `sudo systemctl stop logger` first to stop the existing process. The [testing section of the software overview page](https://github.com/airpartners/logger/wiki/software-overview/#test-scripts) contains additional information about existing tests and strategies for using them.

If you are truly stuck and have exhausted manual testing and consulting the manual, reach out to Scott about getting in touch with external contacts.

