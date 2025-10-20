# Work realized in weeks #5

## Environment Setup

We start by disabling some operating system defenses, namely address space randomization, and configuring `/bin/sh` to bypass privilege reduction when called through a Set-UID process, using these commands:

![task1_img1](./uploads/lb5_tsk1_1.png)

## Task 1: Getting Familiar with Shellcode

After analyzing the presented code and understanding how it works, we compiled the code stored in `call_shellcode.c` using the make command, since everything required to compile the code was already in the makefile. After compilation, two files were created: `a32.out` and `a64.out`. When run, we saw that they opened shells in the same directory as the files:

![task1_img2](./uploads/lb5_tsk1_2.png)

We tested the included 32-bit shellcode that calls `execve("/bin/sh", ...)` and confirmed the stack is executable (`-z execstack` in gcc).

## Task 2: Understanding the Vulnerable Program

The code in `stack.c` reads up to 517 bytes from `badfile` into `str` and then calls `bof()` which copies that data into a smaller `buffer` using `strcpy()`. This allows a classic stack-based buffer overflow that can overwrite the saved return address; because the program is installed as a root-owned Set-UID binary, a successful exploit can spawn a root shell. We compiled the program as 32-bit with stack protections disabled (`-fno-stack-protector`, `-z execstack`), set ownership to `root` and enabled Set-UID; L1 was set to `172` (100+8*9). The Makefile produces `stack-L1..L4` and `stack-L1-dbg..L4-dbg`; for the task we use the L1 binaries (non-dbg for testing, -dbg for GDB analysis).

![task2_img1](./uploads/lb5_tsk2_1.png)

![task2_img2](./uploads/lb5_tsk2_2.png)

Compile the stack-L1

![task2_img3](./uploads/lb5_tsk2_3.png)

## Task 3: Launching Attack on 32-bit Program

