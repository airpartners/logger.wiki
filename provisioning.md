# Provisioning

This is meant to be a guide to setup a Raspberry Pi from scratch as a new logger system. Reading through the [[runbook]] is probably best before starting this. Just as is mentioned there, familiarity with Linux will be helpful in starting this.

## Backing up to and restoring from an ISO file

You can create an ISO file from the microsd card, allowing you to backup and restore a system as easily as [the first step in the provisioning process](#flash-raspbian-image).

This article covers how to do it: <https://raspberrytips.com/backup-raspberry-pi/#Create_an_image_of_the_SD_card>

As mentioned in [Issue 15](https://github.com/airpartners/logger/issues/15), we should figure out how to "shrink" the partitions, making the resulting ISO much smaller. This is what the RPi foundation does for the base images they distribute.

## Notes on using the RPi/Sensor Box

- To start the RPi, plug it in to power
- To stop it, log in and run `sudo shutdown -h now`. Once it stops, unplug the power.
- To restart it, log in and run `sudo reboot now`

## The Process

1. [Flash Raspbian image](#flash-raspbian-image)
2. [Add data partition](#add-data-partition)
3. [Prep login options](#prep-login-options)
4. [Boot, connect, and login](#boot-connect-and-login)
5. [Set locale](#set-locale)
6. [Mount data partition](#mount-data-partition)
7. [Connect to network](#connect-to-network)
8. [Install dependencies](#install-dependencies)
9. [Clone repository](#clone-repository)
10. [Connect to serial devices](#connect-to-serial-devices)
11. [Install systemd service and run](#install-systemd-service-and-run)
12. [Setup and configure pijuice service](#setup-and-configure-pijuice-service)

### Flash Raspbian image

1. Download Raspberry Pi OS/Raspbian from [here](https://www.raspberrypi.org/downloads/raspberry-pi-os/). You'll want the "Lite" version (this is a smaller more minimal image).
2. "Flash" the iso file you downloaded onto the microSD card - you can use a program like [`etcher`](https://www.balena.io/etcher/) for this.

### Add data partition

Before we start up the Raspberry Pi for the first time, we'll need to modify the microSD card to add a new `data` partition so we can easily access the logged data from other computers.

_Aside:_
This is theoretically possible to do at any point after the first boot, but I've had some trouble with it. I think the RPi assumes the partitions are fixed in size and space after it boots up the first time, and resizing and adding a new partition confuses it enough that it doesn't boot successfully. This might have something to do with how the partition UUIDs in `fstab` are created. If you're bored, you could look into this more!

_Additional aside:_
This could all be avoided by having the RPi write data to a flash drive - I wasn't able to find an easy solution for automatically finding, mounting, and accessing a flash drive though. The other option would be to only mount a _specific_ flash drive on boot, similar to how the `data` partition is mounted.

#### Rationale

_If you aren't familiar with hard drives, partitions, or filesystems (or you'd like a refresher) this is for you!_

Hard drives are usually divided up into groups called _partitions_. Each partition can be _formatted_ with a different _filesystem_, which have different features and compatibility across operating systems. When you plug in a hard drive to your computer, you'll usually see all of the partitions on that hard drive appear as separate disks (on a windows computer, for example, what is listed as the `C:\` drive is actually the main windows partition on your hard drive, probably formatted with a filesystem called `NTFS`). In unix operating systems, partitions from hard drives can be _mounted_ so they appear as directories within other partitions.

The Raspbian iso file, and a microSD card flashed with it, usually has two partitions, `boot` and `rootfs`. The `boot` partition contains some configuration and scripts needed to start the computer - as part of the boot process it mounts the `rootfs` partition at `/`, which contains all of the files and programs for running the computer. It also mounts the `boot` partition as `/boot`, _inside_ of where the `rootfs` partition is mounted. Whenever you read or write a file in `/boot`, it is actually reading and writing from the `boot` partition on the microSD card.

Why does this matter? It mostly comes down to different filesystems not being compatible across operating systems.

Some common filesystems are:
- `NTFS`, created and used by Microsoft. Linux can read/write to it, MacOS can read-only.
- `HFS`, `HFS+`, created and used by Apple. Not natively supported by Windows or Linux.
- `ext4`, often the default filesystem for Linux systems. Not natively supported by Windows or MacOS.
- `FAT`, `FAT12`, `FAT16`, `FAT32`, an ancient (and limited) format supported by everything. Often used with flash drives.

Various commercial/paid drivers also exist for Windows and MacOS.

In the case of the Raspberry Pi, the `boot` partition is formatted with `FAT`, and the `rootfs` partition is formatted with `ext4`. This means that the `boot` partition can be read from and written to by pretty much every OS, but the `rootfs` cannot. Formatting `rootfs` as `FAT` is problematic. While we could write the logged data to the `boot` partition, it is _very_ small and contains a lot of "delicate" files that we don't want modified. So, we're going to create another `FAT` partition to hold the data.

#### Actually doing it

There are many ways to edit and create partitions on modern computers - Windows, MacOS, and Linux distributions have built-in tools for it. I'm not going to cover how to do it for each system, but there are plenty of guides out there [on the internet](https://www.wikihow.com/Create-a-Partition).

Your goals are to:
- make sure you're editing the microSD card, not the hard drive of your computer!
- add a partition at _the end of the microSD card_, using some of the free space leftover after flashing.
- make the partition big enough to all the potential logged data, e.g. `>= 1GB`
- format the partition as `FAT`, so any computer can read and write to it

_NOTE: Once you've created the partition, the RPi still won't know to where to mount it so you can write and read files to it. That process is covered in [Mount data partition](#mount-data-partition)._

##### In pictures

_Note: partition widths are not to scale!_

_Other note: the sizes here don't matter that much - a 16GB microSD card is definitely more than enough for everything._

When you first flash a 16GB microSD card with Raspbian, the partitions look something like this:
```
+-------+-------------+------------------+----------------------------+
|       |             |                  |                            |
| free  |    boot     |     rootfs       |         free               |
| space |             |                  |         space              |
|       |    268MB    |      1.6GB       |                            |
| 4.2MB |     FAT     |      ext4        |         14.2GB             |
|       |             |                  |                            |
+-------+-------------+------------------+----------------------------+
```

Normally when the RPi boots for the first time it resizes the `rootfs` partition to fill the remaining space, making the partitions look something like this:
```
+-------+-------------+-----------------------------------------------+
|       |             |                                               |
| free  |    boot     |                 rootfs                        |
| space |             |                                               |
|       |    268MB    |                 15.8GB                        |
| 4.2MB |     FAT     |                  ext4                         |
|       |             |                                               |
+-------+-------------+-----------------------------------------------+
```

Instead, we want to add our `data` partition to the microSD card _before_ it takes up the remaining space.

**NOTE: We want to add the `data` partition at the _end_ of the available free space - partitions _need to be continuous_. Otherwise, the RPi won't be able to grow `rootfs` at all, and potentially won't have any extra space on the main filesystem.**

After a 5GB partition named `data` and formatted with `FAT` is created, but before the RPi boots for the first time, it'll look something like this:
```
+-------+-------------+------------------+-----------+----------------+
|       |             |                  |           |                |
| free  |    boot     |      rootfs      |   free    |      data      |
| space |             |                  |   space   |                |
|       |    268MB    |       1.6GB      |           |      5GB       |
| 4.2MB |     FAT     |       ext4       |   9.2GB   |      FAT       |
|       |             |                  |           |                |
+-------+-------------+------------------+-----------+----------------+
```

And after it boots for the first time (and the final format of the microSD card):
```
+-------+-------------+------------------------------+----------------+
|       |             |                              |                |
| free  |    boot     |            rootfs            |      data      |
| space |             |                              |                |
|       |    268MB    |            10.8GB            |      5GB       |
| 4.2MB |     FAT     |             ext4             |      FAT       |
|       |             |                              |                |
+-------+-------------+------------------------------+----------------+
```

### Prep login options

When the RPi boots up, you'll need to login to it somehow. There are several options:
- Connect a monitor and keyboard
- Enable [SSH](https://en.wikipedia.org/wiki/Ssh_(Secure_Shell)) - depending on your setup, this may mean configuring your laptop, network, and/or the RPi itself more. I won't go over it here, but the internet and [the Raspberry Pi Foundation's documentation](https://www.raspberrypi.org/documentation/remote-access/) covers this in more detail.
- Enable the serial console and and access it from another computer. IMHO, this is the fastest and simplest option, as long as you have the right hardware. The [runbook](runbook#connecting-to-the-raspberry-pi) covers this in more detail.

I'd suggest _using the serial console_ - there is already [a cable](https://www.adafruit.com/product/954) in each sensor box. Follow [Adafruit's guide](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-5-using-a-console-cable) to set it up.

Important things to note **before you plug in the Raspberry Pi for the first time**:
- You'll need to add the line `enable_uart=1` at the end of the `config.txt` file in the `boot` partition. The Adafruit guide covers this in more detail.
- **Don't connect the red wire if you're powering the Pi from the sensor box power supply or using a micro USB cable.**

### Boot, connect, and login

Once you've setup your login method, you can insert the microSD card and plug the Pi in to power.

If you're using the serial console cable, you should run the program for connecting it (`screen`, `PuTTY`, etc.)

You should see some output printed from the boot process.

Once the boot process finishes and you should see a flashing cursor with text similar to:
```
login as:
```

At this point you should enter the default login for the RPi, with username `pi` and password `raspberry`.

On success, you should see the shell prompt:
```
pi@raspberrypi ~ $
```

### Set locale

Because the Raspberry Pi Foundation is based in Britain, the default language and timezone is _not_ English US and Eastern Time.

From the shell, run `sudo raspi-config` to start an interactive program that modifies these and other settings.

From within `raspi-config` select `Localization Options` and modify the following settings:
- Set Timezone to `US/Eastern`, or whatever makes sense for your location
- Set Wi-Fi Country to `US`
- Set Locale
  - select the `en_US.UTF-8` option and set it as the default

### Mount data partition

Now it's time to test that new partition you added. First you'll need to find it.

Run `sudo fdisk -l` and look for the `device` that is the partition you created
- it should start with `/dev/`
- it isn't a `loop` device
- it should have the FAT format that you used when you created it
- it should be the same size as the one you created

Once you've found it, remember the name of the device.

Now create a folder to mount the partition to - I'd recommend `/mnt/data`:
```shell
sudo mkdir /mnt/data
```

Now temporarily mount the partition to the created folder:
```shell
sudo mount /dev/DEVICE_NAME /mnt/data
```

If that works, you can create a file in the partition to test it:
```shell
sudo touch /dev/data/foo.txt
```

If you shutdown the RPi and insert the microSD card into your computer, you should see the `data` partition with an empty file called `foo.txt`

Once we know mounting the partition works, you'll need to set it to mount automatically.

The gist of this process is:
- open the file `/etc/fstab`
- add a line like `/dev/DEVICE_NAME        /mnt/data       vfat    defaults,auto,user,rw,nofail,umask=000       0       0`

The [Raspberry Pi Foundation's documentation](https://www.raspberrypi.org/documentation/configuration/external-storage.md) covers this under the heading "Setting up automatic mounting".

Once that's finished you should be able to reboot and see `foo.txt` listed in the `/mnt/data` directory:
```shell
ls /mnt/data
```

### Connect to network

The RPi needs to be connected to the internet to download various tools and the logging software.

If you have easy access to an Ethernet cable and port, use that!

If you'd prefer to use Wi-Fi, make sure the RPi you have supports it - the two existing sensor boxes each have a USB Wi-Fi dongle provided. To enable Wi-Fi and connect to a network, follow the Raspberry Pi Foundation's guide [Setting up a wireless LAN via the command line](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md).

### Install dependencies

Once connected to the internet, you'll want to update the RPi's package manager with
```shell
sudo apt update
```

Once that finishes, you can install the necessary tools with
```shell
sudo apt install -y screen git vim python3-pip
```

Once _that_ completes, you'll need to install the `pyserial` library with
```shell
pip3 install pyserial
```

**NOTE: You might need to run `sudo pip3 install pyserial` as well for good measure - this isn't a good practice, but the startup task for the logger service might not have access to it otherwise.**

### Clone repository

Now that git is installed, you can clone the logger repository:
```shell
git clone https://github.com/airpartners/logger.git /home/pi/ade-logger
```

**NOTE: The location of the cloned directory matters! It should match whatever the `logger.service` file contains.

### Connect to serial devices

As mentioned in the [runbook](runbook#configuring-the-logging-program), the logging program is configured with a `logger.env` file.
To create this file, copy the example from the repository directory:
```shell
sudo cp /home/pi/ade-logger/logger.env.template /boot/logger.env
```

At this point you need to determine the serial ports for the MCPC and 3-way valve controller. In Linux/Unix systems, serial ports (and other things) are represented as files in the `/dev/` directory. Reading and writing to the file reads and writes to the serial port. While generic serial ports are listed directly in `/dev/` (like the console cable you might be using to connect to the RPi), they are also listed in `/dev/serial/by-id`, where _each device has a unique id_. That means the cable you use to connect to the MCPC will _always have the same name_, and _always have a different name_ than the serial cable you use to connect to the motor controller, and vice-versa. **This is a good thing.**

To configure the serial ids for the MCPC and motor controller:
1. Connect a single device into a usb port (and make sure it has power).
2. To find the serial id, run `ls /dev/serial/by-id/` (it should return a single file/name).

Once you have the correct files for each device, set them in the new `/boot/logger.env` file.

**NOTE: The motor controllers for the 3-way valves won't show up as serial ports by default! They need to be manually configured (once) to appear as a serial port. The two controllers in the existing boxes have already been configured for this. Talk to Scott for more info!**

### Install systemd service and run

`systemd` is used to run the logging program automatically, see the [runbook's Running the Logging Program](runbook#running-the-logging-program) section for more info.

You need to install the "service file" for the logger program and enable it to run the folder

Switch to the logger repository directory:
```shell
cd ~/ade-logger
```

There's a file there called `logger.service` that tells `systemd` how to run the program.

To tell `systemd` about the file we need to add it to the `etc/systemd/system/` directory:
```shell
sudo ln -s "$(pwd)/logger.service" /etc/systemd/system/
```

Now systemd should know about the service:
```shell
systemctl status logger
```

And it should be set to start on boot automatically:
```shell
sudo systemctl enable logger
```

At this point you should be able to run the logging program with
```shell
sudo systemctl start logger
```

See [Running the Logging Program](runbook#running-the-logging-program), [Monitoring the Logging Program Output](runbook#monitoring-the-logging-program-output), and [Troubleshooting](runbook#troubleshooting) for more information.

### Setup and configure pijuice service

The pijuice is a helpful little device for keeping the Pi safe in case of loss of power, shutting it down correctly and starting it up when reconnected.
- [Product page](https://uk.pi-supply.com/products/pijuice-standard)
- [Digikey part](https://www.digikey.com/products/en?keywords=PIS-0212&v=1910)
- Don't forget to read through the [Documentation](https://github.com/PiSupply/PiJuice)!

If you're using one, attach it to the RPi.

To setup the pijuice you'll need to install it's software package:
```shell
sudo apt-get install pijuice-base
```

This includes a background service for `systemd`. Start and enable it with:
```shell
sudo systemctl start pijuice
sudo systemctl enable pijuice
```

Now it's time to configure the pijuice. This is done with an interactive program:
```shell
pijuice_cli
```

An overview of the available terms and settings is available [here](https://github.com/PiSupply/PiJuice/blob/master/Software/README.md#pijuice-cli).

In particular, you'll want to make sure that:
- the pijuice shuts down the RPi when the box is unplugged
- the pijuice starts up the RPi when the box is plugged in again
- the pijuice shuts down safely if it's battery is low

This is done by changing these settings:
- Under "System Events"
  - set both `Low battery voltage` and `No power` to `SYS_FUNC_HALT_POW_OFF`
- Under "System Task"
  - Set `Wakeup on charge` to something like `90%`
  - Set `Min charge` to something like `30%`
