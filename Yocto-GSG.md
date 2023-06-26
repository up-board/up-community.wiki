# Yocto support for UP family boards  

## Supported Yocto versions 
* Yocto 2.3 (Pyro) - deprecated
* Yocto 2.5 (Sumo) - deprecated
* Yocto 2.7 (Warrior) - deprecated
* [Yocto 3.1 LTS](https://github.com/up-division/meta-up-board) (Dunfell)

## Supported hardware versions
* UP Board (Deprecated)
* UP Board 4000 (Dunfell)
* UP Squared (Dunfell)
* UP Squared V2 (Dunfell)
* UP Core (Dunfell)
* UP Core Plus (Dunfell)
* UP Xtreme (Dunfell)
* UP Squared Pro (Dunfell)
* UP Xtreme i11 (Dunfell)
* UP Squared 6000 (Dunfell)
* UP Xtreme i12 (Dunfell)

# Build Yocto based images for UP for UP family boards 

## Prerequisites 
* a build server with at least 100GB of disk space, check the official [Yocto Project Quick Build Documentation](https://docs.yoctoproject.org/3.1.13/brief-yoctoprojectqs/brief-yoctoprojectqs.html) for more information
* a supported board or gateways from the UP Series
* a USB stick with at least 1Gb of space
* Keyboard, mouse, a screen and an Internet connection

## Build Procedure 

Refer to the relevant [GitHub project for further instructions](https://github.com/up-division/meta-up-board).

# Yocto Evaluation images for UP based systems and boards 

Highlights:

* Linux Kernel 5.15 LTS
* Sato image includes basic GUI
* Container support, includes docker, docker-compose
