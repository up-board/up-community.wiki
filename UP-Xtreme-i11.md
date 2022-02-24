# Introduction

This Getting Started Guide is specifically written for [UP Xtreme i11 based products](https://up-board.org/up-xtreme-i11-edge-compute-enabling-kit/#KitDetails)

Compatibility List:
* UP Xtreme i11 Edge Compute Enabling Kit (0000 and 0001 versions) --> The system is pre-installed in this version
* UP Xtreme i11 Edge (0000 and 0001 versions)
* UP Xtreme i11 Board (0000 and 0001 versions)

# Hardware Setup

* USB stick to flash the Operating System Installer

To be able to set up the board, you'll need also:
* Screen
* HDMI cable (or another video cable with a HDMI adapter)
* USB keyboard and mouse
* PSU:
** [12V6A PSU (power cord sold separately)](https://up-shop.org/up-squared-pro-i11-psu-72w.html)
** or [12V8A PSU (power cord sold separately)](https://up-shop.org/up-squared-pro-psu.html)

# Setup Guides

* Ubuntu
* Yocto Project
* Windows

## Ubuntu 20.04 LTS

* Download Ubuntu Desktop 20.04 ISO from [Ubuntu for Intel IoT platforms](https://ubuntu.com/download/iot/intel-iotg) page.
* * Direct link to ISO: [Ubuntu 20.04 Desktop for Intel IoT Platforms image](https://cdimage.ubuntu.com/releases/focal/release/inteliotg/ubuntu-20.04-desktop-amd64+intel-iot.iso)
* * Direct link to Documentation: [Installation instructions for Ubuntu 20.04 Desktop for Intel IoT Platform](https://assets.ubuntu.com/v1/840e465f-Installation+Instructions+Desktop+Image+Intel+IoTG+Platforms.pdf)

* Burn the downloaded image on a USB stick. We suggest using etcher for doing that. You can download it from: [https://etcher.io](https://etcher.io) 

* Insert the newly created USB installer disk in an empty USB port on your board/system and proceed with a normal Ubuntu installation.

### Install MRAA Libraries (Optional)

After Installing Ubuntu 20.04 Desktop for IoT Platforms, please follow these instructions to install an updated version of MRAA libraries with support for your board/system:

`sudo add-apt-repository ppa:aaeon-cm/mraa
 sudo apt-get update
 sudo apt-get install mraa-tools mraa-examples libmraa2 libmraa2-dev libupm-dev libupm1 upm-examples
 sudo apt-get install python3-mraa libmraa-java`

### Install Intel Edge Software Hub package

Multiple Software packages from the Intel Edge Software Hub are compatible and being validated with our platform.
Here you can find direct links to install the following Software configurations:

* [Edge Insights for Vision](https://software.intel.com/iot/edgesoftwarehub/download/home/visioninsights)

* [Edge Insights for Autonomous Mobile Robots](https://www.intel.com/content/www/us/en/develop/documentation/edge-insights-amr-2021-3-doc/top/get-started-guide/install-edge-insights-for-amr.html) (You can start from step 2 as your operating system is already installed)
