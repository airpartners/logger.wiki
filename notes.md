- set rpi time @ 11/18/19 19:22 pm w/in 5 seconds

## TODO

- [x] send out order 
  - [x] spec 12V->5V converter
- [x] spec power cables, connectors for 12V supply
- [ ] spec LED for RPi

RPi status
- [ ] startup script for RPi
- [ ] write to paginated csv files
  - plan: use a modified logger object w/ rotating date-based files
- [ ] robustly identify usb drives to save on
- [ ] robustly identify sensor serial ports
- [x] log particle sensor and valve status at same time
- [ ] logging for errors, startup, etc.
  - plan: use exception handler -> logger, systemd script with auto-restart

## To-buy
- Adafruit
  - [x] rtc
  - [x] microsd card
  - [x] usb-console cable
- Amazon
  - [x] rtc battery (CR1220)
  - [x] power logger battery (LR44)

## Misc
- <https://pinout.xyz>

### Serial Behavior
- Unplugging USB Cable raises a `SerialException`

## RPi serial cable
- [adafruit product link](https://www.adafruit.com/product/954)
- [tutorial for using the cable](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-5-using-a-console-cable/)

Add `enable_uart=1` to the end of /boot/config.txt

```
screen /dev/ttyUSB0 115200
```

## RPi Setup

`sudo apt install -y screen git vim python3-pip`

### LED configuration

- https://www.raspberrypi.org/forums/viewtopic.php?t=146455
- `/boot/overlays/README`
- https://www.raspberrypi.org/documentation/configuration/config-txt/README.md
- https://github.com/raspberrypi/linux/issues/1363

### RTC

- Support documentation: https://learn.adafruit.com/adding-a-real-time-clock-to-raspberry-pi/

Enable PiJuice RTC

Add this line to `/boot/config.txt`:

`dtoverlay=rtc,ds1339`

and reboot.

Check I2C address as shown [here](https://github.com/PiSupply/PiJuice/tree/master/Software#pijuice-rtc) (look for UU in address 68 of `i2cdetect -y 1` output).

Check RTC time with `sudo hwclock -r` and the system time with `date` (they should match).

Add this line to `/etc/rc.local` (before the `exit 0` line) to sync the system clock from the RTC on boot:

`sudo hwclock -s`

### Power

12V to 5V supply

### Locale 

`Localization Options`
- Timezone to `US/Eastern`
- Set Wi-Fi country to `US`
- Set Locale
  - select the `en_US.UTF-8` and set it as the default
  -

### Internet

connect to ethernet, or use wifi module:
`raspi-config` -> Network Options

see [Setting up a wireless LAN via the command line](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md).

### linking and enabling service

`sudo ln -s "$(pwd)/logger.service" /etc/systemd/system/`
`systemctl status logger`

### Mounting data directory

`sudo fdisk -l`
edit `/etc/fstab`
`/dev/mmcblk0p3        /mnt/data       vfat    defaults          0       0`


### UPS/Soft Shutdown

- PiJuice Power Shield
  - https://uk.pi-supply.com/products/pijuice-standard
  - https://github.com/PiSupply/PiJuice

`sudo apt-get install pijuice-base`

start and enable the pijuice service

`sudo systemctl start pijuice`

`sudo systemctl enable pijuice`


Configure with `pijuice_cli` (see <https://github.com/PiSupply/PiJuice/tree/master/Software#pijuice-cli>):

Under "System Events"
- set both `Low battery voltage` and `No power` to `SYS_FUNC_HALT_POW_OFF`
<!-- TODO: restart on charge thing -->

## Motor Controller

Uses something like the "SWR25X" family of connectors from Sullins. The ECE stockroom has plenty of sizes of female connectors and crimps. The relevant crimp looks something like <https://www.digikey.com/product-detail/en/sullins-connector-solutions/SWT25X-URTC-S01-UU-UU/S9473CT-ND/2769670>

## Power Logging Investigations

Theoretical Options:
- logger outside of filter vs inside of filter
- home-built vs. off the shelf
- in-line vs non-intrusive current-measuring

### In-House

Would need:
- arduino/microcontroller: ~$10
- current sensor: ~$20?
- sd card + reader: ~$10
- misc components: ~$10

#### Powering microcontrollers

The gist: lots of possible steps to bring power consumption down, it will take more investigation to find out whats possible and time measuring actual usage.

4400 hours in 6 months

~4000mAh from 2xAA batteries (<https://en.wikipedia.org/wiki/AA_battery>)

Based on [this sparkfun table](https://cdn.sparkfun.com/assets/learn_tutorials/5/8/3/ATmega328P_Low_Power-new.png), powerdraw could be:
- awake: 3.87mA
- asleep: 4.3uA (0.0043mA ([see SI prefixes](https://en.wikipedia.org/wiki/Metric_prefix)))

So, when active 10% of the time (effectively 0.4mA draw) and powered by 2xAA, hypothetically it will last for 10,000 hours!

Realistically, this doesn't consider power draw from writing to an SD card, reading from the current meter.

Arduino chip has low-power modes, need to read more documentation on them.
- https://github.com/petervojtek/diy/wiki/Arduino-with-Very-Low-Power-Consumption
- http://gammon.com.au/power
- https://www.rocketscream.com/blog/2011/07/04/lightweight-low-power-arduino-library/
- https://www.quora.com/How-long-can-an-Arduino-run-on-a-battery
- https://learn.sparkfun.com/tutorials/reducing-arduino-power-consumption

ESP8266 has support as well, cheap boards w/ microSD built in are available.
- https://www.instructables.com/id/SD-Card-Module-With-ESP8266/
- https://www.aliexpress.com/item/32946940424.html
- https://www.esp8266.com/wiki/doku.php?id=esp8266_and_sd_cards
- http://tim.jagenberg.info/2015/01/18/low-power-esp8266/
