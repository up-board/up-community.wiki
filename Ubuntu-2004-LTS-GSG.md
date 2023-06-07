* Download latest Ubuntu Desktop 20.04 ISO from [Ubuntu for Intel IoT platforms](https://ubuntu.com/download/iot/intel-iotg) page.
 Direct link to ISO: [Ubuntu Desktop 20.04 for Intel IoT Platforms image](https://cdimage.ubuntu.com/releases/focal/release/inteliotg/ubuntu-20.04-desktop-amd64+intel-iot.iso)

* Burn the downloaded image on a USB flash drive. We suggest using Etcher, which you can download from: [https://etcher.io](https://etcher.io) 

* Connect the USB flash drive to the UP Squared 6000 Edge or Board.

* Turn on the system and proceed with the normal Ubuntu installation. 

## Install DKMS pinctrl Driver (40pin)

To enable the control of the 40pin header we provide an easy to install DKMS driver.

The tutorials for setting up the drivers are [available on Github](https://github.com/up-division/pinctrl-upboard).

## Install MRAA Libraries (Optional)

After installing Ubuntu, please follow these instructions to install an updated version of MRAA libraries:

_sudo add-apt-repository ppa:up-division/mraa_

_sudo apt-get update_

_sudo apt-get install mraa-tools mraa-examples libmraa2 libmraa-dev libupm-dev libupm2 upm-examples python3-mraa libmraa-java_

