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
TODO issue 31 and 23
### Three-Way Valve Failures
TODO issue 31
### Testing Software
From there, there are a few [testing programs](https://github.com/airpartners/logger/tree/master/test) you can use to iteratively debug each component of the system, from the serial connection to the component itself. If you are truly stuck and have exhausted manual testing and consulting the manual, reach out to Scott about getting in touch with external contacts.

