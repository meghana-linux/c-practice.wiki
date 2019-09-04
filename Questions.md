## Operating System Doubts
1. Whats the relation between block size in file system and page size in memory management system?   

2. If there is a processP1 ,if we keep on allocating memory using malloc, finally malloc will return error, so this means tht the space allocated to P1 has been exhausted (but this doesn’t mean there is no memoy in main memory) => OS is responsible for creating a specific amount of space to each process , on what basis is this done?   

3. P1 (100MB), P2(3GB) does both P1 and P2 get the same of memory space allocated?

4. What do u mean when someone says “ is the system 64/32 bit machine” => does it imply to 64/32bit operating system or does it refer to computer bus width?

5. How to run 64bit application on a 32bit machine?

6. Interrupt being handled from kernel space ==> user space.
               Can we control the interrupts on basis of CPU core....whats present at cat /proc/interrupts/cpu0 etc..


7. 
## Coding Questions
1. Malloc related question   
#include <stdio.h>   
int main() {   
int *ptr;   
  while(ptr)   
         ptr = malloc(1024*1024*1024);   
   
  return 0;   
}   
after sometime, malloc fails ==> does tht mean the heap allocated to this specific process has been exhausted? y cant ptr retrun address from physical memory? who decides what shld be the memory allocated to each individual process
 


PROTOCOL QUESTION :+1: 
(1) How to decide for a given design, to choose SPI or I2C
            NOTE : I2C power consumption si more ==> Bcoz over I2C no of bits transmitted will be more , as we have to send 7bit I2C slave address....also I2C can run longer distances when compared with SPI, I2C count of slaves are limited by BUS capacitance., I2C supports multi master mode whereas SPI doesn't, SPI uses more no of IO's when comapred with I2C-SDA & SCL,  

(2) 