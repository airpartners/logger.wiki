# Software Overview
This page covers basic information and explanations/rationales associated with the software in this repository and the provisioning procedure required to set up a new raspberry pi. 
## Repository Structure
The base-level directory of this repository contain the programs required for provisioning, shared utility code, and programs that can run on startup for specific sensor box functionality. As of Spring 2021, it contains the following programs:

- **[log-and-switch.py](https://github.com/airpartners/logger/blob/master/log-and-switch.py)**: A program that both logs data from the MCPC to a file on the raspberry pi and switches the three-way valve on a specified interval. This program gets its input variables from environment variables set by systemd and (when configuring a complete logger with both a valve and MCPC) can be configured to start as soon as the logger receives power.
- **[log.py](https://github.com/airpartners/logger/blob/master/log.py)**: A program that logs data from the MCPC to a file on the raspberry pi. It requires manual configuration of input arguments for the valve port and valve period.
- **[valveswitch.py](https://github.com/airpartners/logger/blob/master/valveswitch.py)**: A program that switches the three way valve on a specified interval. It requires manual configuration of input arguments for the valve port and valve period.
- **[logger.env.template](https://github.com/airpartners/logger/blob/master/logger.env.template)**: A template for the `.env` file to set the values for the environment variables necessary for the logging program. When provisioning, validate that the values are correct and then copy this file to the `/boot` directory.
- **[logger.service](https://github.com/airpartners/logger/blob/master/logger.service)**: A copy of the `.service` file to configure systemd for use with the logging program. When provisioning, copy this file to the `/etc/systemd/system/` directory.
- **[serialdevices.py](https://github.com/airpartners/logger/blob/master/serialdevices.py)**: A program containing the utility classes and methods used to manage MCPC and three-way valve objects.

The [test scripts](https://github.com/airpartners/logger/wiki/software-overview#test-scripts) located in the [test directory](https://github.com/airpartners/logger/tree/master/test) contain additional test code separate from this core components.
### Releases
While we likely (at this point in the project, anyways) do not need to be doing regular production builds, we should be keeping track of what version is running in the field on specific devices and on the backup images we are using for provisioning. Every time we use new software in the field, we should create a release [here](https://github.com/airpartners/logger/releases) using [semantic versioning](https://semver.org/). The description should include major issues with the build and some information with regard to its state in the field. We can definitely pivot to some other system in the future if need be, but we need to keep track of software versions on our devices somewhere so we can interpret results and debug effectively.

## Provisioning Overview
The [[provisioning]] wiki page provides a comprehensive overview of the steps required to flash the appropriate image on the raspberry pi, configure the data partition, install dependencies, clone and set up the logger repository and associated systemd processes, and connect to serial devices. It also provides an explanation of how and why we use systemd. For some quick context, the image below shows the role of each of the provisioning-related components in configuring and running the logging and switching process at startup.

![systemd configuration diagram](https://github.com/airpartners/logger/blob/master/images/diagrams/log-and-switch-overview.jpg)

### Partitioning Rationale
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

### Partitioning in Pictures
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
## Code Structure

The majority of the actual configuration of and interaction with both the three-way valve and the MCPC happens in [serialdevices.py](https://github.com/airpartners/logger/blob/master/serialdevices.py). This file contains the source code for the SerialDevice base class, which contains common methods associated with both peripheral devices. Both the MCPC class and BS1010 class inherit from the SerialDevice class, and the ThreeWayValve class inherits from the BS1010 class. This design prioritizes sharing code between shared components and allows for a more consolidated debugging strategy. The diagram below illustrates the relationships between and specific roles of each of these classes.

![serial devices class overview](https://github.com/airpartners/logger/blob/master/images/diagrams/serial-devices-diagram.jpg)

For additional context on the hardware, including links to manuals that provide additional insight into the serial commands, check out the [hardware overview](https://github.com/airpartners/logger/wiki/hardware-overview) section of the wiki. Hopefully, the context in the wiki and the docstrings in the source should provide adequate background information, but please feel free to file a GitHub issue with any additional questions.
## Test Scripts
The testing scripts located in the [test](https://github.com/airpartners/logger/tree/master/test) directory.
TODO issue 32