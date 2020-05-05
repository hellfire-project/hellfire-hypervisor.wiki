<p align="justify"> Before compiling the Hellfire Hypervisor for the first time, you need to setup a building environment on your host machine. An install script will automatize the most of the steps. Make sure you have Internet connection. </p>

# Prerequisites

* Ubuntu 64-bit 14.04 LTS or higher. It should work on Debian as well;
* A supported board;
* Cables for the corresponding board. 

# List of Packages to be Installed

* gcc-multilib;
* libc6:i386;
* libncurses5:i386;
* libstdc++6:i386;
* libexpat1-dev:i386;
* libX11-dev:i386;
* libXext-dev:i386;
* srecord;
* libconfig-dev;
* git.

# Configuring the Building Environment

Choose your platform:

* [[PIC32MZ platform | https://github.com/hellfire-project/hellfire-hypervisor/wiki/Building-Environment-for-PIC32MZ]]
* [[Baikal-T1 platform | https://github.com/hellfire-project/hellfire-hypervisor/wiki/Building-Environment-for-Baikal]]
* [[RISCV QEMU platform | https://github.com/hellfire-project/hellfire-hypervisor/wiki/The-Building-Environment-for-RISCV-on-QEMU]]

