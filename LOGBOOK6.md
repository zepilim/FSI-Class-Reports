# Work realised in week #6

## Environment Setup

For this lab, we start by deactivating the deactivating the randomization of addresses, because it will be useful to know the location of some relevant addresses to the tasks.

![task0_img1](./uploads/lb6_tsk0_1.png)

## Task 1: Crashing the Program

We started by connecting to the server which runs `10.9.0.5` and we open a second terminal with the serverside.
We run the program normally using the first terminal, the client terminal (the one in the left) so we can see what happens in the serverside. We obtained the following:

![task1_img1](./uploads/lb6_tsk1_1.png)

With this we can get some valueable information, specially some addresses that will be useful for future tasks.

Now focusing on the goal of the task: **crash the program**. We can simply send the input `%s`, since the string format will fetch the address positioned above the position of the same in the stack and print the string q is in that address. Since the program was not expecting to have to contain a string is that location, this zone will most likely be outside the virtua memory of the process.

![task1_img2](./uploads/lb6_tsk1_2.png)

As demonstrated in the image above, the program crashes as expected. We can see in the server terminal that the message `(^_^)(^_^) Return properly (^_^)(^_^)` is not printed.

## Task 2: Printing Out the Server Program’s Memory

### Task 2. A: Stack Data

In order to print the stack data, we define the beginning of the stack as the letters `FNAF` (`46414e46` in hexadecimal) and the rest of the input as being `%x` until we find the hexadecimal code of these letters. To do this, we will modify the Python code provided to create and save the string in a file called `badfile` during the rest of the tasks. The code used is the following:

![task2a_img1](./uploads/lb6_tsk2_2.png)

Using the `badfile` file, we send its content to the server program and we obtain the following output:

![task2a_img2](./uploads/lb6_tsk2_1.png)

Observing the output, we can see that the last printed numbers are the numbers we were looking for (`46414e46`), so we need 63 `%x` to print intermediate addresses until we reach the address that contains the first 4 bytes of data, which corresponds to the 64 `%x`.

### Task 2. B: Heap Data

Now that we know where the data is stored, we can easily find out what secret message is stored in the `0x080b4008` address. To do this, we simply replace the first 4 bytes of the message with `\x08\x40\x0b\x08` (since the machine is small-endian) and replace the last `%x` with `%s` to print the string stored in that address. The code used is the following:

![task2b_img1](./uploads/lb6_tsk2_3.png)

Then sending the new string created for the server, we get the following:

![task2b_img2](./uploads/lb6_tsk2_4.png)

If we look at the end of the output we can observe the secret message, which in this case was `A secret message`.

## Task 3: Modifying the Server Program’s Memory
### Task 3. A: Change the value to a different value

This task is similar to 2. B, so just change the first 4 bytes of the message to `\x68\x50\x0e\x08` and replace the %s with a `%n`, which writes in memory the number of characters written up to their position.

![task3a_img1](./uploads/lb6_tsk3_1.png)

Then sending the new string created for the server, we get the following:

![task3a_img2](./uploads/lb6_tsk3_2.png)

As we can see, the value of the target variable has changed to `0x000000ec`.

### Task 3. B: Change the value to 0x5000

This task is similar to the previous one, but, in this case, we just have to change the penultimate value from `%x` to `%nx`, where `n` is the number of characters needed to reach `0x00005000` (`20480` in decimal). We started by sending to the server a message only with the initial 4 bytes and 63 `%x` and counted that 233 characters were printed.

![task3b_img1](./uploads/lb6_tsk3_3.png)

![task3b_img2](./uploads/lb6_tsk3_4.png)

Therefore, our value of `n` will be `20480-233`, which results in `20247`. By entering this value as the `n` in `%nx` and replacing this in 63 `%x`, when sending this message to the server we then get the following result:

![task3b_img3](./uploads/lb6_tsk3_5.png)
![task3b_img4](./uploads/lb6_tsk3_6.png)
![task3b_img5](./uploads/lb6_tsk3_7.png)

We can observe that the value of the target variable is `0x00005000`, as intended.

## Question 2

### CWE-134 Analysis

CWE-134 (Use of Externally-Controlled Format String) describes vulnerabilities that occur when a program uses an externally-controlled format string without proper sanitization. **The format string does not need to be on the stack for a vulnerability to exist** - the fundamental problem is allowing untrusted input to be used as a format string in `printf()` or similar functions.

The vulnerability exists because:
- Functions like `printf()` interpret format specifiers (`%x`, `%s`, `%n`, etc.)
- When controlled by an attacker, these specifiers can read or write arbitrary memory
- The format string location (stack or heap) only affects **which specific attacks are possible**, not the existence of the vulnerability

### Attacks that wouldn't work if the format string were on the heap

#### **Task 2.B: Reading the secret message**
**Would NOT work**

This attack depends on placing the target address in the first 4 bytes of our input and using `%s` to read from that address. It works because:
- The format string is on the stack
- We calculated that 64 `%x` reach the beginning of our input
- The argument pointer traverses the stack until it points to our injected address

**Why it wouldn't work with format string on the heap:**
- The `%x` specifiers would continue traversing the **stack**
- The injected address would be on the **heap**
- The argument pointer would never reach the address stored on the heap

#### **Tasks 3.A and 3.B: Modifying the target variable**
**Would NOT work**

These follow the same logic as Task 2.B:
- We place the `target` variable's address at the beginning of our input
- We use `%x` to traverse the stack until reaching our input
- We use `%n` to write to the pointed address

**Why they wouldn't work:**
- The address would be on the heap, but the specifiers process stack data
- The `%n` couldn't access the address stored on the heap
- Impossible to synchronize the argument pointer (stack) with the target address (heap)

#### **Task 1: Crashing the Program**
**Would STILL work**

This attack uses a simple `%s` that attempts to read from an invalid stack address, causing a crash. The format string location is irrelevant.

#### **Task 2.A: Stack Data**
**Would STILL work**

This attack uses multiple `%x` to print stack values. It doesn't depend on injecting addresses into the format string.

### Conclusion

Format string vulnerabilities exist regardless of the format string location. However, **attacks that depend on injecting addresses into the format string and referencing them** (Tasks 2.B, 3.A, 3.B) **require the format string to be on the stack**. This is because:

1. The variadic argument pointer (`va_list`) traverses the stack
2. For successful write/read attacks, the injected address must be in this pointer's path
3. If the format string is on the stack, the pointer reaches our injected data
4. If it were on the heap, there would be a disconnect between data location (heap) and where the pointer searches (stack)

Simple attacks like **crashing the program or reading stack data** (Tasks 1 and 2.A) work regardless of location, as they don't depend on this critical synchronization.