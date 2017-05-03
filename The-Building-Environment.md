<p align="justify"> Before compiling the prplHypervisor&trade; for the first time, you need to setup a building environment on your host machine. An install script will automatize the most of the steps. Around 900MB will be downloaded. </p>

# Prerequisites

* Ubuntu 64-bit 14.04 LTS or higher. It should work on Debian as well;
* A PIC32MZ supported board;
* Cables for the corresponding board. 

**Note**: The installation script supports only 64-bit systems. If you are running a Linux 32-bit you need to install the required tools manually, see [[here | https://github.com/prplfoundation/prpl-hypervisor/wiki/Configuring-The-Building-Environment-Manually]].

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

* [[PIC32MZ platform | https://github.com/prplfoundation/prpl-hypervisor/wiki/Building-Environment-for-PIC32MZ]]
* [[Baikal-T1 platform | ]]

