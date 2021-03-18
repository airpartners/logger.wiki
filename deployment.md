# Deployment
This document is meant as a guide for deploying the sensor for data collection. Note this assumes you have assembled a box and completed [[provisioning]] on the raspberry pi.

## Necessary Items

- sensor box
- rubber tubing
- window sealing supplies
  - tape
  - foam
  - weather stripping
  - leftover bubble wrap and packaging supplies
- tape measure (long enough to find a room's dimensions)

## Procedure

### Pick a Location

The sensor box needs to be placed near a window or exit to pull from the outside air. Keep these things in mind when picking a location:

- The window will need to be sealed around the tube. Sliding ones are easiest for this.
- Stay away from potential local outdoor sources of particles, especially outdoor vents rooftop appliances, stovetops, and large printers. **Note if any are in the area.**
- Find a place for the sensor box reasonably close to the window - longer lines are less ideal and reduce the measured particle count. 

### Cut and Connect Tubing

Make two lengths of tubing for indoors and outdoors. The outdoor tubing should extend at least 3 feet past the window opening in order to draw fresh air.

**Write down the length of each set of tubing.**

### Seal Window

Seal any remaining areas around the window.

### Prep Sensor Box

Refer to the [[runbook]] for more information on these steps.

- power up the sensor box
- check the clock time of the Raspberry Pi
- check the butenol level and make sure the MCPC refills correctly
- check the reported status, pressure, and temperature levels of the MCPC
- check the status of the PiJuice backup battery

### Test logging and switching
The first time you turn sensor box on, validate that it works as expected.
1. Confirm that the valve switching functions as expected. If exposing the valve (which has a [small dial indicator](https://github.com/airpartners/logger/wiki/hardware-overview#motor-controller-and-valve)) is easy, then confirm that it switches on the expected period by visual inspection. Furthermore, if you have access to a HEPA filter cartridge, attach one of the inputs to the cartridge and allow the other input to take in indoor air; you should see the CPC logging input switch from approximately zero (when connected to the filter cartridge) 
2. Ensure that the Raspberry Pi is saving sensor values. The easiest way to do this is to remove the SD card and examine the data file on a computer. 
3. Lastly, ensure that the CPC is logging data to its own SD card by long pressing on the [dial below the display](https://github.com/airpartners/logger/wiki/hardware-overview#mcpc) and turning to the setting "SD Save" and ensure that it is set to "ON."

### Start logging
After testing, ensure all SD cards are back in place, one intake is outdoors and one is indoors (and none are connected to the filter cartridge), and plug the box in: from there, it should start automatically.

### Measure the room's volume

Estimate the volume of the room, taking into account adjacent connected rooms.

**Write down a rough floorplan of the room, with dimensions, your calculated volume, and the location of the sensor and other relevant items.**

## Save data

Make a new folder in the Dropbox data folder (talk to Scott for access to this). Add a README to the new folder with all of the information captured above and any other observations you have. Add the logged data from the Raspberry Pi once it is collected.

## Teardown

After a deployment, be sure to remove all sensor box components and sealing materials/associated residue. Before unplugging the CPC, long press on the [dial below the display](https://github.com/airpartners/logger/wiki/hardware-overview#mcpc) and turn to "SD Save" and turn it off. Save the logged data from the SD card following collection.