# iTCO Watchdog for UP Squared and UP Core Plus boards
Watchdog module is enabled by default for UP Squared with [BIOS](https://github.com/up-board/up-community/wiki/Firmware) 4.6 or newer and UP Core Plus with BIOS 1.5 or newer.

**Note:** At the moment the iTCO Watchdog is using the standard WDAT driver with the [Ubuntu](https://github.com/up-board/up-community/wiki/Ubuntu), future versions of the kernel will enable the iTCO driver and use that instead.

First, load the WDAT module to enable the watchdog device:

` sudo sh -c 'echo wdat_wdt >> /etc/modules'`

Then, you can define your timeout for halting the system. Otherwise, 30 seconds will be set by default:

` wdctl -s 60`

Finally, write to the watchdog device and wait until the board reboot:

` echo 1 > /dev/watchdog`