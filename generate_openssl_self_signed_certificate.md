## Prerequisites
1. This task must be executed on a machine with openssl already installed. If not already installed, run `setup_openssl_windows_default` or `setup_openssl_windows_default` task based on the Linux or Windows machine respectively.
2. Before running any of the CloudAdopt Tasks mentioned in the below sections first run setup_aws_cli_linux_default or setup_aws_cli_windows_default based on the Linux or Windows machine respectively.

## openssl configuration file

Assume the self signed certificate has to be used with nginx server running on AWS VM with public ipaddress `13.201.42.12`. If `example.com` domain is not owned and nginx has to be reached directly by using ipaddress `13.201.42.12` then use `13.201.42.12` for CN field as shown below otherwise use `example.com` for CN field.

<mark>Create a cloudadopt scratchpad with name `openssl_config` and file `opensslconf.txt` with below content</mark>.

````
[req]
default_bits = 2048
prompt = no
default_md = sha256
distinguished_name = dn
req_extensions = req_ext

[dn]
C = IN
ST = KARNATAKA
L = BANGALORE
O = example
OU = example
CN = 13.201.42.12

[req_ext]
subjectAltName = @alt_names

[alt_names]
DNS.1 = example.com
IP.1 = 13.201.42.12

````

## Generate self-signed certificate

Run `generate_openssl_self_signed_certificate_linux_default` or `generate_openssl_self_signed_certificate_windows_default` task based on the Linux or Windows machine respectively. 

Enter below values in sequence when prompted for Linux:

````
1
s3://mybucket/openssl/opensslconf.txt
/tmp/opensslconfig.cnf ubuntu:ubuntu 644
/etc/nginx/ssl/prod/your_domain.crt
/etc/nginx/ssl/prod/your_domain.key
365
````
In case of windows enter below values in sequence when prompted:
````
1
s3://srinj63u-backup/openssl/opensslconf.txt
C:\cloudadopt\opensslconfig.cnf
C:\files\your_domain.crt
C:\files\your_domain.key
365
````

Upon successful run of the task, generated certificate and key files can be found at `/etc/nginx/ssl/prod/your_domain.crt`, `/etc/nginx/ssl/prod/your_domain.key` on Linux machine and `C:\files\your_domain.crt`, `C:\files\your_domain.key` on Windows machine.