This section will introduce the OpenOCD and guide through its installation. 

# What is OpenOCD? 

From OpenOCD [[documentation | http://openocd.org/documentation/]]:

<blockquote>
<p align="justify">OpenOCD provides on-chip programming and debugging support with a layered architecture of JTAG interface and TAP support including: </p>

<ul>
<li>(X)SVF playback to faciliate automated boundary scan and FPGA/CPLD programming;</li>
<li>debug target support (e.g. ARM, MIPS): single-stepping,   breakpoints/watchpoints, gprof profiling, etc; </li>
<li>flash chip drivers (e.g. CFI, NAND, internal flash);</li>
<li>embedded TCL interpreter for easy scripting.</li>
</ul>
<p align="justify">Several network interfaces are available for interacting with OpenOCD: telnet, TCL, and GDB. The GDB server enables OpenOCD to function as a "remote target" for source-level debugging of embedded systems using the GNU GDB program (and the others who talk GDB protocol, e.g. IDA Pro).</p>
</blockquote> 

The OpenOCD supports:

* MIPS processors;
* Cheaper hardware debuggers, like the Bus Blaster V3c;
* GDB.

These features make it a complete solution for embedded debugging.


During a debug section you need to able to stop the software execution at a determined address or function, for example, to read the value of the variables, or to execute step by step. Thus, you can configure breakpoints to make the execution to stop as desired. You can use symbols, like function names or a source code line number, to specify a breakpoint. However, at a low level, the debugger probe will consider the virtual address corresponding to your symbol. In a typical virtualized environment, different guests will have different symbols conflicting in the same virtual addresses. Of course, this is not a problem to virtualization since the hypervisor keeps the guests in a different physical address using the virtual memory to map physical to virtual addresses. However, in a virtualized environment, it is necessary to associate the breakpoint's virtual address to the guest to be debugged. 

Under construction...