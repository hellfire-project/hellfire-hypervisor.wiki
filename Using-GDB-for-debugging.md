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

<p align="justify">Until this point, we didn't load any symbol file (.elf) at GDB. The prplHypervisor and each guest correspond to a different elf file. All these files have the same base virtual address. Therefore, it is not possible to load them at the same time, since they have the same addresses. To choose breakpoints before load the symbol file you can look at the .lst files generated during the compilation. Now, let set your first breakpoint.</p>

<p align="justify"><b>Step 1.</b> Go to the folder of each bare metal application and open its corresponding .lst file.</p>

```
~/prpl-hypervisor/bare-metal-apps/apps/ping/ping.lst
~/prpl-hypervisor/bare-metal-apps/apps/pong/pong.lst
```

<p align="justify">Suppose that you need to check what message the ping application is sending to the pong one. You need to find the address of the SendMessage() function call in the ping.lst file. For example:</p>

```
9d005294:	27bd0020 	addiu	sp,sp,32
9d005298:	03e00008 	jr	ra
9d00529c:	00000000 	nop

9d0052a0 <SendMessage>:
9d0052a0:	27bdfff8 	addiu	sp,sp,-8
9d0052a4:	afa40008 	sw	a0,8(sp)
9d0052a8:	afa5000c 	sw	a1,12(sp)
9d0052ac:	afa60010 	sw	a2,16(sp)
9d0052b0:	8fa7000c 	lw	a3,12(sp)
9d0052b4:	8fa30008 	lw	v1,8(sp)
```

<p align="justify">Now, you need to set a conditional breakpoint to the address 0x9d0052a0. The stop condition is guest ID equal to 1. </p>

<p align="justify"><b>Step 2.</b> In GDB console type: </p>

```
(gdb) break *0x9d0052a0 if ($guestctl1 & 0x3f) == 1
(gdb) command
file ~/prpl-hypervisor/bare-metal-apps/apps/ping/ping.elf
end
```
<p align="justify">The above command will create a conditional breakpoint and load the ping.elf symbol file automatically when the target stops. </p>

<p align="justify"><b>Step 3.</b> Do the same to the function ReceiveMessage on the pong application.</p>

<p align="justify">Find its virtual address:</p>


```
9d0050f0:	27bd0010 	addiu	sp,sp,16
9d0050f4:	03e00008 	jr	ra
9d0050f8:	00000000 	nop

9d0050fc <ReceiveMessage>:
9d0050fc:	27bdffe0 	addiu	sp,sp,-32
9d005100:	afbf001c 	sw	ra,28(sp)
9d005104:	afa40020 	sw	a0,32(sp)
9d005108:	afa50024 	sw	a1,36(sp)
9d00510c:	afa60028 	sw	a2,40(sp)

```

<p align="justify">Set a breakpoint to the address 0x9d0050fc.</p>

```
(gdb) break *0x9d0050fc if ($guestctl1 & 0x3f) == 2
(gdb) command
file ~/prpl-hypervisor/bare-metal-apps/apps/pong/pong.elf
end
```

**Note**: See that the guest ID is 2 to the second guest. 

Use the *info break* GDB command to check your breakpoints:

```
(gdb) info break
Num     Type           Disp Enb Address    What
1       breakpoint     keep y   0x9d0052a0 
	stop only if ($guestctl1 & 0x3f) == 1
        file ~/prpl-hypervisor/bare-metal-apps/apps/ping/ping.elf
2       breakpoint     keep y   0x9d0050fc 
	stop only if ($guestctl1 & 0x3f) == 2
        file ~/prpl-hypervisor/bare-metal-apps/apps/pong/pong.elf
```

Now you are ready to start the target execution. 

## Debugging The Target

<p align="justify">All you need to do is to use the GDB debugging commands as you wish. Additionally, you can use the *monitor* command do send commands direclty to OpenOCD. For example, to halt the target board. </p>

```
(gdb) monitor reset halt
``` 

With the target board in halt state use the *continue* command to resume the execution. 

```
(gdb) continue
Continuing.

Breakpoint 1, 0x9d0052a0 in ?? ()
```

<p align="justify">The target should stop at the SendMessage() call on guest 1. Try to execute step by step, you should be able to see the line of code of your source code that is being executed. </p>

```
(gdb) next                                                                           
61		return ipc_send(target_id, message, size);
```

<p align="justify">In this test, if you type *continue* the target will stop in the second breakpoint, that means, the in the guest 2. </p>

```
(gdb) continue
Continuing.

Breakpoint 2, ReceiveMessage (source=0x240, message=0xc523f9b, bufsz=206726827, 
    block=80) at ../../lib/network.c:27
27	int32_t ReceiveMessage(uint32_t *source, void* message, uint32_t bufsz, uint32_t block){
```

## Printing Variable Values Limitation

<p align="justify">When the target stops at a breakpoint, the Root TLB is disabled. That means, when you show a variable value, it is not getting the correct mapping, and consequently, it you see the wrong value. </p>

<p align="justify">A possible workaround for this limitation is to show the variable address and add the virtual machine memory offset. You can see the memory base address for a virtual machine looking at the ram_base variable in the following file: </p>

```
~/prpl-hypervisor/platform/pic32mz_chipkit_Wifire/include/config.h
```

Example for a virtual machine with a memory address offset of 0x8000. 

```
    ret = 0x40;

(gdb) print ret 
$2 = 80 (wrong value!!)

(gdb) print &ret
$3 = (int32_t *) 0x80007fdc

(gdb) mon mdw 0x8000FFDC (sum of 0x80007fdc + 0x8000)
0x8000ffdc: 00000040 (correct value)
```


