<p align="justify">Using GDB (<a href=https://www.sourceware.org/gdb/>The GNU Project Debugger</a>) you can stop and look inside of one or multiple guests. This is a quick tutorial on how to use GDB to debug the prplHypervisor and guests with the OpenOCD and BB probe. First, make sure that you  <a href=https://github.com/prplfoundation/prpl-hypervisor/wiki/Connecting-a-Bus-Blaster-probe-to-a-Digilente-Chipkit-Wi-Fire-board>connected the BB probe to your board</a>  have installed the <a href=https://github.com/prplfoundation/prpl-hypervisor/wiki/OpenOCD> correct version of OpenOCD </a>on your host machine.</p>

## Debugging scenery example

<p align="justify"><b>Step 1</b>.Suppose that you have a virtualized system composed by two guests, and you need to debug the communication between them. First, compile and load the ping-pong example. Go to the Chipkit Wi-Fire platform folder and make sure that you have the CFG_FILE as cfg/sample-ping-pong.cfg. After, perform <i>make</i> and <i>make load</i> commands.</p> 

```
~/prpl-hypervisor/platform/pic32mz_chipkit_Wifire/$ make && make load 
```

<p align="justify"><b>Step 2</b>. From the Chipkit Wi-Fire platform folder execute the openOCD.

```
~/prpl-hypervisor/platform/pic32mz_chipkit_Wifire/$ sudo openocd -f debug/dp_busblaster.cfg -f debug/wifire     .cfg -c "init"
```

<b>Step 3</b>. In another terminal, but still in the Chipkit Wi-Fire platform folder, run the GDB passing the gdbinit file as parameter.

```
~/prpl-hypervisor/platform/pic32mz_chipkit_Wifire/$ mips-mti-elf-gdb -x debug/gdbinit
```
