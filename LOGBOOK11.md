# Work realised in week #11

## Initial Setup

First we start by doing the Container Setup, by building and running docker.

![Docker Setup](./uploads/lb11_tsk0_3.png)

Then we do the DNS Setup, by modifying the `/etc/hosts` file to add the required entries.

![DNS Setup](./uploads/lb11_tsk0_1.png)
![DNS Setup 2](./uploads/lb11_tsk0_2.png)

## Task 1: Becoming a Certificate Authority (CA)

First, we copy the OpenSSL configuration from `/usr/lib/ssl/openssl.cnf` to our working directory with the file name `myCA_openssl.cnf`.

Then we create the directory structure for our CA:

```bash
| Labsetup/
|
|----myCA/
        |
        |----certs/
        |----crl/
        |----newcerts/
        |----index.txt
        |----serial
```

We create the `index.txt` file and the `serial` file with the initial serial number `1000`.

What does each of these directories/files do?
- `certs/`: This directory will store the issued certificates.
- `crl/`: This directory will store the Certificate Revocation Lists (CRLs).
- `newcerts/`: This directory will store newly certificates
- `index.txt`: This file keeps a database of issued certificates.
- `serial`: This file tracks certificate serial numbers.

![CA Directory Structure](./uploads/lb11_tsk1_1.png)

Next we need to edit (with the `nano` editor) the configuration file `myCA_openssl.cnf` to allow certificates with the same subject. We do this by setting `unique_subject = no`, by removing the `#` at the beginning of the line, and also changing the path to the CA directory to point to our `./myCA` directory.

Following that, we now create our self-signed CA.

![Creating CA Private Key](./uploads/lb11_tsk1_2.png)

And this creates two files:
- `ca.key`: CA's private key
- `ca.crt`: CA's public certificate

![CA Created](./uploads/lb11_tsk1_3.png)

We can verify the contents of the CA certificate.

![CA Certificate Details](./uploads/lb11_tsk1_4.png)
![CA Certificate Details 2](./uploads/lb11_tsk1_5.png)

## Task 2: Generating a Certificate Request for Your Web Server

Companies need Certificate Signing Requests (CSRs) to get certificates signed from CAs. 

![Generating Web Server Private Key](./uploads/lb11_tsk2_1.png)

This created the two files:
- `server.key`: Web server's private key
- `server.csr`: Web server's certificate signing request

Modern certificates support multiple domain names through Subject Alternative Names (SANs). So we need to add alternative names to our CSR.

![Creating SAN Config File](./uploads/lb11_tsk2_2.png)

And finally we'll check and examine the CSR

![Examining CSR](./uploads/lb11_tsk2_3.png)


## Task 3: Generating a Certificate for your server

Now we'll use our CA to sign the server's certificate request.

First we need to edit the `myCA_openssl.cnf` file again to allow copying extensions from the request. We do this by setting `copy_extensions = copy` in the `[ CA_default ]` section.

![Editing OpenSSL Config for Extensions](./uploads/lb11_tsk3_1.png)

By default, OpenSSL doesn't copy the Subject Alternative Names from the CSR to the certificate. This setting enables it.

We'll use your CA to sign the server's CSR and we'll be prompted to enter the CA's private key passphrase.

![Signing Server Certificate](./uploads/lb11_tsk3_2.png)

This creates the `server.crt` file, which is the signed certificate for the web server.

We can verify the contents of the server certificate. We'll look for:

``` bash
X509v3 Subject Alternative Name:
    DNS:www.smith2020.com, DNS:www.smith2020A.com, DNS:www.smith2020B.com
```

![Verifying Server Certificate](./uploads/lb11_tsk3_3.png)

## Task 4: Deploying Certificate in an Apache-Based HTTPS Website

Now we'll set up and actual HTTPS web server using the certificate we just created.

We'll copy the certificate and key to the shared volume directory: 

![Copying Certificate and Key to Shared Volume](./uploads/lb11_tsk4_1.png)

In another shell we'll access the container.

![Accessing Container Shell](./uploads/lb11_tsk4_2.png)
![Accessing Container Shell 2](./uploads/lb11_tsk4_3.png)

Next, we'll enable the SSL module and the default SSL site in Apache and put the server running

![Enabling SSL Module and Site](./uploads/lb11_tsk4_4.png)

Now, we'll open Firefox and access our HTTPS website: `https://www.smith2020.com`. And then we'll add the certificate exception since our CA is not trusted by default.

After this, we close and reopen Firefox to ensure the exception is saved and when we access the site again, it loads without any warnings.

![Accessing HTTPS Website](./uploads/lb11_tsk4_5.png)

## Task 5: Launching a Man-In-The-Middle Attack

This task will demonstrate how PKI protects against MITM (Man-In-The-Middle) attacks.

First we'll impersonate `www.example.com` using to our existing Apache server, by adding a new VirtualHost for the target site. And restarting the apache server. Using the same certificate and key as before. 


![Impersonating Example.com](./uploads/lb11_tsk5_1.png)

Then we'll modify our local `/etc/hosts` file to point `www.example.com` to our Apache server's IP address.

![Modifying /etc/hosts](./uploads/lb11_tsk5_3.png)

This will redirect any requests for `www.example.com` to our malicious server.

Now, when we try to access `https://www.example.com`, Firefox will check the certificate presented by our server. Since the certificate is for `www.smith2020.com` and not `www.example.com`, Firefox will display a warning about the certificate not matching the domain.

![Accessing Impersonated Site](./uploads/lb11_tsk5_2.png)

## Task 6: Launching a Man-In-The-Middle Attack with a Compromised CA


What if an attacker manages to compromise a trusted CA and issues a valid certificate for `www.example.com`?

First, we generate a certificate for target domain.

![Generating Certificate for Example.com](./uploads/lb11_tsk6_1.png)

This creates the `example_com.crt` file, which is a valid certificate for `www.example.com` signed by our compromised CA.

Then we copy the `example.crt` and `server.key` to the Apache server's shared volume.

In the container, we'll update the Apache VirtualHost configuration to use the new certificate for `www.example.com` and restart Apache.

![Updating Apache Configuration for Example.com](./uploads/lb11_tsk6_2.png)

Now, we'll access `https://www.example.com` in Firefox again. This time, since the certificate is valid and signed by our compromised CA, Firefox will accept it without any warnings.

![Accessing Example.com with Valid Certificate](./uploads/lb11_tsk6_3.png)