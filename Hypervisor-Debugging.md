<p align="justify">To debug the Hellfire Hypervisor or guests, you need a JTAG debugger. At this moment, the supported hardware debugger is the Bus Blaster V3c (BB) probe. It is a cheap, yet high-speed debugger designed to support JTAG debugging in various MIPS processors. You can find more information about the BB probe on the Imagination Community <a href=https://community.imgtec.com/developers/mips/tools/mips-debug-and-trace-probes/bus-blaster/>website</a>.</p>

<p align="justify">This wiki will guide you through the debugging of guests on a ChipKit Wi-Fire board using the GDB (The GNU Project Debugger). Before following the instructions, make sure you can compile and load the Hellfire Hypervisor onto your board. </p>

<p align="justify">The following diagram shows the debugging method. A host machine interfaces with the BB probe using USB. The BB probe is connected to the target using JTAG interface. In the host, the OpenOCD daemon is executed and accepts connections from telnet or GDB sections.</p>

<table>
  <tbody>
    <tr>
      <td align="center"><img src="https://github.com/hellfire-project/hellfire-hypervisor/blob/master/doc/images/gdb_bb.jpg" width="800"></td><br>
    </tr>
    <tr>
      <td align="center">Block diagram of the Hellfire Hypervisor debugging scheme.</td>
    </tr>
  </tbody>
</table>

1. [[ Connecting a Bus Blaster probe to a Digilente Chipkit Wi Fire board | https://github.com/hellfire-project/hellfire-hypervisor/wiki/Connecting-a-Bus-Blaster-probe-to-a-Digilente-Chipkit-Wi-Fire-board ]]
2. [[Installing OpenOCD | https://github.com/hellfire-project/hellfire-hypervisor/wiki/OpenOCD]]
3. [[Using GDB for debugging | https://github.com/hellfire-project/hellfire-hypervisor/wiki/Using-GDB-for-debugging]]