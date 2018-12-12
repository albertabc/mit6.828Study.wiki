# Day 2
1. Continue to do lab1 and lesson 1 and 2.
2. Read Appendix A "PC Hardware"
3. Read Appendix B "The boot loader"
4. In order to dive into Appendix B and Exercise 1 in lab1, I decide to go through assembly language as
lab lecture recommended. The book is https://pdos.csail.mit.edu/6.828/2017/readings/pcasm-book.pdf

***
The author of the recommended book is Paul A. Carter
http://pacman128.github.io/pcasm/
The above link may offer a lot of helpness, I think, since it may owned by Paul. Especially there is sample
code. And I use Linux sample code.

***
### Issue 1
When I try to run the first.asm. I run the command as the textbook said.But I encountered the following issue:

/usr/bin/ld: i386 architecture of input file `first.o' is incompatible with i386:x86-64 output

This issue is mainly because:

1. nasm -f elf first.asm   -f elf = -f elf32 (as its help message)
2. But default I will output x86_64 executable. In fact the mismatch occurs in linking progress.
The resolve method is : gcc -m32 (it is the same with ld -m elf_i386). The it works! 
