# Intro 

* [Software Support Overview](https://github.com/up-board/up-community/wiki/software_support_overview)

* [Software Support Roadmap](https://github.com/up-board/up-community/wiki/software_support_roadmap)

# Operating Systems 

* [BIOS Operating Systems and Software Summary Matrix](https://github.com/up-board/up-community/wiki/software_support_overview)

* [List of Operating Systems: Officially Supported and Community](https://github.com/up-board/up-community/wiki/Operating_Systems)


***
Here there are the pages dedicated to the Officially Supported OSs:


**Linux**

* [Ubuntu 24.04](https://github.com/up-board/up-community/wiki/Ubuntu-2404-LTS-GSG)
* [Yocto-based](https://github.com/up-board/up-community/wiki/Yocto-GSG)

**Windows**
* [Microsoft Windows](https://github.com/up-board/up-community/wiki/Setup#Windows)

**RTOS**
* [Zephyr](https://docs.zephyrproject.org/latest/boards/x86/up_squared/doc/up_squared.html)

# Operating System Support 
The support for the UP board family is done through the [forum](http://forum.up-community.org).

For professional clients, customer support and development is also available. For more information please see the [professional services](https://emutex.com/services) page.

## Requesting support for Linux OS 
Before requesting support on the [forum](http://forum.up-community.org) please be sure to be running an updated supported OS and BIOS.

Please download the following [script](https://github.com/up-board/up-community/blob/main/scripts/sysinfo.zip) extract and copy on the target machine.

After that you need to run it like

` sudo ./sysinfo.sh > debug.log`

and include the generated debug.log file in the service request.

if the scripts complain about missing packages and exit you need to follow the instruction and install them


# Development Kits 

* [UP Squared AI Vision and Vision X Developer Kit](https://github.com/up-board/up-community/wiki/UPS_AI_Vision_Kit)

* [UP Squared RoboMaker Pro/Developer Kit](https://github.com/up-board/up-community/wiki/UPS_Robomaker_Kit)

# Virtualization/Container technologies 

Projects that officially support UP SBCs:

* [ACRN on UP Squared](https://projectacrn.github.io/0.2/hardware.html#up-squared-board)



# Development 

## Linux Kernel 

* **UP Pinctrl driver is currenlty being upstreamed. Additional information will be provided once Linux Mainline will include a working driver for the UP Series.**

## Toolkits

* [Intel oneAPI](https://github.com/up-board/up-community/wiki/oneAPI)

## Device Management 

* [Balena.io - formerly Resin.io](https://www.balena.io/docs/learn/getting-started/up-board/nodejs/)
* [Mender.io](https://hub.mender.io/t/up-squared-up2/126)
* [Foundries.io](https://foundries.io)

## IoT Frameworks

* [EdgeX Foundry](https://www.edgexfoundry.org/start/get-started/)
* [Edge Central](https://www.iotechsys.com/products/edge-central/edge-central-installer-download/)
* [KaaIoT](https://www.kaaiot.com/docs/tutorials/device-integration/hardware-guides/connect-up-squared-series-to-kaa-platform)

## AI Frameworks 

* [Intel OpenVINO](https://software.intel.com/en-us/articles/OpenVINO-Install-Linux)

## Robotics Frameworks

* [ROS2](https://www.ros.org/blog/getting-started/)

## Industrial Protocols

* [Getting Started with OPC UA Open62541 and TSN](https://github.com/up-board/up-community/wiki/OPC_UA_Open62541)

# Tutorials 
## Linux 
* [Cloning UP Board disk](https://github.com/up-board/up-community/wiki/Cloning_UP_Board_disk)
* [Enable intel_idle driver](https://github.com/up-board/up-community/wiki/Enable_intel_idle)

## Community Tutorial

* [Setting up display without edid](https://forum.up-community.org/discussion/2329/setting-up-display-without-edid)

## Amazon Web Services (AWS) Greengrass

* [Connecting UP Squared to AWS](https://software.intel.com/en-us/articles/setting-up-a-time-series-for-sensor-data-using-amazon-web-services-aws-greengrass-and-the-up-squared-board)

## Network 

* [Enable PXE boot](https://github.com/up-board/up-community/wiki/Enable_PXE_boot)


## IoT Examples

* [OPC-UA example with Up Squared and Groove Kit](https://github.com/up-board/up-community/wiki/OPC-UA_example_with_Up_Squared_and_Groove_Kit)
