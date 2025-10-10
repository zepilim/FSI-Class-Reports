# Work realized in weeks #4

## Task 1: Manipulating Environment Variables

> For the first step, we used the `printenv` command to visualise the environment variables in the terminal as shown in the following screenshot:

![task1_img1](./uploads/lb4_tsk1_1.png)

> We then used the `printenv PWD` command to visualise the PWD environment variable in the terminal, as per example in the Lab Guide.

![task1_img2](./uploads/lb4_tsk1_2.png)

> After that, we tested the `export` and `unset` commands, which were used to define and eliminate a X environment variable.

![task1_img3](./uploads/lb4_tsk1_3.png)

## Task 2: Passing Environment Variables from Parent Process to Child Process

> In the first step of this task, we have compiled and executed the code in `myprintenv.c` file. The result was stored in a file called `file`, which contained all the environment variables

![task2_img1](./uploads/lb4_tsk2_1.png)

> For the second step, we altered the code using the **GNU nano** editor, and uncommented the second instance of the `printenv()` function and commented the first instance. We then recompiled the code and ran it again, saving the result in a file called `file2`

![task2_img2](./uploads/lb4_tsk2_2.png)

> Next, in the third and final step, we use the `diff` command to detect any differences between the two files, which shown no differences between the files. This allows us to conclude that the environment variables of the parent process are transferred to the child process without loss of information.

![task2_img3](./uploads/lb4_tsk2_3.png)

## Task 3: Environment Variables and `execve()`

> As per requested in the first step, we compile and run the code in the file `myenv.c`, and observe what's shown in the terminal

![task3_img1](./uploads/lb4_tsk3_1.png)

> Next we move to step 2, where we change the last argument of the function `execve()` from `NULL` to `environ`. This causes the environment variables to be displayed in the terminal.

![task3_img2](./uploads/lb4_tsk3_2.png)

> With that we conclude that the last parameter of the `execve()` function corresponds to the environment in which the command is executed. When `NULL` is passed as an argument, no environment variables are shown. However, when `environ`(the user's current environment) is passed as an argument, all the environment variables are shown

## Task 4: Environment Variables and `system()`

> After compiling and executing the code in the `task4.c` file, all environment variables have been displayed, as illustrated in the screen capture that follows. This indicates that the `system()` function passes the environment variables as an array to the `execve()` function.

![task4_img1](./uploads/lb4_tsk4_1.png)

## Task 5: Environment Variable and `Set-UID` Programs

> After creating the code in the ‘task5.c’ file, compile it, define the property as root and make it a Set-UID program, in addition to creating three environment variables (PATH=/usr/bin, LD_LIBRARY_PATH=/home/seed/FSI, X=fsi_rules), when running the program, we observed that all the variables created appear in the child process, except for the variable LD_

![task5_img1](./uploads/lb4_tsk5_1.png)

> Screen capture environment variables demonstrated by printenv, which include LD_LIBRARY_PATH:

![task5_img2](./uploads/lb4_tsk5_2.png)

## Task 6: The PATH Environment Variable and `Set-UID` Programs

> To accomplish this task, we started by creating both files we are going to need, `task6.c`, a code that will run the `ls` command, and `attack`, a code that will indicate whether the process has root access or not

![task6_img1](./uploads/lb4_tsk6_1.png)

![task6_img2](./uploads/lb4_tsk6_2.png)

> We then started by modifying the PATH environment variable to include the directory where we created the files as the first location to search for the requested command. We compile the two files into `task6` and `ls` respectively, and prepare the `task6` to be a Set-UID program with root privileges and run it.

![task6_img3](./uploads/lb4_tsk6_3.png)

> However, if we run the command provided in the statement ($ sudo ln -sf /bin/zsh /bin/sh), the safety mechanism of the ‘sh’ is circumvented. Therefore, when running the program again, the ‘printf’ informs that the process has root permissions

![task6_img4](./uploads/lb4_tsk6_4.png)

## Task 8: Invoking External Programs Using `system()` versus `execve()`

> For this task, we first created a `protected.txt` file that will serve as our demonstration file, to show the difference of using the `system()` opposing to the `execve()` in Set-UID programms.

![task8_img1](./uploads/lb4_tsk8_1.png)

> After that, we compiled the two version of the `catall.c` code, one that uses the `system()` and the other that uses `execve()`

![task8_img2](./uploads/lb4_tsk8_2.png)

> Now we can start checking the attack. We ran the `catall_sys` to show the contents of the `protect.txt` and then we attack it by removing it, which achieves, eliminating the `protect.txt` file.

![task8_img3](./uploads/lb4_tsk8_3.png)

> We recreate the file, and then ran the `catall_exec` to show the contents of the file in the same way and ran it again with the same attack to remove it, but this time doesn't work, showing that the use of `execve()` it's safer than `system()`.

![taks8_img4](./uploads/lb4_tsk8_4.png)