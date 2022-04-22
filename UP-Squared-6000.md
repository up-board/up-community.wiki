# Introduction

This Getting Started Guide is for [UP Squared 6000 based products](https://up-board.org/up-squared-6000/#KitDetails)

Compatibility List:
* UP Squared 6000 Edge Computing Kit --> The software is pre-installed in this product
* UP Squared 6000 Edge
* UP Squared 6000 Board

# Hardware Setup

Prepare the following to install the operating system for the UP Squared 6000 Edge and Board:
* USB flash drive

To complete the setup, you will also need the following:
* Monitor
* HDMI cable (or another video cable with a HDMI adapter)
* USB keyboard and mouse (use a USB hub should you need to connect more than 2 USB devices)
* PSU:
> * [12V6A PSU (power cord sold separately)](https://up-shop.org/up-squared-pro-i11-psu-72w.html)
> * or [12V8A PSU (power cord sold separately)](https://up-shop.org/up-squared-pro-psu.html)

# Setup Guides

The following procedures are for the UP Squared 6000 Edge and Board, which do not come with software preinstalled.

You may also follow these procedures when you need to reinstall the operating system.

* [Ubuntu](https://github.com/up-board/up-community/wiki/UP-Squared-6000#ubuntu-2004-lts)
* [Yocto Project](https://github.com/up-board/up-community/wiki/UP-Squared-6000-Yocto-GSG)
* [Windows](https://github.com/up-board/up-community/wiki/UP-Squared-6000-Windows-GSG)

## Ubuntu 20.04 LTS

* Download Ubuntu Desktop 20.04 ISO from [Ubuntu for Intel IoT platforms](https://ubuntu.com/download/iot/intel-iotg) page.
* * Direct link to ISO: [Ubuntu 20.04 Desktop for Intel IoT Platforms image](https://cdimage.ubuntu.com/releases/focal/release/inteliotg/ubuntu-20.04-desktop-amd64+intel-iot.iso)

* Burn the downloaded image on a USB flash drive. We suggest using Etcher, which you can download from: [https://etcher.io](https://etcher.io) 

* Connect the USB flash drive to the UP Squared 6000 Edge or Board.

* Turn on the system and proceed with the normal Ubuntu installation. For details, see [Installation Instructions for Ubuntu 20.04 Desktop for Intel IoT Platform ](https://assets.ubuntu.com/v1/840e465f-Installation+Instructions+Desktop+Image+Intel+IoTG+Platforms.pdf)

### Install MRAA Libraries (Optional)

After installing Ubuntu 20.04 Desktop for Intel IoT Platforms, please follow these instructions to install an updated version of MRAA libraries:

-----------------------------------------
sudo add-apt-repository ppa:aaeon-cm/mraa

 sudo apt-get update

 sudo apt-get install mraa-tools mraa-examples libmraa2 libmraa2-dev libupm-dev libupm1 upm-examples python3-mraa libmraa-java
-----------------------------------------

### Install Intel Edge Software Hub package

Software packages from the Intel Edge Software Hub are compatible and validated with our platform.
Here are direct links to install the following software packages:

* [Edge Insights for Vision](https://www.intel.com/content/www/us/en/developer/topic-technology/edge-5g/edge-solutions/vision-recipes.html)

* [Edge Insights for Autonomous Mobile Robots](https://www.intel.com/content/www/us/en/develop/documentation/edge-insights-amr-2021-3-doc/top/get-started-guide/install-edge-insights-for-amr.html) (You can start from step 2 since you have already installed the operating system earlier)
