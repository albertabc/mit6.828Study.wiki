
***
Welcome to the mit6.828Study wiki!
***

This wiki will record what problem I meet when I do the assignment, homework and Lab and how I resolve them.

***
# Day 1
## Construct lab environment
1. Official lab1 url https://pdos.csail.mit.edu/6.828/2017/labs/lab1/
2. Official tools page: https://pdos.csail.mit.edu/6.828/2017/tools.html
2. In order to reproduce the class environment, so I clone course's qemu repository into my computer. And two issues
occur:
(1). In fact, there are a lot of external projects in other repository, and they are introduced to this qemu
repository by .gitmodules. When I run the command "git submodule init", it will stuck long time. The root cause is
the git://*** repository cannot be reached by myself. So I open the link on the website and luckily, I opened it. And I found the other https://*** url, so I changed the original repository url.
Note: Only one project is not changed, it is qemu-palcode
(2). When I run "make qemu" in jos, it worked! But still I looked through the GNUmakefile, and found the method to find out my qemu. Then I run "whereis qemu", O, it is not the course's qemu. It is my original version long long ago.
So I write an study.env and run "source study.env". The code in study.env is very simple, it is only one line:
export PATH=<course qemu>/bin:$PATH
I run "make qemu" again, and it also still works. And I check the qemu version, it is the one I expected.

After that, the lab1 environment is ready.