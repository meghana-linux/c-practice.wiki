## Operating System Doubts
1. Whats the relation between block size in file system and page size in memory management system?   

2. If there is a processP1 ,if we keep on allocating memory using malloc, finally malloc will return error, so this means tht the space allocated to P1 has been exhausted (but this doesn’t mean there is no memoy in main memory) => OS is responsible for creating a specific amount of space to each process , on what basis is this done?   

3. P1 (100MB), P2(3GB) does both P1 and P2 get the same of memory space allocated?

4. What do u mean when someone says “ is the system 64/32 bit machine” => does it imply to 64/32bit operating system or does it refer to computer bus width?

5. How to run 64bit application on a 32bit machine?

6. Interrupt being handled from kernel space ==> user space.
               Can we control the interrupts on basis of CPU core....whats present at cat /proc/interrupts/cpu0 etc..


7. what happens to an open file descriptor when exec is used
On UNIX-based systems, child processes are typically spawned using a form of fork() and exec(), and the child process always inherits from its parent any file descriptors that do not have the close-on-exec flag set. 
https://wiki.sei.cmu.edu/confluence/display/c/FIO22-C.+Close+files+before+spawning+processes
https://www.tldp.org/LDP/lpg/node12.html

********************************************************************************************************

                      fcntl - manipulate file descriptor

SYNOPSIS
       #include <unistd.h>
       #include <fcntl.h>

       int fcntl(int fd, int cmd, ... /* arg */ );

DESCRIPTION
       fcntl() performs one of the operations described below on the open file descriptor fd.  The operation is determined by cmd.

       fcntl()  can  take  an optional third argument.  Whether or not this argument is required is determined by cmd.  The required argument type is indicated in parentheses after each cmd name (in
       most cases, the required type is int, and we identify the argument using the name arg), or void is specified if the argument is not required.

       Certain of the operations below are supported only since a particular Linux kernel version.  The preferred method of checking whether the host kernel supports a  particular  operation  is  to
       invoke fcntl() with the desired cmd value and then test whether the call failed with EINVAL, indicating that the kernel does not recognize this value.

********************************************************************************************************

   Duplicating a file descriptor
       F_DUPFD (int)
              Find  the  lowest numbered available file descriptor greater than or equal to arg and make it be a copy of fd.  This is different from dup2(2), which uses exactly the descriptor speci‐
              fied.

              On success, the new descriptor is returned.

              See dup(2) for further details.

       F_DUPFD_CLOEXEC (int; since Linux 2.6.24)
              As for F_DUPFD, but additionally set the close-on-exec flag for the duplicate descriptor.  Specifying this flag permits a program to avoid an additional fcntl()  F_SETFD  operation  to
              set the FD_CLOEXEC flag.  For an explanation of why this flag is useful, see the description of O_CLOEXEC in open(2).

   File descriptor flags
       The  following commands manipulate the flags associated with a file descriptor.  Currently, only one such flag is defined: FD_CLOEXEC, the close-on-exec flag.  If the FD_CLOEXEC bit is 0, the
       file descriptor will remain open across an execve(2), otherwise it will be closed.

       F_GETFD (void)
              Read the file descriptor flags; arg is ignored.

       F_SETFD (int)
              Set the file descriptor flags to the value specified by arg.


Reference : https://www.geeksforgeeks.org/ipc-shared-memory/
       In multithreaded programs, using fcntl() F_SETFD to set the close-on-exec flag at the same time as another thread performs a fork(2) plus execve(2) is vulnerable to a race condition that  may
       unintentionally leak the file descriptor to the program executed in the child process.  See the discussion of the O_CLOEXEC flag in open(2) for details and a remedy to the problem. 

A total of four copies of data are required (2 read and 2 write). So, shared memory provides a way by letting two or more processes share a memory segment. With Shared Memory the data is only copied twice – from input file into shared memory and from shared memory to the output file.


IMP NOTE ABOUT shmaddr argument in shmat FUNCTION :
https://stackoverflow.com/questions/29580251/understand-shmat-and-attachment-to-the-process-memory
Better to give it as  so that kernel picks up the available memory form the caller's process address space(makes usre it is page aligned) else if user wants to give an address he has to give it from HEAP, page aligned


********************************************************************************************************

8.
If threads are spawning processes then how are the file descriptors handle, inc ase after spawning exec is invoked then what happens?


## Coding Questions
(1.) Malloc related question   
#include <stdio.h>   
int main() {   
int *ptr;   
  while(ptr)   
         ptr = malloc(1024*1024*1024);   
   
  return 0;   
}   
after sometime, malloc fails ==> does tht mean the heap allocated to this specific process has been exhausted? y cant ptr retrun address from physical memory? who decides what shld be the memory allocated to each individual process
 
(2) C program to find the num of CPU cores 
int main()
{
unsigned int eax=11,ebx=0,ecx=1,edx=0;

asm volatile("cpuid"
        : "=a" (eax),
          "=b" (ebx),
          "=c" (ecx),
          "=d" (edx)
        : "0" (eax), "2" (ecx)
        : );

printf("Cores: %d\nThreads: %d\nActual thread: %d\n",eax,ebx,edx);
}




The problem with pipes, fifo and message queue – is that for two process to exchange information. The information has to go through the kernel.

    Server reads from the input file.
    The server writes this data in a message using either a pipe, fifo or message queue.
    The client reads the data from the IPC channel,again requiring the data to be copied from kernel’s IPC buffer to the client’s buffer.
    Finally the data is copied from the client’s buffer.


**********************************************************************************************************************

PROTOCOL QUESTION : 
(1) How to decide for a given design, to choose SPI or I2C
            NOTE : I2C power consumption si more ==> Bcoz over I2C no of bits transmitted will be more , as we have to send 7bit I2C slave address....also I2C can run longer distances when compared with SPI, I2C count of slaves are limited by BUS capacitance., I2C supports multi master mode whereas SPI doesn't, SPI uses more no of IO's when comapred with I2C-SDA & SCL,  

(2) how to select multiple slaves at the same time in SPI


LINUX KERNEL :
(1) how to detect deadlock in linux kernel.
               https://en.wikibooks.org/wiki/Linux_Applications_Debugging_Techniques/Deadlocks
               https://stackoverflow.com/questions/20892822/how-to-use-lockdep-feature-in-linux-kernel-for-deadlock-detection
               https://www.researchgate.net/publication/221033382_Static_Deadlock_Detection_in_the_Linux_Kernel/link/560dfe7908aeed9d13755a92/download

(2) init_completion

(3) Zero-Copy in Linux with sendfile() and splice() 

(4) CPU_ZERO()  ; https://www.gnu.org/software/libc/manual/html_node/CPU-Affinity.html

(5) Linux AXI DMA access from user space
             https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18842418/Linux+DMA+From+User+Space


BOARDBRING UP :
(1) Difference between bootloader and u-boot
                What are configured in uboot and where? like eth,serial console,power tree,clock tree, etc..

(2) Howto debug if BOOTROM code doesnt get executed?

(3)How to debug whether the correct boot partition is being chosen by BOOTROM code or no?

