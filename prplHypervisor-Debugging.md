<p align="justify">To debug the prplHypervisor or guests you need a JTAG debugger. At this moment, the supported hardware debugger is the Bus Blaster V3c (BB) probe. It is a cheap, yet high-speed debug adapter designed for supporting JTAG debug with various MIPS processors. You can find more information about BB probe <a href=https://community.imgtec.com/developers/mips/tools/mips-debug-and-trace-probes/bus-blaster/>here</a>.</p>

<p align="justify">This wiki will guide you through the debugging of guests on a ChipKit Wi-Fire board using the GDB (The GNU Project Debugger). Before following the instructions, make sure you are able to compile and load prplHypervisor to you board. </p>

1. [[Installing OpenOCD | https://github.com/prplfoundation/prpl-hypervisor/wiki/Installing-the-OpenOCD]]