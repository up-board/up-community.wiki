
# Setup instructions for Ubuntu


## Ubuntu for UP, UP 4000, UP Squared, UP Squared V2, UP Core, UP Core Plus, UP Xtreme, UP Squared Pro

For **UP**, **UP 4000**, **UP Squared**, **UP Squared V2**, **UP Core**, **UP Core Plus**, **UP Xtreme**, and **UP Squared Pro**, please refer to the following pages for setting up your board with Ubuntu:

* [Ubuntu 16.04 installation and configuration](Ubuntu_16.04) (deprecated)
* [Ubuntu 18.04 installation and configuration](Ubuntu_18.04)
* [Ubuntu 20.04 installation and configuration](Ubuntu_20.04)

## Ubuntu for UP Xtreme i11 and UP Squared 6000

For **UP Xtreme i11** (TGL-UP3) and **UP Squared 6000** (EHL), please follow the link to the official Ubuntu image from Canonical and install the desired image to your board: https://ubuntu.com/download/iot/intel-iotg

Direct Link to:
* [Ubuntu 20.04 Desktop for Intel IoT Platforms image](https://cdimage.ubuntu.com/releases/focal/release/inteliotg/ubuntu-20.04-desktop-amd64+intel-iot.iso)
* [Installation instructions for Ubuntu 20.04 Desktop for Intel IoT Platform](https://assets.ubuntu.com/v1/840e465f-Installation+Instructions+Desktop+Image+Intel+IoTG+Platforms.pdf)


# Compile your own Kernel for Ubuntu

You can modify and compile your own kernel for UP starting from the source code used by our prebuilt kernel packages.

Run the following command:

` apt-get source linux-image-$(uname -r)`
 
Then follow the steps provided by Canonical: https://wiki.ubuntu.com/Kernel/BuildYourOwnKernel

# Instruction for Legacy Ubuntu Version (only for up board) 
## Ubuntu 14.04 LTS (Trusty Tahr)
* Install the [latest Trusty release](http://releases.ubuntu.com/trusty)
* From a terminal, add the UP board PPA

` sudo add-apt-repository ppa:ubilinux/up`

* Update the package database:

` sudo apt update`

* Install the <tt>upboard</tt> kernel package

` sudo apt install linux-upboard-lts-xenial`

* Remove the other kernel images

` sudo apt-get autoremove --purge 'linux-.*generic'`


# Guides
* [Enabling the serial console on Ubuntu](https://github.com/up-board/up-community/wiki/Serial-Console#Ubuntu)
* [Enabling the UP2 Watchdog on Ubuntu](https://github.com/up-board/up-community/wiki/iTCO_Watchdog)

