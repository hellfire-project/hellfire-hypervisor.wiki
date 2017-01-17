<p align="justify"> The prplHypervisor configuration is made through readable configuration files (cfg). During the compilation, the cfg file is read and interpreted to generate the config.h header in the platform folder. The prpl-hypervisor/platform/&lt;platform_board>/cfg folder has some configuration file samples. The cfg files are structured in two main groups: <b>system</b> and <b>virtual_machines</b>. The system group contains system-wide configuration, while the virtual_machines group contains the configuration of each VM. The properties of each group are detailed below. </p>

# Description of System Group Properties


| Propriety | Type | Description | Valid Range |
|-----------------|--------------|----------------------------------------|----------------------------------------|
| debug | Array of strings | Optional list of defines for output messages for debug purposes. | WARNINGS, INFOS, and ERRORS. |
| uart_speed | integer |  Console UART baudrate. | 115200, 57600 and 9600. Other baud rates may be used. |
| scheduler_quantum_ms | integer | Timer interval in milliseconds for the hypervisor scheduler timer. | Positive integers.| 
| guest_quantum_ms | integer | Interval in milliseconds for the virtual timer interrupt injection on guests. | Positive integers greater than or equal to 3. |

## Example of a valid system configuration

```
system = {
   debug =  [ "WARNINGS", "INFOS", "ERRORS"];
   uart_speed = 115200;
   scheduler_quantum_ms = 10;
   guest_quantum_ms = 1;
};
```

<p align="justify"> The scheduler_quantum_ms property determines the interval between guest’s context switching in milliseconds. Thus, a value of 10 means that a guest will perform during 10ms before to be preempted. As the pic32mz does not implements the interrupt pass-through feature, timer interrupts cannot be directly handled by the guests. To emulate guest timer interrupts the hypervisor inject virtual interrupts on the guests in intervals of guest_quantum_ms (in miliseconds). </p>

# Virtual Machines Group Properties Description

| Property | Type | Description | Valid Range 
|-----------------|--------------|----------------------------------------|----------------------------------------|
| app_name | string | Name of the bare-metal application directory. | Any valid bare-metal app directory name. |
| os_type | string | Type of the virtualized OS. |  BARE_METAL | 
| priority | integer | Round-robin scheduler priority. | From 0 to 255. |
| RAM_size_bytes | string | Size of the VM's SRAM. | MEM_SIZE_32KB, MEM_SIZE_64KB, MEM_SIZE_128KB, MEM_SIZE_256KB. |
| flash_size_bytes | string | Size of the VM's FLASH. | MEM_SIZE_32KB, MEM_SIZE_64KB, MEM_SIZE_128KB, MEM_SIZE_256KB, MEM_SIZE_512KB, MEM_SIZE_1MB. | 
| fast_interrupts | Array of strings | List of associated interrupts. Allows for the hypervisor to fast delivery an interrupt to a VM. |  IRQ_ETH | 
| device_mapping |  Array of strings | List of associated devices for virtualized I/O. | PORTA through PORTK, UART1 through UART6, SPI1  through SP6, PM and AD1. | 
| interrupt_redirect |  Array of strings | List of interrupts to redirect to the guest. | All possible IRQs. For example, IRQ_U2RX. See the complete list in pic32mz.h file. |
| memory_maps | Array of properties | Indicate the VM's memory mapping. | Not applicable. | 
| memory_maps.base_addr | integer |  Memory mapping base address | Any virtual address | 
| memory_maps.page_size | string | Memory mapping size  | MEM_SIZE_4KB, MEM_SIZE_8KB, MEM_SIZE_16KB, MEM_SIZE_32KB, MEM_SIZE_64KB, MEM_SIZE_128KB, MEM_SIZE_256KB, MEM_SIZE_512KB, MEM_SIZE_1MB. | 

## Example of a valid virtual_machine configuration

<p align="justify"> The ping VM has 32KB of SRAM, 64KB of FLASH access to PORTH and UART2 through virtualized I/O. The pong VM has 32KB of SRAM and FLASH, access to UART2 through virtualized I/O and a 4KB page mapped for direct peripheral access on base address 0xbf860000. </p>

```
virtual_machines = (
    { 
        app_name = "ping";
        os_type = "BARE_METAL";
        priority = 100;
        RAM_size_bytes = "MEM_SIZE_32KB";
        flash_size_bytes = "MEM_SIZE_64KB";
        device_mapping = [ "UART2", "PORTH" ];
    },
    { 
        app_name = "pong";
        os_type = "BARE_METAL";
        priority = 100;
        RAM_size_bytes = "MEM_SIZE_32KB";
        flash_size_bytes = "MEM_SIZE_32KB";
        device_mapping = [ "UART2" ];
        memory_maps = ({
               base_addr = 0xbf860000;
               page_size = "MEM_SIZE_4KB";
           })
    }
);
```

# memory_maps versus device_mapping

<p align="justify">The property memory_maps is an array of memory addresses and sizes that allows for directly mapped memory areas. It is useful when low virtualization overhead is desired since a guest can have direct access to one or more peripherals. However, it is impossible to separate peripherals that are in the same virtual memory page, like the UARTs in the PIC32MZ. For example, using direct memory mapping is not possible to map UART1 to guest 1 and UART2 to guest 2 and keep them separated. For this case, virtualized I/O is preferable. </p>

<p align="justify">Use the device_mapping property to allow for guests to have access to specific peripherics. Using device_mapping is possible to map UART1 to guest 1 and UART2 to guest 2 and still keep than completely separated. As the hypervisor knows the space address of each peripheral it can control guests accesses to the hardware. When using virtualized I/O, the guest must use read()/write() hypercalls to access the peripherals. Put referece here!. </p>

# interrupt_redirect property

<p align="justify">The PIC32MZ processor does not implement the interrupt pass-through feature making impossible for a guest to handle an interrupt without hypervisor intervention. The prplHypervisor implements interrupt redirection to the guests using the interrupt_redirect property. The interrupts associated with the guest must be indicated in this property. The hypervisor enables the associated interrupts injecting virtual interrupts into the guests when necessary.</p>

<p align="justify">This feature is especially useful when implementing device drivers at guest level since it allows for the guest to receive events generated by hardware controllers. See [[Virtualized I/O | https://github.com/prplfoundation/prpl-hypervisor/wiki/Bare-metal-application-development#virtualized-io]] section.
