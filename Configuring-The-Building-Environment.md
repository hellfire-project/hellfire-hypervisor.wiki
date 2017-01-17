You need to follow the steps below to configure your building and deployment environment. 

# Prerequisites

* Ubuntu 14.04 LTS or higher. It should work on Debian as well.
* A PIC32MZ supported board, see [[Supported Boards | https://github.com/prplfoundation/prpl-hypervisor/wiki/Supported-Boards]]. 
* Cables for the corresponding board. 

# Linux Host Package Requirements

Perform the following commands to install the required packages on Ubuntu 14.04 LTS or higher. 

```bash 
sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt-get install gcc-multilib
sudo apt-get install libc6:i386 libncurses5:i386 libstdc++6:i386
sudo apt-get install libexpat1-dev:i386
sudo apt-get install libX11-dev:i386
sudo apt-get install libXext-dev:i386 
```

## Remove The ModemManager Software Package (optional)

The ModemManager software package scans for modems on individual serial ports when they are plugged in, e.g., to ttyACMx ports. This keeps the port busy for several seconds. To avoid this inconvenience, uninstall it from your system:

```bash
sudo apt-get purge modemmanager
```

If you use modemmanager for other purposes or don't want to uninstall it, skip this step. 

# Third Party Software and Tools

1) Install MPLABX IPE (used to flash the bootloader for the first time). Installation Instructions: http://microchip.wikidot.com/ipe:installation;

2) Install the MTI Bare Metal toolchain. Download page: https://community.imgtec.com/developers/mips/tools/codescape-mips-sdk/download-codescape-mips-sdk-essentials/. Look for the files "Linux x86 MTI Bare Metal 2016.05-03 (297MB)" or "Linux x64 MTI Bare Metal 2016.05-03 (306MB)" depending on your system. **Note**: Do not forget to add the toolchain to your system PATH variable;

3) Install git client;

```bash
sudo apt-get install git
```

4) Install the srecord software package;

```bash
sudo apt-get install srecord
```

5) Install libconfig (used to read the cfg files).

```bash
sudo apt-get install libconfig-dev
```
