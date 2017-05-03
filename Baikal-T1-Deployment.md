Follow the bellow instructions for deployment on Baikal-T1 boards.

# Compiling the prplHypervisor

<p align="justify">From the prpl-hypervisor folder created with <i>git clone</i> command, go to the platform corresponding to your board.  The available platform (folder) is: </p>

* platform/baikal_t1_board;

<p align="justify">In the chosen folder, use the <i>make</i> command to compile the hypervisor with its default configuration, using the MIPS-MTI toolchain. This process will generate the firmware.bin file. This file contains the hypervisor and bare-metal guests. Example:</p>

```
~/prplHypervisor/platform/baikal_t1_board$: make
gcc -DBAIKAL_T1 -o genconf ../cfg_reader/genconf.c -lconfig
#execute first and exit in case of errors
./genconf cfg/sample-ping-pong.cfg baikal-t1 || (exit 1)
ping pong 
#execute and export to a makefile variable the ouput of the script
mipsel-unknown-linux-gnu-gcc -DCPU_ID="P5600" -DCPU_ARCH="Baikal-T1 board." -DCPU_FREQ=850000000 -EL -O2 -mips32r2 -Wall -Wa,-mvirt  -mno-check-zero-division -msoft-float -fshort-double  -c -ffreestanding -nostdlib -fomit-frame-pointer -G 0 -DHYPVERSION="v0.12.111 (g662ee0a)" -DBAIKAL_T1 -I../../arch/mips/baikal-t1/include -I../../arch/mips/common/include -I../..//platform/include -I../../sys/lib/include -I../../sys/kernel/include -I../../platform/baikal_t1_board/include -I../..//include \
        ../../sys/lib/libc.c \
        ../../sys/lib/linkedlist.c \
        ../../sys/lib/malloc.c \
        ../../sys/lib/queue.c
...


mipsel-unknown-linux-gnu-size ../../apps/pong/pong.elf
   text	   data	    bss	    dec	    hex	filename
  15396	     16	   3472	  18884	   49c4	../../apps/pong/pong.elf
make[1]: Leaving directory '/home/sumatra/hyper/prpl-hypervisor/bare-metal-apps/platform/baikal_t1_board'
0+1 registros de entrada
1+0 registros de saída
65536 bytes (66 kB, 64 KiB) copied, 0,000231322 s, 283 MB/s
0+1 registros de entrada
1+0 registros de saída
32768 bytes (33 kB, 32 KiB) copied, 0,000154802 s, 212 MB/s
0+1 registros de entrada
1+0 registros de saída
32768 bytes (33 kB, 32 KiB) copied, 0,000142737 s, 230 MB/s
```

<p align="justify"><b>Note</b>: See the main Makefile in your platform directory. You may want to modify the input configuration file (CFG_FILE) or CROSS_COMPILER. Example:</p>

```make
CFG_FILE = cfg/sample-ping-pong.cfg

# CROSS Compiler 
CROSS_COMPILER = mipsel-unknown-linux-gnu-
```

# Uploading the firmware

<p align="justify">The TFTP protocol will be used to upload the firmware to the Baikal board. Thus, this tutorial considers that you already have a TFTP server on your host machine. If you need to install a TFTP server, you may want to follow one of the instruction suggestion bellow:</p>

* [[Install, configure and test TFTP server in Ubuntu | https://importgeek.wordpress.com/2013/09/04/install-configure-and-test-tftp-server-in-ubuntu/]]
* [[Installing and testing TFTP server in Ubuntu/Debian | https://mohammadthalif.wordpress.com/2010/03/05/installing-and-testing-tftpd-in-ubuntudebian/]]


Use the Minicom to connect through Baikal's Serial port and to have access to the u-boot. You should see the following output (choose option "U-Boot console"):

```
U-Boot 2014.10-g3084ff7 / SDK 3.00.06 (Apr 20 2016 - 12:12:38)                  
                                                                                
CPU:   MIPS32 P5600 @ 850 MHz (Rev 1.4)                                         
FPU:   Present                                                                  
Cores: 2 (running on CPU0)                                                      
Timer: 425 MHz                                                                  
ECC:   L1 L2 (80800ff0)                                                         
PLLs:  CPU:  850MHz  SATA:1100MHz  ETH: 625MHz                                  
       PCIE:1000MHz  DDR3: 400MHz  AXI: 425MHz                                  
Board: Baikal-T BFK                                                             
       Watchdog enabled                                                         
I2C:   ready                                                                    
SPI:   ready                                                                    
DRAM:  128 MiB                                                                  
NVRAM: ready                                                                    
Rev:   1.6                                                                      
S/N:   1609050921161110305                                                      
SIMD:  ready                                                                    
In:    serial                                                                   
Out:   serial                                                                   
Err:   serial                                                                   
Net:   dwmac.bf05e000, dwmac.bf060000                                           


  --== BFK boot menu ==--

     Boot 1. Boot from internal flash (ramdisk)
     Boot 2. Boot from HDD/USB disk (sda1)
     U-Boot console


Press UP/DOWN to move, ENTER to select

BAIKAL # 
```


# Serial output

<p align="justify">You can make a <i>cat</i> command to the corresponding serial port to see the application’s output. The expected output of the default hypervisor configuration is listed below. The default configuration generates the ping-pong application.</p>

```
===========================================================
prplHypervsior v0.11.112 (ge35a934) [Oct 13 2016, 20:26:29]
Copyright (c) 2016, prpl Foundation
===========================================================
CPU ID:        M5150
ARCH:          Microchip Starter Kit
SYSCLK:        200MHz
Heap Size:     29Kbytes
Scheduler      5ms
VMs:           2

Initializing Virtual Machines.
Configuring ping VM starting at 0x80008000 RAM address.
Configuring pong VM starting at 0x80010000 RAM address.
PIC32mz in Vectored Interrupt Mode.
Inter-VM communication hypercalls registered.
Software reset interrupt (SW1) registered at offset 0x220.
Initializing USB device in Host mode.
USB interrupt vector at 0x240
Device mapping hypercalls registered.
Ethernet PHY at 0
Ethernet interface en0: interrupt 153, MAC address d8:80:39:75:a6:1a
Ethernet device is a SMSC LAN8740A
CP0 Timer interrupt registered at 0x260.
ping VM ID 1
Target VCPU not
pong VM ID 2 initialized.
pong VM: message from VM ID 1: "ping? 5" (8 bytes)
ping VM: message from VM ID 2: "pong!" (6 bytes)
pong VM: message from VM ID 1: "ping? 20" (9 bytes)
ping VM: message from VM ID 2: "pong!" (6 bytes)
pong VM: message from VM ID 1: "ping? 35" (9 bytes)
ping VM: message from VM ID 2: "pong!" (6 bytes)
pong VM: message from VM ID 1: "ping? 50" (9 bytes)
ping VM: message from VM ID 2: "pong!" (6 bytes)
pong VM: message from VM ID 1: "ping? 65" (9 bytes)
...
```
