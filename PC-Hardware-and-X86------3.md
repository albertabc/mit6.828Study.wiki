# Day 4
***
1. Do Lab1 and all its exercises
2. Read Boot Loader source code
2. Study Appendix B "The boot loader"
***
## Issue 1
### What is real mode? And what is protect mode?

(1). Both are CPU operation mode

(2). For real mode, the name "Real" is just a symbol opposite to "Protect". Whilst, "real mode" means every routine can manipulate every instruction and in fact, it can manipulate "Real" memory directly.

(3). For protect mode, it will offer a more useful set of services than real mode offers and help "protect" the whole machine to avoid some harmful operations.

(4). After understanding the above 3 points, the addressing mode is the key important difference.
***
## Issue 2
### What the following piece of code mean in boot.S?

![A20 part in boot/boot.S](https://github.com/albertabc/mit6.828Study/blob/master/images/A20_boot_S.png)

In _**Appendix B**_, it says:

"If the second bit of the keyboard controller's output port is low, the 21st physical address bit is always cleared; if high, the 21st bit acts normally. The boot loader must enable the 21st address bit using I/O to the keyboard controller on ports 0x64 and 0x60."

In fact, the reason why the boot loader has to do this is also explained by _**Appendix B**_.

"Some early software relied on the hardware ignoring the 21st address bit, so when Intel introduced processors  with more than 20 bits of physical address, IBM provided a compatibility hack that is a requirement for PC-compatible hardware".

Then, I understand this piece of code further.
(1). In computer, in order to r/w keyboard, two chips i8042 and i8048 will be used.

![communicate to keyboard](https://github.com/albertabc/mit6.828Study/blob/master/images/keyboard-control.png)

(2). Only 8042 is useful for us. And i8042 has 4 8-bits register: Status Register, Control Register, Output Buffer, Input Buffer.

(3). CPU communicates with 8042 uses 0x64 and 0x60 ports. 0x64 is so called "control port" and 0x60 is so-called "data port". 

(4). And this code use the second bit in Status Register to "Wait for not busy". Because the Status Register:

Bit 1 : it will be set to 1 when Input Buffer is full, and will be set to 0 when data is fetched by 8042.

Bit 0 : it will be set to 1 when Output Buffer is full, and will be set to 0 when data is fetched by CPU.

### Why use "0x2" to justify "not busy" ?

(1). "test 0x2, %al" means 0x2 & %al, if the temp result is 0, then ZF = 1; else ZF = 0.

(2). "not busy" means "test 0x2, %al" = 0. Because we should make sure input buffer is empty, meanwhile we do not care output buffer since we could discard them.

Then it writes 0xd1 to 0x64 port. In fact, this writes 0xd1 to the Control Register. And 0xd1 means "Be ready to write data to the output port. Then the data from 0x60 will be sent to output port."

So writes 0xdf to 0x60 means writes 0xdf to 8042 output port, the 2nd bit of output is 1. It enables the 21st bits which is A20.

