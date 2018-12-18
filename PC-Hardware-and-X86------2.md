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
I use -g to add debug information. And locale the issue code. It is inb(STATUS_PORT).
But I do not know what it is wrong and why it is core dump. I guess it may be related to the privilege.
In order to confirm this solution, I write another[/home/albert/project/test2.jpg](/home/albert/project/test2.jpg)