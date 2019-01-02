# Day 4
***
1. Do Lab1 and all its exercises
2. Read Boot Loader source code
2. Study Appendix B "The boot loader"
***
## Issue 1
What is real mode? And what is protect mode?

(1). Both are CPU operation mode

(2). For real mode, the name "Real" is just a symbol opposite to "Protect". Whilst, "real mode" means every routine can manipulate every instruction and in fact, it can manipulate "Real" memory directly.

(3). For protect mode, it will offer a more useful set of services than real mode offers and help "protect" the whole machine to avoid some harmful operations.

(4). After understanding the above 3 points, the addressing mode is the key important difference.
***
## Issue 2
What the following piece of code mean in boot.S?
![A20 part in boot/boot.S](https://github.com/albertabc/mit6.828Study/blob/master/images/A20_boot_S.png)
