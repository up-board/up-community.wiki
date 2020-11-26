# Intro 

[[Software Support Overview]]

[[Software Support Roadmap]]

# Operating Systems 

[[BIOS Operating Systems and Software Summary Matrix]]

[[Operating_Systems|List of Operating Systems: Officially Supported and Community]]

Here there are the pages dedicated to the Officially Supported OSes:

**Linux**

* [Ubuntu](https://github.com/up-board/up-community/wiki/Ubuntu)
* [Yocto-based](https://github.com/up-board/up-community/wiki/Yocto)
* [ubilinux™](https://github.com/up-board/up-community/wiki/ubilinux) (not supported for newer releases/versions)

**Windows**
* [Microsoft Windows](Up_Board_Setup#Windows)

'''RTOS'''
*[https://docs.zephyrproject.org/latest/boards/x86/up_squared/doc/up_squared.html Zephyr]

== Operating System Support ==
The support for Up board family is done through the [http://forum.up-community.org forum].

For professional client is also available custom support and development.For more information please see the [https://emutex.com/services professional services] page.

=== Requesting support for Linux OS ===
Before requesting support on the [http://forum.up-community.org forum] please be sure to be running an updated supported OS and BIOS.

On Ubilinux/Debian based distribution we provide a script to collect debug information from the system.

Please download it [[:File:Sysinfo.zip|here]] extract and copy on the target machine.

After that you need to run it like

 sudo ./sysinfo.sh > debug.log

and include the generated debug.log file in the service request.

if the scripts complain about missing packages and exit you need to follow the instruction and install them


== Development Kits ==

[[UP Squared AI Vision X Developer Kit|UP Squared AI Vision and Vision X Developer Kit]]
<br>
[[UP Squared RoboMaker Developer Kit]]

== Virtualization/Container technologies ==

Projects that officially support UP SBCs:

*[https://projectacrn.github.io/0.2/hardware.html#up-squared-board ACRN on UP Squared]



== Development ==

=== Linux Kernel ===
[[Compile_ubilinux_kernel_from_source| Compile upboard-4.9 kernel from source]]

[[Linux_Kernels|List of Linux Kernels: Officially Supported and Community]]

=== IoT Frameworks ===

*[https://www.balena.io/docs/learn/getting-started/up-board/nodejs/ Balena.io - formerly Resin.io]
*[https://hub.mender.io/t/up-squared-up2/126 Mender.io]
*[[Ubiworx|ubiworx]]

=== AI Frameworks ===

*[https://software.intel.com/en-us/articles/OpenVINO-Install-Linux Intel OpenVINO]

=== Robotics Frameworks ===

*[[ROS|ROS]]

=== Python Libraries ===

*[[RPi.GPIO|RPi.GPIO]]
*[[MRAA/UPM|MRAA/UPM]]
*[[Adafruit|Adafruit]]
*[[GrovePi|GrovePi]]

=== Javascript / Node.js Libraries ===

*[[MRAA/UPM|MRAA/UPM]]

=== Industrial Protocols ===

*[[OPC UA Open62541|Getting Started with OPC UA Open62541 and TSN]]

== Media Center ==

*[[Kodi|Kodi]]

== Tutorials ==

=== Linux ===
*[[Cloning UP Board disk|Cloning UP Board disk]]
*[[Enable_intel_idle|Enable intel_idle driver]]

=== ubilinux ===

*[[Enable_Swap_on_ubilinux|Enable Swap on ubilinux]]

[[Category:Software]]

=== Community Tutorial ===

[https://forum.up-community.org/discussion/2329/setting-up-display-without-edid| Setting up display without edid]

=== Amazon Web Services (AWS) Greengrass ===

*[[Connecting UP Squared to AWS]]

=== Network ===

*[[Enable_PXE_boot|Enable PXE boot]]


=== IoT Examples ===

*[[OPC-UA example with Up Squared and Groove Kit]]
