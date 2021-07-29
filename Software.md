# Intro 

* [Software Support Overview](https://github.com/up-board/up-community/wiki/software_support_overview)

* [Software Support Roadmap](https://github.com/up-board/up-community/wiki/software_support_roadmap)

# Operating Systems 

* [BIOS Operating Systems and Software Summary Matrix](https://github.com/up-board/up-community/wiki/software_support_overview)

* [List of Operating Systems: Officially Supported and Community](https://github.com/up-board/up-community/wiki/Operating_Systems)


***
Here there are the pages dedicated to the Officially Supported OSs:


**Linux**

* [Ubuntu](https://github.com/up-board/up-community/wiki/Ubuntu)
* [Yocto-based](https://github.com/up-board/up-community/wiki/Yocto)
* [ubilinux™](https://github.com/up-board/up-community/wiki/ubilinux) (not supported for newer releases/versions)

**Windows**
* [Microsoft Windows](https://github.com/up-board/up-community/wiki/Setup#Windows)

**RTOS**
* [Zephyr](https://docs.zephyrproject.org/latest/boards/x86/up_squared/doc/up_squared.html)

# Operating System Support 
The support for the UP board family is done through the [forum](http://forum.up-community.org).

For professional clients, customer support and development is also available. For more information please see the [professional services](https://emutex.com/services) page.

## Requesting support for Linux OS 
Before requesting support on the [forum](http://forum.up-community.org) please be sure to be running an updated supported OS and BIOS.

On Ubilinux/Debian-based distribution we provide a script to collect debug information from the system.

Please download it [here](https://github.com/up-board/up-community/blob/main/scripts/sysinfo.zip) extract and copy on the target machine.

After that you need to run it like

` sudo ./sysinfo.sh > debug.log`

and include the generated debug.log file in the service request.

if the scripts complain about missing packages and exit you need to follow the instruction and install them


# Development Kits 

* [UP Squared AI Vision and Vision X Developer Kit](https://github.com/up-board/up-community/wiki/UPS_AI_Vision_Kit)

* [UP Squared RoboMaker Developer/Pro Kit](https://github.com/up-board/up-community/wiki/UPS_Robomaker_Kit)

# Virtualization/Container technologies 

Projects that officially support UP SBCs:

* [ACRN on UP Squared](https://projectacrn.github.io/0.2/hardware.html#up-squared-board)



# Development 

## Linux Kernel 

* [Compile upboard-4.9 kernel from source](https://github.com/up-board/up-community/wiki/Compile_ubilinux_kernel_from_source)

* [List of Linux Kernels: Officially Supported and Community](https://github.com/up-board/up-community/wiki/Linux_Kernels)

## Toolkits

* [Intel oneAPI](https://github.com/up-board/up-community/wiki/oneAPI)

## IoT Frameworks 

* [Balena.io - formerly Resin.io](https://www.balena.io/docs/learn/getting-started/up-board/nodejs/)
* [Mender.io](https://hub.mender.io/t/up-squared-up2/126)
* [ubiworx](https://github.com/up-board/up-community/wiki/Ubiworx)

## AI Frameworks 

* [Intel OpenVINO](https://software.intel.com/en-us/articles/OpenVINO-Install-Linux)

## Robotics Frameworks

* [ROS](https://github.com/up-board/up-community/wiki/ROS)

## Python Libraries 

* [RPi.GPIO](https://github.com/up-board/up-community/wiki/RPi.GPIO)
* [MRAA/UPM](https://github.com/up-board/up-community/wiki/MRAA/UPM)
* [Adafruit](https://github.com/up-board/up-community/wiki/Adafruit)
* [GrovePi](https://github.com/up-board/up-community/wiki/GrovePi)

## Javascript / Node.js Libraries

* [MRAA/UPM](https://github.com/up-board/up-community/wiki/MRAA/UPM)

## Industrial Protocols

* [Getting Started with OPC UA Open62541 and TSN](https://github.com/up-board/up-community/wiki/OPC_UA_Open62541)

# Media Center 

* [Kodi](https://github.com/up-board/up-community/wiki/Kodi)

# Tutorials 
## Linux 
* [Cloning UP Board disk](https://github.com/up-board/up-community/wiki/Cloning_UP_Board_disk)
* [Enable intel_idle driver](https://github.com/up-board/up-community/wiki/Enable_intel_idle)

## ubilinux 

* [Enable Swap on ubilinux](https://github.com/up-board/up-community/wiki/Enable_Swap_on_ubilinux)

## Community Tutorial

* [Setting up display without edid](https://forum.up-community.org/discussion/2329/setting-up-display-without-edid)

## Amazon Web Services (AWS) Greengrass

* [Connecting UP Squared to AWS](https://software.intel.com/en-us/articles/setting-up-a-time-series-for-sensor-data-using-amazon-web-services-aws-greengrass-and-the-up-squared-board)

## Network 

* [Enable PXE boot](https://github.com/up-board/up-community/wiki/Enable_PXE_boot)


## IoT Examples

* [OPC-UA example with Up Squared and Groove Kit](https://github.com/up-board/up-community/wiki/OPC-UA_example_with_Up_Squared_and_Groove_Kit)
