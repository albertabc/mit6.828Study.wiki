# Day 5
***
1. Read the boot loader source code, main.c
2. Study Appendix B
3. Lab1
***

In fact, there is nothing difficult in main.c. It is mainly for **loading kernel into memory and run**.
***
The following is based on JOS Lab1.

Know the basic ELF, not in details. Something in Lab 1 Lecture is enough. And the following image is much clear.

_**LMA: Load Memory Address -> where the binary will be loaded in physical memory**_

_**VMA: Virtual Memory Address -> where the binary will be executed.**_

![main parts of ELF](https://github.com/albertabc/mit6.828Study/blob/master/images/simple_view_elf.png)

And the following is the phsical memory layout after loading the kernel.

![physical memory layout after loading kernel](https://github.com/albertabc/mit6.828Study/blob/master/images/Loading_kernel_mem_layout.png)

And the last, ELFHDR->e_entry = 0x10000c. **This is the kernel first instruction entry point.**