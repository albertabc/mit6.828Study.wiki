# Day 2
1. Continue to do lab1 and lesson 1 and 2.
2. Read Appendix A "PC Hardware"
3. Read Appendix B "The boot loader"
4. In order to dive into Appendix B and Exercise 1 in lab1, I decide to go through assembly language as
lab lecture recommended. The book is https://pdos.csail.mit.edu/6.828/2018/readings/pcasm-book.pdf
(1, 2, 3, 4, 6 are done)
5. Learning the http://www.delorie.com/djgpp/doc/brennan/brennan_att_inline_djgpp.html "The Syntax" part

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
The resolve method is : gcc -m32 (it is the same with ld -m elf_i386). Then it works! 

***
### Issue 2
The range of the signed integer representation, for example, 8 bit, one byte.

First, the answer is -128~+127.

The +127 is easy, 0111 1111. But why -128? How -128 is represented in computer?

I study a lot of answers:
1. It is an artificial rule: 2's complement united +0 and -0, so -0 = 1000 0000 identifies -128.(Actually it is logical)
2. In fact, I use the 9th bit to try to make it clear according to the 2's complement. +128 = 0 1000 0000
1's complement: 1 0111 1111; 2's complement: 1 0111 1111 + 1 = 1 1000 0000 = (-128). This is only a comprehensive method. Actually, see the -128 = 1000 0000 as a rule is much clear and no confusion.
3. In depth, modular. For 8 bits, the mod is 256. Yet, -127 mod 256 = 129. So in computer representation, -127 = 129(1000 0001). -128 mod 256 = 128, so the representation, -128 = 128. At this time, I see +128 as unsigned integer.
4. On the other hand, -128 = 1000 0000 is also logical. First, it is certain and no confusion that, -127 = 1000 0001, and according to arithmetic, -128 = 127 - 1 = 1000 0001 - 1 = 1000 0000. But I think it is just the result of the rule -128 = 1000 0000 rather than the reason.

***
### Issue 3
cmp directive and overflow underflow

cmp op1, op2

In fact, it executes op1 - op2, and determines the difference is greater than 0 or not.
For unsigned integer, it is simple. 
But for signed integer, it is a little difficult.
The root cause is the difference < 0 sometimes does not mean op1 < op2 and this is caused by "**overflow**".
One byte for example:
op1 = 127, op2 = -128, op1 - op2 = -1 (On the point of arithmetic, it is 255. But for one byte signed integer,
it is -1). Obviously, op1 > op2, but difference < 0 from cmp directive.

This is because the range of one byte signed integer is -128~+127, at the same time, the cpu cannot differ unsigned and signed data, so it will compute the result and set the FLAGS register. And the programmer should
use the bits in FLAGS to differ the signed and unsigned logically.

**Further, in fact, the less than or greater than is not the result "cmp" directive tell us directly. It is the result of the programmer justification according to the bits in FLAGS since the programmer self knows the operands are signed or unsigned.**

In order to validate above point, I write a simple test code. op1 = 0x7F, op2 = 0x80

    mov byte al, [op1]
    mov byte bl, [op2]
    cmp al, bl
    dump_regs 1

And the result is:
FLAGS = 0A87

![](https://gss0.bdstatic.com/94o3dSag_xI4khGkpoWK1HF6hhy/baike/c0%3Dbaike80%2C5%2C5%2C80%2C26/sign=c33cf50643a98226accc2375ebebd264/cb8065380cd79123bf25e307ad345982b3b780ff.jpg)

Observed: OF = 1, SF = 1, ZF = 0, CF = 1

It can be seen OF is set. This means:

1. If we see 0x7F, 0x80 as unsigned integer, according to ZF = 0, CF = 1 0x7F < 0x80. It is correct.
2. If we see 0x7F, 0x80 as signed integer, according to OF = 1, SF = 1, 0x7F > 0x80 although the difference is negative. It is correct.

***
### Issue 4
What is Big Endian and  Little Endian? Why x86 use Little Endian? How to determine the Endianness?

In fact, these questions are resolved in the text book.
What I want to emphasize is "Why x86 use Little Endian", this is the first time I know the reason.

As the text said, in brief, **it is very logical and it is very convenient for cpu since no extra operation required.**
The byte in AL will be stored to 0x0 (as an example), and AH higher than AL, so the data in AH will be stored in 0x1. This is what means "lower bits in lower address".

This is very natural for CPU although it is not so human r/w behavior.

***
### Issue 5
C function parameters pass

"Under the C calling convention, the arguments of a function are pushed on the stack in the _**reverse**_ order that they appear in the function call."

***
### Issue 6
C function return value

Except floating point, it uses EAX register. Floating point, it uses ST0.

***
### Issue 7
Floating point representation in computer.
It is very important for me and I have to know this.