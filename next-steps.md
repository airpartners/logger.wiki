Welcome current/new Air Quality team member(s)! After the Fall 2020 semester was interrupted by COVID, there are a few things that are still needed to get the second sensor box working:

- The limit switch connector for the motor controller on the second box is wrong - the one I grabbed from the ECE stockroom before leaving is missing a pin. To use the motor controller on the new box, you have two options:
  - Get a new connector and splice it in so the X+, X-, and ground pins are connected. I'm not sure what part it is, but anyone at Olin should be able to find them in the stockroom fairly easily. It looks something like the "SWR25X" family of connectors from Sullins, and the relevant crimp looks something like <https://www.digikey.com/product-detail/en/sullins-connector-solutions/SWT25X-URTC-S01-UU-UU/S9473CT-ND/2769670>.
  - Rewire the existing connector to use the Y+ and Y- pins instead, and modify the python code to use the y-axis instead of the x-axis.
- The second box needs a PiJuice UPS. Last semester I wasn't able to find a supplier that had them available - but it looks like [they're back in stock at Digikey](https://www.digikey.com/products/en?keywords=PIS-0212&v=1910)! You should:
  - buy one
  - read enough of the documentation to be familiar with it
  - install and configure the software for it as explained in the logger wiki's provisioning document
  - test that it works
- Try out the new one-way valve for the butanol container in the second box. It seems to prevent the fumes from escaping but could use more testing, especially over long periods of time. If it does work, you can get rid of the tupperware container in the first box and add another valve (Scott has these).
- I specced some panel-mount USB ports for the boxes to make the serial connection to the RPi easier, but the drill bits I had available were slightly too small. You'll need to widen the holes a bit to insert the connectors.
- Consider updating the power management in the first box - I bought some power rails that might make it a little cleaner.
- Test the backup that I made ([in the Drive](https://drive.google.com/drive/folders/1pQ7TvLuOeMcPsTgitu8vUZGY-M_OhTSV)) on a new 16GB microSD card. Once you've got the second box working with the PiJuice, make a new backup.

Beyond bringing the second box to a working state, there is an unresolved bug we've experienced with logging from the MCPC:

Every now and then it seems like the MCPC reports 0 for concentration and some other values - I haven't been able to catch it in-person so I don't know if it's an issue with the python code or the MCPC. You should run a box (both boxes?) for a while and see if you can catch it. It may be related to the MCPC running out of butanol, or some other internal error - the MCPC reports an error flag as part of it's logging.
