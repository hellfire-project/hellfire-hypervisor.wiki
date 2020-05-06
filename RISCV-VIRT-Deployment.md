UNDER CONSTRUCTION!!!

Follow the bellow instructions for deployment on RISCV QEMU platform.

# Compiling the Hellfire Hypervisor

<p align="justify">From the hellfire-hypervisor folder created with <i>git clone</i> command, go to the platform corresponding to your board.  The available platform (folder) is: </p>

* platform/virt


<p align="justify">See that virt is for RISCV64 architecture. In the chosen folder, use the <i>make</i> command to compile the hypervisor with its default configuration, using the pre-installed RISCV toolchain. This process will generate the firmware.bin file. This file contains the hypervisor and bare-metal guests. Example:</p>

```
make
gcc -o genconf ../cfg_reader/genconf.c -lconfig -DRISC_VIRT
#execute first and exit in case of errors
./genconf cfg/test.cfg || (exit 1)
test test2 
#execute and export to a makefile variable the ouput of the script
riscv64-unknown-elf-gcc -DCPU_ID="RISCv 64" -DCPU_ARCH="QEMU VIRT" -DCPU_FREQ=20000000 -march=rv64imafdc -Wall -fpie -ffunction-sections -fdata-sections -DRISCV64 -Wno-duplicate-decl-specifier -Wno-pointer-to-int-cast -Wno-int-to-pointer-cast  -g -c -ffreestanding -nostdlib -fomit-frame-pointer  -DCPU_SPEED=200000000 -DHYPVERSION="v0.12.269 (g68eb7f2)" -I../../arch/riscv/qemu-virt/include -I../../arch/riscv/common/include -I../..//platform/include -I../../sys/lib/include -I../../sys/kernel/include -I../../platform/virt/include -I../..//include \
        ../../sys/lib/libc.c \
        ../../sys/lib/linkedlist.c \
        ../../sys/lib/malloc.c \
        ../../sys/lib/queue.c
riscv64-unknown-elf-gcc -DCPU_ID="RISCv 64" -DCPU_ARCH="QEMU VIRT" -DCPU_FREQ=20000000 -march=rv64imafdc -Wall -fpie -ffunction-sections -fdata-sections -DRISCV64 -Wno-duplicate-decl-specifier -Wno-pointer-to-int-cast -Wno-int-to-pointer-cast  -g -c -ffreestanding -nostdlib -fomit-frame-pointer  -DCPU_SPEED=200000000 -DHYPVERSION="v0.12.269 (g68eb7f2)" -I../../arch/riscv/qemu-virt/include -I../../arch/riscv/common/include -I../..//platform/include -I../../sys/lib/include -I../../sys/kernel/include -I../../platform/virt/include -I../..//include \
        ../../sys/kernel/scheduler.c \
        ../../sys/kernel/vm.c \
        ../../sys/kernel/driver.c
riscv64-unknown-elf-gcc -DCPU_ID="RISCv 64" -DCPU_ARCH="QEMU VIRT" -DCPU_FREQ=20000000 -march=rv64imafdc -Wall -fpie -ffunction-sections -fdata-sections -DRISCV64 -Wno-duplicate-decl-specifier -Wno-pointer-to-int-cast -Wno-int-to-pointer-cast  -g -c -ffreestanding -nostdlib -fomit-frame-pointer  -DCPU_SPEED=200000000 -DHYPVERSION="v0.12.269 (g68eb7f2)" -I../../arch/riscv/qemu-virt/include -I../../arch/riscv/common/include -I../..//platform/include -I../../sys/lib/include -I../../sys/kernel/include -I../../platform/virt/include -I../..//include \
        ../../arch/riscv/common/hal.c \
        ../../arch/riscv/common/tlb.c \
        ../../arch/riscv/common/vcpu.c \
        ../../arch/riscv/common/exception.c \
        ../../arch/riscv/common/hypercall.c

...

riscv64-unknown-elf-objdump -s ../../apps/test2/test2.elf > ../../apps/test2/test2.cnt
riscv64-unknown-elf-objcopy -O binary ../../apps/test2/test2.elf ../../apps/test2/test2.bin
riscv64-unknown-elf-size ../../apps/test2/test2.elf
   text	   data	    bss	    dec	    hex	filename
   7782	     88	   3488	  11358	   2c5e	../../apps/test2/test2.elf
make[1]: Leaving directory '/home/carlos/hyper/hellfire-hypervisor/bare-metal-apps/platform/virt'
0+1 registros de entrada
1+0 registros de saída
262144 bytes (262 kB, 256 KiB) copiados, 0,000737271 s, 356 MB/s
0+1 registros de entrada
1+0 registros de saída
32768 bytes (33 kB, 32 KiB) copiados, 0,000315051 s, 104 MB/s
0+1 registros de entrada
1+0 registros de saída
32768 bytes (33 kB, 32 KiB) copiados, 0,000334139 s, 98,1 MB/s
```

<p align="justify"><b>Note</b>: See the main Makefile in your platform directory. You may want to modify the input configuration file (CFG_FILE). Example:</p>

```make
CFG_FILE = cfg/sample-ping-pong.cfg
```

# Simulating

For simulation type:

```
make reload
```

A new window should be opened with GDB (GNU Debugger) console. To start the simulation type c and press ENTER. Example:

```
GNU gdb (GDB) 8.3.0.20190516-git
Copyright (C) 2019 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
Type "show copying" and "show warranty" for details.
This GDB was configured as "--host=x86_64-pc-linux-gnu --target=riscv64-unknown-elf".
Type "show configuration" for configuration details.
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>.
Find the GDB manual and other documentation resources online at:
    <http://www.gnu.org/software/gdb/documentation/>.

For help, type "help".
Type "apropos word" to search for commands related to "word".
aviso: No executable has been specified and target does not support
determining executable automatically.  Try using the "file" command.
0x0000000000001000 in ?? ()
Loading section .text, size 0x29de lma 0x80000000
Loading section .__drivers_table_init, size 0x20 lma 0x800029e0
Loading section .rodata, size 0x855 lma 0x80002a00
Loading section .data, size 0x1ab8 lma 0x80003258
Loading section .got, size 0x58 lma 0x80004d10
Loading section .got.plt, size 0x10 lma 0x80004d68
Start address 0x800001a6, load size 19827
Transfer rate: 19362 KB/sec, 1321 bytes/write.
(gdb) c
Continuing.
```

The hypervisor output can be seen in the first window. Exemple:

```
===========================================================
prplHypervisor v0.12.269 (g68eb7f2) [May  6 2020, 13:44:40]
Copyright (c) 2016, prpl Foundation
===========================================================
CPU Core:      RISCv 64
Extentions:    ACDFIMSU
ASID size:     16bits
Pages Address  0x80005000
Board:         QEMU VIRT
System Clock:  20MHz
Heap Size:     86Kbytes
Scheduler:     10ms
Guest Tick:    1ms
VMs:           2

Initializing Virtual Machines.
Configuring test VM starting at 0x80040000 RAM address.
Configuring test2 VM starting at 0x80048000 RAM address.
Inter-VM communication hypercalls registered.
UART driver enabled.
Hypercall MTimer Value implemented.
...
```
