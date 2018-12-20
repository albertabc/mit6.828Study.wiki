# Day 3
***
1. lesson 2 lecture
***
## Issue 1
What does it happen if call in/out from user space?

Reproduce:
1. Do test on Ubuntu 16.04
2. Test the first sample code in the text.(In fact, I just copy the code manually. And in order to use inb/outb
function, I insert "include <sys/io.h>" and change lpt_putc to main.

Result:
Segment fault(core dump)

Analyze:
### step 1
I use -g to add debug information. And locale the issue code. It is inb(STATUS_PORT).
But I do not know what it is wrong and why it is core dump. I guess it may be related to the privilege.
In order to confirm this solution, I write another assembly code 

https://github.com/albertabc/mit6.828Study/blob/master/linux-assembly/printer.asm

And then run : gcc -m32 -g -o printer driver.c printer.o asm_io.o and run the ./printer

It is also "core dump". This is correct. And use gdb to debug, it points to an address such as 0x080484eb.
And I use "objdump -d printer | less" and find this address points to "in eax, 0x64" statement.
And FLAGS register: 0286 ---> means this user process cannot run this instruction(**Bit 12 and 13 is "00"**).
### step2
Then I insert a piece of code in driver.c. The new one is https://github.com/albertabc/mit6.828Study/blob/master/linux-assembly/driver.c

1. I run it without sudo, it prints "raise authority failed!". And FLAGS register : 0286
2. Run it with sudo, it works and no core dump. And FLAGS register : 3246 ---> means it run in privilege.(**Bit 12 and 13 is "11"**)

***
## Issue 2
### What is Memory-Mapped I/O?

The related concept is Port-Mapped I/O. The following article is very clear.
https://www.bogotobogo.com/Embedded/memory_mapped_io_vs_port_mapped_isolated_io.php

And in order to avoid the lost of the article, I _**reprint**_ this article into my workspace
https://github.com/albertabc/mit6.828Study/blob/master/useful-doc/lesson2/memory-mapped-io.docx
