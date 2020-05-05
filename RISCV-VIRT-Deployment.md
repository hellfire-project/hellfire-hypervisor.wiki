UNDER CONSTRUCTION!!!

Follow the bellow instructions for deployment on RISCV QEMU platform.

# Compiling the Hellfire Hypervisor

<p align="justify">From the hellfire-hypervisor folder created with <i>git clone</i> command, go to the platform corresponding to your board.  The available platform (folder) is: </p>

* platform/virt, or;
* platform/virt32;

<p align="justify">See that virt is for RISCV64 while virt 32 is for RISCV32 architecture. In the chosen folder, use the <i>make</i> command to compile the hypervisor with its default configuration, using the pre-installed RISCV toolchain. This process will generate the firmware.bin file. This file contains the hypervisor and bare-metal guests. Example:</p>

```
put output here!!
```

<p align="justify"><b>Note</b>: See the main Makefile in your platform directory. You may want to modify the input configuration file (CFG_FILE). Example:</p>

```make
CFG_FILE = cfg/sample-ping-pong.cfg
```

# Simulating

You should see the following output on your console:

```
===========================================================
prplHypervsior v0.12.109 (g0c7453e) [May  3 2017, 12:39:08]
Copyright (c) 2016, prpl Foundation
===========================================================
CPU Core:      P5600
Board:         Baikal-T1 board.
System Clock:  850MHz
Heap Size:     41Kbytes                                                         
Scheduler:     5ms                                                              
Guest Tick:    1ms                                                              
VMs:           2                                                                
                                                                                
Initializing Virtual Machines.                                                  
Configuring ping VM starting at 0x80010000 RAM address.                         
Configuring pong VM starting at 0x80018000 RAM address.                         
P5600 core in Vectored Interrupt Mode.                                          
Inter-VM communication hypercalls registered.                                   
UART driver enabled.                                                            
Starting hypervisor execution.                                                  
Measuring Inter VM communication latency.                                       
Target VCPU not initialized.                                                    
Target VCPU not initialized.                                                    
Wait...                                                                         
                                                                                
Round trip latency for messages 64 bytes long.                                  
        Average 197.96 us                                                       
        Worst 213 us                                                            
        Best 198 us                                                             
One way latency for messages 64 bytes long.                                     
        Average 97.99 us                                                        
        Worst 113 us                                                            
        Best 98 us  
...
```
