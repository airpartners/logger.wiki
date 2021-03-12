# Repository Structure
TODO issue 32
# Provisioning Overview
TODO issue 32
## Partitioning Background and Rationale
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
# Software Overview
TODO issue 32
# Testing Overview
TODO issue 32