## Introduction
Hailo offers a breakthrough microprocessor uniquely designed to accelerate embedded AI applications on edge devices.

## Modules
You can take advantage of this microprocessor on our boards and system using the:

* [Hailo-8 M.2 Module](https://hailo.ai/product-hailo/hailo-8-m2-module/)


## Compatible Boards/Systems

* UP Squared Pro
* UP Xtreme i11

![](https://github.com/up-board/up-community/blob/01313e42025b3bfd19a5acb6c8a02f1eff87e55c/images/hailo%20compatible.PNG)

## Getting Started Guide

After assembling the Hailo-8 M.2 module on our compatible boards/systems, you would need to setup your system with Ubuntu operating system as described in our [tutorial](https://github.com/up-board/up-community/wiki/Ubuntu_20.04).

Boot into the newly setup Operating System, download the prerequisites_setup.sh and tappas_3.12_docker_builder from our [download section](https://downloads.up-community.org/download/hailo-8-setup/) into your board.

From the terminal of your board, go to the folder where you download the setup file, you can now execute the following commands:

`$ chmod +x prerequisites_setup.sh`

`$ ./prerequisites_setup.sh`

Now reboot and then go to the hailo folder

`$ cd ~/hailo/3.12/`

and run the command

`$ ./build_docker.sh`

Now reboot again and you can now use your Hailo-8 module, for example running a sample application

`$ cd ~/hailo/3.12/docker`

`$ ./run_docker.sh`

Note: if you exit the container you can resume running: ./run_docker.sh –resume

`$ cd apps/x86/detection/`

`$ ./detection.sh`


## Sample Application Documentation

The TAPPAS Documentation is included in the tappas_3.12_docker_builder archive.


## SDK and additional Documentation

Please visit the [Hailo Developer Zone](https://hailo.ai/developer-zone/) and sign up to get access to the SDK and additional Documentation.
