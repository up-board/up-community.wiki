# Basic requirements
## Power Requirements

> Please make sure you are using the correct PSU adapter with your board. Certified PSU are available from our [shop](www.up-shop.org)
<br><br>

* UP Board (5V only): 5V4A PSU https://up-shop.org/up-squared-power-supply-5vat6a.html (power cord sold separately)

* UP Core (5V only): 5V4A PSU https://up-shop.org/up-peripherals/65-dc-power-adapter-for-up-board-eu-plug.html

* UP Squared (5V only): 5V6A PSU https://up-shop.org/up-peripherals/126-up-squared-power-supply-5v6a.html (power cord sold separately)

* UP Core Plus (12V only): 12V5A PSU https://up-shop.org/up-peripherals/230-up-core-plus-power-supply-12v5a.html (power cord sold separately)

* UP Xtreme (wide range 13+ to 60V): 19V3.42A PSU https://up-shop.org/up-peripherals/351-up-xtreme-power-supply.html (power cord sold separately)

* UP Squared Pro (wide range 12V to 24V): 12V6A https://up-shop.org/up-squared-pro-i11-psu-72w.html (power cord sold separately)

* UP Squared 6000 (12V only): 12V6A https://up-shop.org/up-squared-pro-i11-psu-72w.html (power cord sold separately)

* UP Xtreme i11 (12V only): 12V6A https://up-shop.org/up-squared-pro-i11-psu-72w.html and 12V8A https://up-shop.org/up-squared-pro-psu.html (power cord sold separately)

## Other Hardware Requirements

* USB stick to flash the Operating System Installer

To be able to set up the board, you'll need ''either'':

* Screen
* HDMI cable (or another video cable with a HDMI adapter)
* USB keyboard

''or'', to use the board through [[serial console]]:

* 10-pin connector adapter
* Serial cable

### Alternative Power sources
* If your application doesn't require a lot of power, the UP board and UP Squared could also be powered through the 5V HAT pins
* (Early innovators only) pre-production revisions of the boards should **only** be powered through the DC jack.

## Setup guides

### Linux
* [[Ubuntu]]

* Yocto 
  * [Yocto 2.7 (Warrior)](https://github.com/emutex/meta-up-board/blob/warrior/README.md)
  * [Yocto 2.5 (Sumo)](https://github.com/emutex/meta-up-board/blob/sumo/README.md)
  * [Yocto 2.3 (Pyro)](https://github.com/emutex/meta-up-board/blob/pyro/README.md)
  * [Yocto 2.1 (Krogoth)](https://github.com/emutex/meta-up-board/blob/krogoth/README)
  * [Yocto 2.0.1 (Jethro)](https://github.com/emutex/meta-up-board/blob/jethro/README)

   [Yocto BSP layer](https://github.com/AAEONAEU-SW/meta-up-board/blob/sumo/README.md)

* Deprecated:
  * [[ubilinux]]™


### Windows
This page will explain how to install Microsoft Windows 10 on any board from the UP Series.

It is assumed that the UP board is connected to a screen via HDMI cable and it has a mouse and keyboard also connected.

* Visit the [download section](https://downloads.up-community.org/) to get a copy of the Microsoft Windows 10 Drivers package for UP Board (32 or 64bit depending on your installation).
* Then you can download the media creation tool from the official MS Windows website and follow the instructions provided by Microsoft to create a USB installer for Windows 10 to setup your system.

#### Complete Windows Setup tutorial for UP Boards
_**NOTE**_: _Section is WIP_

*	[[Install Windows with Media creation tool]]
*	[[Install UP drivers]]
*	[[Install UP SDK Framework]]
*	[[Install Demo Apps]]

Videos and Tutorials from our Community:
* [Windows10 Install on an UP Board](https://www.youtube.com/watch?v=fIhT61Vlq-M)


## [[FAQs]]
* [#Not_Booting_or_Powering_up Not-Booting or Powering-Up](https://github.com/up-board/up-community/wiki/FAQs)
* [Windows FAQs](https://github.com/up-board/up-community/wiki/FAQs#windows-issues)
