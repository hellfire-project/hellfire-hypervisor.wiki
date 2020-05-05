Follow the bellow instructions to configure the building environment for RISCV on QEMU platform.

# Running The Install Script

Install the git client.

```bash
sudo apt-get install git
```

Clone the Hellfire Hypervisor repository.

```bash
git clone https://github.com/hellfire-project/hellfire-hypervisor
```

<p align="justify">The git clone command will create a hellfire-hypervisor folder. Now, you can perform the install-tools-qemu.sh script. This script will download and install the packages and tools needed to compile the hellfire-hypervisor. You can find it n the <i>hellfire-hypervisor/bin</i> folder.</p>

```
chmod +x hellfire-hypervisor/bin/install-tools-qemu.sh
sudo hellfire-hypervisor/bin/install-tools-qemu.sh
```

You will need to restart your computer after the installation. The compilation can take several hours.

