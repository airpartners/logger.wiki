# Runbook
The goal of this guide is to provide background and steps for running, maintaining, and fixing loggers in the field.

The main interface for the loggers is a Raspberry Pi, so familiarity with Linux will be helpful.
The internet has a lot of available resources for learning about Linux/Unix-like systems, but these resources might be a nice start if you're unsure:
- a brief overview of various linux/unix tools and concepts from the Raspberry Pi foundation: <https://www.raspberrypi.org/documentation/linux/>
- a longer, more thorough (if slightly dated) introduction to unix: <http://www.ee.surrey.ac.uk/Teaching/Unix/>

## Powering the Components

1. Plug the smaller Brechtel-provided power supply directly into the MCPC. It should power on immediately and start warming up.
2. Plug the larger power supply into the wire harness. The Raspberry Pi and motor controller should light up. The Raspberry Pi should show two lights, one a constant red and another intermediately-flickering green.
3. Once the Raspberry Pi completes its boot cycle and starts the logging program, you should hear the 3-way valve click as it "homes" on the limit switches (driving the valve until it hits a hard stop). You should see the valve move and hear an audible "click" as it presses one of the switches. This should only happen _once_, after the Raspberry Pi has booted.

## Connecting to the Raspberry Pi

This is a Raspberry Pi, so you have a variety of options for connecting - you can plug a monitor and keyboard in directly, SSH into it if connected to a network (or after configuring your laptop). For quick and portable access however, I'd recommend using a _serial console cable_. This is a usb dongle that you plug your laptop and the header pins of the Pi, giving you a shell prompt just like connecting to a monitor/keyboard or using SSH.

To setup the Adafruit console cable, [follow their guide](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-5-using-a-console-cable). Take special care to _not connect the red lead_, as the Raspberry Pi's in our kits have their own power supply. 

If setup is complete, run the following to connect:
```
sudo screen /dev/ttyUSB0 115200
```
Once connected, provide the default username and password. You should end up at the standard command line prompt:
```shell
pi@raspberrypi:~$
```

## Accessing Logged Data

The logged sensor data is written to csv files on the Raspberry Pi's microSD card. That location is [configured with the `SAVE_FILE` parameter](#configuring-the-logging-program) and is in the home folder by default (`/home/pi/ade-logger/data.csv`, which is equivalent to `~/ade-logger/data.csv`). Over time, the sensor data is written to multiple files, all prepended with the `data` prefix and ending with the `.csv` suffix.

Right now, the easiest way to copy these files to your computer is to:
- insert the microSD card of the Pi into your computer and copy files from the "root" drive (this should work in MacOS/Linux just fine, but probably needs some more configuration in Windows to read the drive partition)
- plug a USB drive into the Pi and copy them over while [logged into the Pi](#connecting-to-the-raspberry-pi).

## Checking the Date/Time

Because we will be logging timestamps from the raspberry pi, we might want to confirm that the date and time match expected values and/or determine what the current values are and change them in postprocessing accordingly. To display the current date and time, use the following command:
```
date
```
If the date is incorrect, use the following command to set the date and time (but fill in the current date and time). Be careful doing this if you are working directly on a logger that is in the field so that you don't overwrite any processes or timestamps.
```
sudo date -s "Thu Aug  9 21:31:26 UTC 2012"
```

## Configuring the Logging Program

All of the parameters for the logging program are set through environment variables. When the program is started through `systemd`, these variables are loaded from the text file `/boot/logger.env`. You can edit this file directly while [logged into the Pi](#connecting-to-the-raspberry-pi), or by inserting the Pi's microSD card into another computer and editing the `logger.env` file on the `boot` drive.

There are some rules for editing this file:
- don't rename or move it
- variables are set in the format `KEY=VALUE`, with no spaces
- comments should start with `#` on a new line

### Required Parameters
The following variables _must_ be set for the script to run:
- `MCPC_PORT`: the serial port for the MCPC
- `VALVE_PORT`: the serial port for the 3-way valve controller

### Optional Parameters
The following variables have default values and _may_ be overridden:
- `MCPC_BAUD`: the baud rate to use for the MCPC
- `VALVE_BAUD`: the baud rate to use for the 3-way valve motor controller
- `VALVE_PERIOD`: the length of time, in seconds, to spend at each valve position
- `SAMPLING_PERIOD`: the length of time, in seconds, to wait between readings of the MCPC
- `SAVE_FILE`: the location to use to save logged data

## Running the Logging Program

The script is configured to run after booting with `systemd`, so it is managed with the `systemctl` command as `logger` or `logger.service`. If you'd like to learn more about `systemd`, the Raspberry Pi organization's learning site has [a nice brief overview](https://www.raspberrypi.org/documentation/linux/usage/systemd.md) and links to more resources. Running the program through systemd is the best way to debug the program as it will be run in the field, but you can also [run the program directly](#running-the-logging-program-directly). 

To check the current status of the program:
```shell
sudo systemctl status logger
```

To stop the program (it will still start automatically at the next boot):
```shell
sudo systemctl stop logger
```

To start the program (this is also independent of starting at boot):
```shell
sudo systemctl start logger
```

To turn off the automatic starting on boot:
```shell
sudo systemctl disable logger
```

To turn on the automatic starting on boot:
```shell
sudo systemctl enable logger
```

### Monitoring the Logging Program Output

The logging program periodically outputs information and errors, and is the quickest way to start debugging an issue with the program. Because the program is run with `systemd`, this output can be viewed with the `journalctl` command:

To view past output of the `logger` program:
```shell
journalctl -u logger
```

To view a live feed of the program's output, include the `-f/--follow` option:
```shell
journalctl -f -u logger
```

### Running the Logging Program Directly

1. `cd` into the folder that the script is located in - it should be something like `~/ade-logger/`
2. Set the correct environment variables - there are two recommended ways to do this:
  - set them in your current shell: for `bash` (the default shell for the Raspberry Pi, MacOS, and Ubuntu), use the `export` command:
    ```shell
    export \
    VALVE_PORT=/dev/example \
    MCPC_PORT=foo \
    SAVE_FILE=/home/pi/debug.csv
    ```
  - pull them from a `.env` file like the one used by the `systemd` service. One way to do this is the somewhat verbose:
  ```shell
  export $(grep -v '^#' logger.env | xargs)
  ``` 

### Connecting the Raspberry Pi to the Internet
If you need to connect the raspberry pi to the internet (for operations such as sending and receiving data files, pulling down code and pushing new code to git, etc.) and have already set up the USB wifi dongle (as part of [Provisioning](https://github.com/airpartners/logger/wiki/provisioning#connect-to-network), you can connect to a new network with the following steps:

First, check that the network you want to connect to. adding the SSID and password to the wpa_supplicant configuration file by calling 
```shell
sudo iw dev wlan0 scan | grep SSID
```
Then, open the wpa_supplicant file in your editor of choice (vim shown here)
```shell
sudo vim /etc/wpa_supplicant/wpa_supplicant.conf
```

Add the network details to the very bottom of the file in the following format:
```shell
network={
    ssid="POPULATE_SSID_HERE"
    psk="POPULATE_PASSWORD_HERE"
}
```
### Additional Resources
In addition to the information here, consult the [troubleshooting](https://github.com/airpartners/logger/wiki/troubleshooting) page for additional insight on common failures and debugging techniques,
and reference the [hardware overview](https://github.com/airpartners/logger/wiki/hardware-overview) and [software overview](https://github.com/airpartners/logger/wiki/software-overview) pages for additional general context.