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

### Investigation with GDB

We started by creating an empty `badfile` and then debugging the program to find critical memory addresses:

![task3_img1](./uploads/lb5_tsk3_1.png)

Then we ran the program first to confirm it works and returns properly:

![task3_img2](./uploads/lb5_tsk3_2.png)

Next, we started debugging with GDB. We set the environment to match the actual execution environment (as explained in the guide) and set a breakpoint at the `bof` function:

![task3_img3](./uploads/lb5_tsk3_3.png)

After the breakpoint was hit, we executed `next` to move past the function prologue (so that `ebp` points to the current stack frame):

![task3_img4](./uploads/lb5_tsk3_4.png)

Now we can extract the critical memory addresses:

![task3_img5](./uploads/lb5_tsk3_5.png)

### Calculating the Attack Parameters

From the GDB investigation, we obtained:

- ebp: `0xffffcae8`
- buffer address: `0xffffca7c`

We calculated the following values for our exploit:

1. **offset** (location of return address relative to buffer start):

    - Formula: `ebp - buffer_address + 4`
    - Calculation: `0xffffcae8 - 0xffffca7c + 4 = 108 + 4 = 112`
    - The `+4` accounts for the saved ebp (4 bytes), placing us at the saved return address


2. **ret** (new return address pointing to our shellcode):

    - Formula: `buffer_address + offset_to_shellcode`
    - We chose: `ret = 0xffffcae8 + 400`
    - This points well into the NOP sled region where our shellcode will be
    - Result: `ret = 0xffffcc70` (approximately, the exact value used was `0xffffcae8 + 400`)


3. **start** (where to place shellcode in the 517-byte payload):

    - We placed it near the end: `start = 517 - len(shellcode)`
    - This ensures the shellcode is in a safe region after the overflow

### Exploit Implementation

We modified `exploit.py` with the values calculated above:

![task3_img6](./uploads/lb5_tsk3_6.png)

### Successful Attack

After running the exploit script and executing the vulnerable program, we successfully obtained a root shell:

![task3_img7](./uploads/lb5_tsk3_7.png)

