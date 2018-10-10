Follow the bellow instructions to configure the building environment for PIC32MZ platform.

# List of tools to be Installed

* Codescape GNU Tools Package 2016.05-03 for MIPS MTI Bare Metal x86_64;
* MPLABX IPE.

# Running The Install Script

**Note**: The installation script supports only 64-bit systems. If you are running a Linux 32-bit you need to install the required tools manually, see [[here | https://github.com/hellfire-project/hellfire-hypervisor/wiki/Configuring-The-Building-Environment-Manually]].


Install the git client.

```bash
sudo apt-get install git
```

Clone the prplHypervisor&trade; repository.

```bash
git clone https://github.com/hellfire-project/hellfire-hypervisor
```

<p align="justify">The git clone command will create a hellfire-hypervisor folder. Now, you can perform the install-tools.sh script. This script will download and install the packages and tools needed to compile the hellfire-hypervisor. You can find the install-tools.sh script in the <i>hellfire-hypervisor/bin</i> folder.</p>

```
chmod +x hellfire-hypervisor/bin/install-tools-pic32mz.sh
sudo hellfire-hypervisor/bin/install-tools-pic32mz.sh
```

Follow the instruction on the screen. You will need to restart your computer after the installation.

If you have any problem with the *install-tools.sh* script, please, install the tools and packages manually following the steps [[here | https://github.com/hellfire-project/hellfire-hypervisor/wiki/Configuring-The-Building-Environment-Manually]].

