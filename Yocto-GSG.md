# Yocto support for UP family boards  

## Supported Yocto versions 
* Yocto 2.3 (Pyro) - deprecated
* Yocto 2.5 (Sumo) - deprecated
* Yocto 2.7 (Warrior) - deprecated
* Yocto 3.1 LTS (Dunfell) - deprecated
* [Yocto 4.0 LTS](https://github.com/up-division/meta-up-board) (Kirkstone)

## Supported hardware versions
* UP Board (Dunfell)
* UP Board 4000 (Kirkstone)
* UP Squared (Kirkstone)
* UP Squared V2 (Kirkstone)
* UP Core (Kirkstone)
* UP Core Plus (Kirkstone)
* UP Xtreme (Kirkstone)
* UP Squared Pro (Kirkstone)
* UP Xtreme i11 (Kirkstone)
* UP Squared 6000 (Kirkstone)
* UP Xtreme i12 (Kirkstone)


# Build Yocto based images for UP for UP family boards 

## Prerequisites 
* a build server with at least 100GB of disk space, check the official [Yocto Project Quick Build Documentation](https://docs.yoctoproject.org/brief-yoctoprojectqs/index.html) for more information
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

Yocto 4.0 Kirkstone evaluation images - TBD
