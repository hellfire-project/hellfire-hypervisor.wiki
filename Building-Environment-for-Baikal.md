Follow the bellow instructions to configure the building environment for Baikal platform.

# List of tools to be Installed

* Baikal BSP.

# Running The Install Script

Install the git client.

```bash
sudo apt-get install git
```

Clone the prplHypervisor&trade; repository.

```bash
git clone https://github.com/hellfire-project/hellfire-hypervisor
```

<p align="justify">The git clone command will create a hellfire-hypervisor folder. Now, you can perform the install-tools-baikal.sh script. This script will download and install the packages and tools needed to compile the hellfire-hypervisor. You can find the install-tools-baikal.sh script in the <i>hellfire-hypervisor/bin</i> folder.</p>

```
chmod +x hellfire-hypervisor/bin/install-tools-baikal.sh
sudo hellfire-hypervisor/bin/install-tools-baikal.sh
```

Follow the instruction on the screen. You will need to restart your computer after the installation. If you have any problem with the installation script, you can install it manually [[here | https://github.com/hellfire-project/hellfire-hypervisor/wiki/Configuring-the-Building-Enviroment-for-Baikal ]].

