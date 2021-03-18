# Next Steps
This page contains information regarding the next steps for this repository and the logger hardware.

## March 2021 Update
- We've deployed a full sensor box in the field, and we have some disparate hardware we need to catalog to see if we can cobble together a second box (once we have access to another CPC). See [issue 37](https://github.com/airpartners/logger/issues/37) for additional details. 
- We are seeing a few logging, startup, and shutdown inconsistencies we should work on characterizing and resolving. Specific bugs include [29](https://github.com/airpartners/logger/issues/29), [40](https://github.com/airpartners/logger/issues/40), [41](https://github.com/airpartners/logger/issues/41), and [42](https://github.com/airpartners/logger/issues/42). 
- There are several small tasks, enhancements, and bugs left to work on. See the [issues Page](https://github.com/airpartners/logger/issues) to see the current status of those. 

There are also some small hardware improvements to make next time we have access to all of the sensor box hardware
- We should try the new one-way valve for the butanol container. It seems to prevent the fumes from escaping but could use more testing, especially over long periods of time. If it does work, we can get rid of the tupperware container in the first box and add another valve (Scott has these).
- Evan specced some panel-mount USB ports for the boxes to make the serial connection to the RPi easier, but the drill bits he had available were slightly too small. We'll need to widen the holes a bit to insert the connectors. 
- Consider updating the power management we have some power rails which make it cleaner but its still ultimately a little precarious and zip tie/duct tape dense.