<p align="justify">Using GDB (<a href=https://www.sourceware.org/gdb/>The GNU Project Debugger</a>) you can stop and look inside of one or multiple guests. This is a quick tutorial on how to use GDB to debug the prplHypervisor and guests with the OpenOCD and BB probe. First, make sure that you  <a href=https://github.com/prplfoundation/prpl-hypervisor/wiki/Connecting-a-Bus-Blaster-probe-to-a-Digilente-Chipkit-Wi-Fire-board>connected the BB probe to your board</a>  have installed the <a href=https://github.com/prplfoundation/prpl-hypervisor/wiki/OpenOCD> correct version of OpenOCD </a>on your host machine.</p>

## Running OpenOCD and GDB

<p align="justify">Suppose that you have a virtualized system composed by two guests, and you need to debug the communication between them. For this case, we will use the ping-pong application as an example of simultaneous debugging of two guests.</p>


<p align="justify"><b>Step 1</b>. Compile and load the ping-pong example. Go to the Chipkit Wi-Fire platform folder and make sure that you have the CFG_FILE as cfg/sample-ping-pong.cfg. After, perform <i>make</i> and <i>make load</i> commands.</p> 

```
~/prpl-hypervisor/platform/pic32mz_chipkit_Wifire/$ make && make load 
```


<p align="justify"><b>Step 2</b>. From the Chipkit Wi-Fire platform folder execute the openOCD.</p>

```
~/prpl-hypervisor/platform/pic32mz_chipkit_Wifire/$ sudo openocd -f debug/dp_busblaster.cfg -f debug/wifire.cfg -c "init"
```


<p align="justify"><b>Step 3</b>. In another terminal, but still in the Chipkit Wi-Fire platform folder, run the GDB passing the gdbinit file as parameter.</p>

```
~/prpl-hypervisor/platform/pic32mz_chipkit_Wifire/$ mips-mti-elf-gdb -x debug/gdbinit
```

<p align="justify">Now you should have the GDB console as showed below. You can use GDB similar to any other situation, for example, executing step by step, reading/writing the variable, etc. The only trick is that every breakpoint you configure must be associated with a guest ID to make sure that the target will stop at the correct guest. Otherwise, the target can break to any guest, or even the hypervisor, if they execute the same virtual address.</p>

```
GNU gdb (Codescape GNU Tools 2016.05-03 for MIPS MTI Bare Metal) 7.9.1
Copyright (C) 2015 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying" and "show warranty" for details.
This GDB was configured as "--host=x86_64-pc-linux-gnu --target=mips-mti-elf".
Type "show configuration" for configuration details.
For bug reporting instructions, please see:
<http://imgtec.com/mips-sdk-support/>.
Find the GDB manual and other documentation resources online at:
<http://www.gnu.org/software/gdb/documentation/>.
For help, type "help".
Type "apropos word" to search for commands related to "word".
0x00000000 in ?? ()
The target is assumed to be little endian
scan delay: 20000000 nsec
running in legacy mode
JTAG tap: pic32mz.cpu tap/device found: 0x1720e053 (mfg: 0x029 (MicrochipTechnology), part: 0x720e, ver: 0x1)
target halted in MIPS32 mode due to debug-request, pc: 0xbfc00000
(gdb) 
```

## Setting Breakpoints

<p align="justify">Until this point, we didn't load any symbol file (.elf) at GDB. The prplHypervisor and each guest correspond to a different elf file. All these files have the same base virtual address. Therefore, it is not possible load them at the same time, since they have conflicting addresses. To choose breakpoints before load the symbol file you can look at the .lst files genereted during the compilation. Go to the folder of each bare metal application and open its corresponding .lst file.</p>

```
~/prpl-hypervisor/bare-metal-apps/apps/ping/ping.lst
~/prpl-hypervisor/bare-metal-apps/apps/pong/pong.lst
```

