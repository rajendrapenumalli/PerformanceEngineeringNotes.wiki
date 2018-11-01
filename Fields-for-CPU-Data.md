us: userspace 				
sy: system calls 			
ni: nice 							
id: idle 							
wa: wait 							
hi: hardware interrupts 	
si: software interrupts 	
st: steal time 					

#userspace:
Applications and other programs running in user space, i.e., not in the kernel.

#system calls
Kernel level functions. This does not include CPU time taken by the kernel itself, just the kernel system calls.

#nice 
Processes that are running at a positive nice level.

#idle
idle time, i.e., time not used by any running process.

#wait
CPU cycles that are spent waiting for I/O to occur. This is wasted CPU time.

#hardware interrupts 
CPU cycles that are spent dealing with hardware interrupts.

#software interrupts 
CPU cycles spent dealing with software-created interrupts such as system calls.

# steal time
The percentage of CPU cycles that a virtual CPU waits for a real CPU while the hypervisor is servicing another virtual processor.