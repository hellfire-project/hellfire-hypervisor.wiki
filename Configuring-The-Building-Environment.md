# Prerequisites

* Ubuntu 14.04 LTS or higher. It should work on Debian as well.
* A PIC32MZ supported board, see [[Supported Boards | https://github.com/prplfoundation/prpl-hypervisor/wiki/Supported-Boards]]. 
* Cables for the corresponding board. 

# Linux Host Packages Requirements

Perform the following commands to install the required packages on Ubuntu 14.04 LTS or superior. 

```bash 
sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt-get install gcc-multilib
sudo apt-get install libc6:i386 libncurses5:i386 libstdc++6:i386
sudo apt-get install libexpat1-dev:i386
sudo apt-get install libX11-dev:i386
sudo apt-get install libXext-dev:i386 
```

## Remove ModemManager Software Package (optional)

The ModemManager software package scans for modems on individual serial ports when they are plugged, e.g. ttyACMx ports. This keeps the port busy for several seconds. To avoid this inconvenience, uninstall it from your system:

```bash
sudo apt-get purge modemmanager
```

4. Third Party Software and Tools

MPLABX IPE already installed (used to flash the bootloader for the first time). You don't need the MPLABX IDE installed, just the IPE;

Installation Instructions: http://microchip.wikidot.com/ipe:installation

MIPS-MTI toolchain already installed;

Download page:
https://community.imgtec.com/developers/mips/tools/codescape-mips-sdk/download-codescape-mips-sdk-essentials/;


	Note: Do not forget to add the toolchain to your system PATH variable. 

git client installed;

sudo apt-get install git

Installed srecord software package;

sudo apt-get install srecord

libconfig used to read the configuration files;

sudo apt-get install libconfig-dev
