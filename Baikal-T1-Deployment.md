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

<p align="justify">Upload the resulting firmware.hex file to the board using the <i>make load</i> command. Make sure that you have a cable connected to the UART port on your board. The following table shows the required cables for the supported boards.</p>

| Board | Required Cables | Connections |
|--------------------------|------------------------------|----------------------------------|
| Microchip PIC32MZ Connectivity Starter Kit | 2 x Standard A to mini B cables. | Connect the cables to connectors J3 (power) and J11 (UART). |
| Digilent PIC32MZ Chiptkit Wi-Fire | 1 x Standard A to mini B cables. |Connect the cable to connector J1 (power/UART). |
| Microchip PIC32MZ Curiosity board | 1 x Standard A to mini B cables and 1 x Serial to USB adapter. | Connect the mini B cable connector to J3 (power). Use the USB adapter on the UART pins on MikroBus 1. |


Expected *make load* command output.

```
~/prplHypervisor/platform/pic32mz_starter_kit$: make load

stty 115200 raw cs8 -hupcl -parenb -crtscts clocal cread ignpar ignbrk -ixon -ixoff -ixany -brkint -icrnl -imaxbel -opost -onlcr -isig -icanon -iexten -echo -echoe -echok -echoctl -echoke -F /dev/ttyACM0

./pic32prog -S -d /dev/ttyACM0 firmware.hex

Programmer for Microchip PIC32 microcontrollers, Version 2.0.186
Copyright: (C) 2011-2015 Serge Vakulenko
Adapter: STK500v2 Bootloader
Program area: 1d000000-1d1fffff
Processor: Bootloader
Flash memory: 2048 kbytes
Boot memory: 80 kbytes
Data: 131072 bytes
Erase: done
Program flash: ################################# done
Program rate: 6600 bytes per second
```

<p align="justify">During power on, the bootloader will wait for 3 seconds before automatically loading the application. During this time, it is possible to flash a new firmware. Thus, before trying to upload a new firmware, press the reset button on your board and wait for the blinking led. </p>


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
