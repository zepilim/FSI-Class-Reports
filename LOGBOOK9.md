# Work realised in week #9

## Task 1: Frequency Analysis

In this task, our objective is to decipher a ciphertext using a monoalphabetical replacement cipher through frequency analysis.

We first check the ciphertext provided in the `ciphertext.txt` file. Then we run the frequency analysis script `freq.py`:

![task1_img1](./uploads/lb9_tsk1_1.png)
![task1_img2](./uploads/lb9_tsk1_2.png)
![task1_img3](./uploads/lb9_tsk1_3.png)

This will show us the frequency of each letter in the ciphertext, being **1-gram** the frequency of single letters, **2-gram** the frequency of pairs of letters (bigrams), and **3-gram** the frequency of triplets of letters (trigrams).

Now we start by decoding the file, by assuming the most common expressions in the English language. For example, the most common trigram in the file is `ytn`, which we can assume corresponds to `the`, the most common trigram in English. By using the command `tr` we start by replacing all occurrences of a letter with another one and storing the result in a new file, `out.txt`. To complete the decoding, we keep replacing letters based on the frequency analysis, common English and context until we reach a satisfactory result.

![task1_img4](./uploads/lb9_tsk1_4.png)

## Task 2: Encryption using Different Ciphers and Modes

To start this task, we start by checking the manual of the function `openssl` and `enc` to understand how to use them for encryption and decryption.

![task2_img1](./uploads/lb9_tsk2_1.png)

We create then a file called `plaintext.txt` to be used in the encryption and decryption process.

![task2_img2](./uploads/lb9_tsk2_2.png)

We decided to use three types of ciphers: BF, Cast, and AES-128 for the cdc mode. We used the provided commands to encrypt the `plaintext.txt` file using the three ciphers and store the results in different files.

![task2_img3](./uploads/lb9_tsk2_3.png)
![task2_img4](./uploads/lb9_tsk2_4.png)
![task2_img5](./uploads/lb9_tsk2_5.png)
![task2_img6](./uploads/lb9_tsk2_6.png)

After encrypting the file using the three ciphers, we proceed to decrypt them using the same commands but replacing the `-e` flag with `-d`. We can check that the decrypted files match the original `plaintext.txt` file.

![task2_img7](./uploads/lb9_tsk2_7.png)
![task2_img8](./uploads/lb9_tsk2_8.png)

## Task 5: Error Propagation – Corrupted Cipher Text

The objective of this task is to understand how errors propagate in different encryption modes of operation of block ciphers. Specially, we will focus on ECB, CBC and CTR modes. 

Before doing the task, we predicted that:
- In ECB mode, the corruption of a byte in the ciphertext will only affect the corresponding block. The anterior and posterior blocks will remain unaffected.
- In CBC mode, the corruption of a byte in the ciphertext will affect the entire current block during deciphering, and additionally, it will cause an error in the corresponding byte of the next block.
- In CTR mode, the corruption of a byte in the ciphertext will only affect the corresponding byte in the deciphered plaintext.

We'll use the previous file `plaintext.txt` with 3441 bytes. 

![task5_img1](./uploads/lb9_tsk5_1.png)

We encrypt the file using the three modes of operation: ECB, CBC, and CTR.

![task5_img2](./uploads/lb9_tsk5_2.png)

Next, we will corrupt a byte in each of the ciphertext files. We choose to modify the byte at position 150. But before that we create a backup copy of each ciphertext file.

![task5_img3](./uploads/lb9_tsk5_3.png)

We use the Bless hex editor to modify the byte at position 150 in each ciphertext file.

![task5_img4](./uploads/lb9_tsk5_4.png)
![task5_img5](./uploads/lb9_tsk5_5.png)
 
We decrypt each of the corrupted ciphertext files and analyze the results using the `cmp` command.

![task5_img6](./uploads/lb9_tsk5_6.png)

![task5_img7](./uploads/lb9_tsk5_7.png) 

As predicted, corruption has exclusively affected the block containing the corrupted byte.

![task5_img8](./uploads/lb9_tsk5_8.png)

As predicted, the corruption has affected the entire block containing the corrupted byte and also caused an error in the corresponding byte of the next block.

![task5_img9](./uploads/lb9_tsk5_9.png)

As predicted, only the corresponding byte in the plaintext is affected by the corruption.
