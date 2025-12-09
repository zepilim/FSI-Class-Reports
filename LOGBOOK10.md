# Work Realized in week #10

## Environment Setup

We began by editing `/etc/hosts` adding the following entry:
 ```plaintext
 10.9.0.80 www.seedlab-hashlen.com
 ```

Once the hosts file was correctly configured, we proceeded to build and launch the **Docker environment** using:

 ```bash
 $ dcbuild
 $ dcup
 ```

![task0_img1](./uploads/lb10_tsk0_1.png)
![task0_img2](./uploads/lb10_tsk0_2.png)

We can use the following commands to intercart with the Docker container:

```bash
$ docksps
cd8edfff4da8 www-10.9.0.80
$ docksh cd8edfff4da8
root@cd8edfff4da8:/app#
```

## Task 1: Send Request to List Files

We use `uid`1001 and its associated key `123456` from the `key.txt` file in the `LabHome` directory.

To construt the Request we used the name `AntonioMiller`
and the requested string `123456:myname=AntonioMiller&uid=1001&lstcmd=1`

So we ran the following command to calculate the MAC:
![task1_img1](./uploads/lb10_tsk1_1.png)

So the completed request URL was:
```
http://www.seedlab-hashlen.com/?myname=AntonioMiller&uid=1001&lstcmd=1&mac=05af11614ac5aa9e93a0cd4901ecfbe7fb8a8e7fcdd0c76719852d046e0917c3
```

We open the URL in a web browser and checked that the **request was successful** and the files in the `LabHome` directory were listed.
![task1_img2](./uploads/lb10_tsk1_2.png)

## Task 2: Create Padding

Calculating the **Padding** for the message:
- The message used was `123456:myname=AntonioMiller&uid=1001&lstcmd=1`
- Message Size: 45 bytes
- Length in bits: 45 * 8 = 360 bits = 0x168
- Padding: 64 - 45 = 19 bytes

The final padded message was: 
```
"123456:myname=AntonioMiller&uid=1001&lstcmd=1"
"\x80"
"\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00"
"\x00\x00\x00\x00\x00\x00\x01\x68"
```

Converting the padding for future usage in a URL: 
`%80%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%01%68`

### Task 3: The Length Extension Attack

The previously MAC address was `05af11614ac5aa9e93a0cd4901ecfbe7fb8a8e7fcdd0c76719852d046e0917c3`

We divide MAC into 8 parts of 8 hex characters each and then create the `length_ext.c` file:
```c
/* length_ext.c */
#include <stdio.h>
#include <arpa/inet.h>
#include <openssl/sha.h>

int main(int argc, const char *argv[])
{
    int i;
    unsigned char buffer[SHA256_DIGEST_LENGTH];
    SHA256_CTX c;
    
    SHA256_Init(&c);
    
    for(i=0; i<64; i++)
        SHA256_Update(&c, "*", 1);
    
    // MAC: 05af11614ac5aa9e93a0cd4901ecfbe7fb8a8e7fcdd0c76719852d046e0917c3
    c.h[0] = htole32(0x05af1161);
    c.h[1] = htole32(0x4ac5aa9e);
    c.h[2] = htole32(0x93a0cd49);
    c.h[3] = htole32(0x01ecfbe7);
    c.h[4] = htole32(0xfb8a8e7f);
    c.h[5] = htole32(0xcdd0c767);
    c.h[6] = htole32(0x19852d04);
    c.h[7] = htole32(0x6e0917c3);
    
    // Append additional message
    SHA256_Update(&c, "&download=secret.txt", 20);
    SHA256_Final(buffer, &c);
    
    for(i = 0; i < 32; i++) {
        printf("%02x", buffer[i]);
    }
    printf("\n");
    
    return 0;
}
```

Compiled the file using `gcc length_ext.c -o length_ext -lcrypto` and then we execute the prrogram that gave us the new MAC:

![task3_img1](./uploads/lb10_tsk3_1.png)

Then we constructed the URL with new MAC and padding:
```
http://www.seedlab-hashlen.com/?myname=AntonioMiller&uid=1001&lstcmd=1%80%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%01%68&download=secret.txt&mac=ddb5934a5379b4368435920bfcefb499ad578985a7e787f06fc3de3887e6a342
```

We opened the URL in a web browser and checked the **Length Extension Attack was successful**, and we got the content of the `secret.txt` file:
![task3_img2](./uploads/lb10_tsk3_2.png)
