# Next Steps
This page contains information regarding the next steps for this repository and the logger hardware.

## December 2020 Update
Welcome current/new Air Quality team member(s)! Here's what's on the agenda since the end of the Fall 2020 Semester:
- We're seeing some limit switch issues on the motor controller board. Here's the [issue](https://github.com/airpartners/logger/issues/1) tracking it. An important note for debugging this on sensor box 2 is that the connection is a little weird because we weren't able to get the appropriate connector due to lack of stockroom access. As a result, the limit switch is configured on the Y+, Y- pins, but it should be the same except for a change in the expected latch configuration.
- We're seeing an MCPC logger error when trying to get a constant 1 Hz data stream saved to the Raspberry Pi. Here's the [issue](https://github.com/airpartners/logger/issues/2) tracking it.
- Other tasks and issues that come up while trying to do some cleanup and debugging over winter break exist in the [Issues](https://github.com/airpartners/logger/issues) section of this repository.

Here are some tasks noted at the end of the Spring 2020 semester that still require attention:
- Try out the new one-way valve for the butanol container in the second box. It seems to prevent the fumes from escaping but could use more testing, especially over long periods of time. If it does work, we can get rid of the tupperware container in the first box and add another valve (Scott has these).
- Evan specced some panel-mount USB ports for the boxes to make the serial connection to the RPi easier, but the drill bits he had available were slightly too small. We'll need to widen the holes a bit to insert the connectors.
- Consider updating the power management in the first box - I bought some power rails that might make it a little cleaner.
- Test the backup that Evan made ([in the Drive](https://drive.google.com/drive/folders/1pQ7TvLuOeMcPsTgitu8vUZGY-M_OhTSV)) on a new 16GB microSD card. Once we've got the second box working with the PiJuice, make a new backup.
