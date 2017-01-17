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

# List of tools to be Installed

* Codescape GNU Tools Package 2016.05-03 for MIPS MTI Bare Metal x86_64;
* MPLABX IPE.

# Running The Install Script

Install the git client.

```bash
sudo apt-get install git
```

Clone the prplHypervisor&trade; repository.

```bash
git clone https://github.com/prplfoundation/prpl-hypervisor
```

<p align="justify">The git clone command will create a prpl-hypervisor folder. Now, you can perform the install-tools.sh script. This script will download and install the packages and tools needed to compile the prpl-hypervisor. You can find the install-tools.sh script in the <i>prpl-hypervisor/bin</i> folder.</p>

```
chmod +x prpl-hypervisor/bin/install-tools.sh
sudo prpl-hypervisor/bin/install-tools.sh
```

Follow the instruction on the screen. You will need to restart your computer after the installation.

If you have any problem with the *install-tools.sh* script, please, install the tools and packages manually following the steps [[here | https://github.com/prplfoundation/prpl-hypervisor/wiki/Configuring-The-Building-Environment-Manually]].