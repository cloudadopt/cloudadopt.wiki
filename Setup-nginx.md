User can setup nginx automation by following below steps:
1. Take backup of a successfully running nginx configuration and dependency files.
2. Install nginx and configure it by restoring backup taken in step 1.

## Prerequisites
1. AWS IAM account with permissions AmazonEC2FullAccess, AmazonS3FullAccess. Visit AWS website (https://console.aws.amazon.com/console/home), IAM -> IAM Users then create User with required permissions.
2. Visit [CloudAdopt](https://cloudadopt.net/) and configure Cloud -> Cloud Config -> AWS Config screen.
3. Before running any of the CloudAdopt Tasks mentioned in the below sections first run `setup_aws_cli_linux_default` or  `setup_aws_cli_windows_default` based on the Linux or Windows machine respectively.

## Take backup
If you already have a successfully running nginx server then use this step to take backup of its configuration and dependency files.
Otherwise directly proceed to the next section [Install](#install-and-configure-nginx).

Run `backup_to_aws_s3_linux_default` or `backup_to_aws_s3_windows_default` Task to take backup from Linux and Windows machines respectively. Backup Task output displays the Scratchpad Backup notes file name that got created. Refer to https://github.com/cloudadopt/cloudadopt/wiki/Backup-notes-file-format to understand more details about the Backup notes file.

````
mybucket
nginx/linux
/home/ec2-user/files,/etc/nginx/ssl/prod,/etc/nginx/nginx.conf
backup-notes-nginx-linux.txt
backup_nginx_linux
````

````
mybucket
nginx/windows
C:\files,C:\cloudadopt\software\nginx\conf\nginx.conf
backup-notes-nginx-windows.txt
backup_nginx_windows
````

If new to nginx configuration to know what files to be backed up follow instructions in the below subsections.

### nginx custom configuration  

Assume you own `example.com` domain and have its certificate and key files `your_domain.crt`, `your_domain.key` ready. To generate self signed certificate refer https://github.com/cloudadopt/cloudadopt/wiki/generate_openssl_self_signed_certificate

Assume you have AWS s3 bucket with name `mybucket`.

#### nginx custom configuration on AWS Ubuntu VM 

Create `nginx.conf` file with below content:

````
user  ubuntu;
worker_processes  auto;

events {
    worker_connections  1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    
    sendfile        on;
    
    keepalive_timeout  65;

    
	server {
		listen       443 ssl;
        server_name  example.com www.example.com;
		

        location / {
            root   /home/ubuntu/files/web;
            index  index.html index.htm;
        }
		
		
		# SSL Certificate Files
		ssl_certificate /etc/nginx/ssl/prod/your_domain.crt;
		ssl_certificate_key /etc/nginx/ssl/prod/your_domain.key;

		# SSL Protocols and Ciphers
		ssl_protocols TLSv1.2 TLSv1.3;
		ssl_ciphers HIGH:!aNULL:!MD5;

		# redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }

        
    }
	
}
````
Assume you have `/home/ubuntu/files` folder which has `web` folder containing all UI pages. `files` directory and all sub Directories can have 755 permissions. Standard files can have 644 permissions. Compress `files` folder to `files.tar.gz`. 

Assume you have `/etc/nginx/ssl/prod` folder containing `your_domain.crt`, `your_domain.key` files. `ssl`, `prod` directories can have 755 permissions. `your_domain.crt` can have 644 permissions. `your_domain.key` can have 600 permissions. Compress `prod` folder to `prod.tar.gz`.

Visit AWS website (https://console.aws.amazon.com/console/home). Navigate to S3 -> Buckets -> mybucket and <mark>upload `nginx.conf`, `files.tar.gz`, `prod.tar.gz` files to the bucket<mark>.


Create a `backup-notes-nginx-linux.txt` file with below content and attach it to a `backup_nginx_linux` Scratchpad :

```
/home/ubuntu/files.tar.gz D s3://mybucket/nginx/linux/files.tar.gz ubuntu:ubuntu 755
/etc/nginx/ssl/prod.tar.gz D s3://mybucket/nginx/linux/prod.tar.gz root:root 755
/etc/nginx/nginx.conf F s3://mybucket/nginx/linux/nginx.conf root:root 644 
```

#### nginx custom configuration on AWS SLES, RHEL, Amazon Linux VMs  

Create `nginx.conf` file with below content:

````
user  ec2-user;
worker_processes  auto;

events {
    worker_connections  1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    
    sendfile        on;
    
    keepalive_timeout  65;

    
	server {
		listen       443 ssl;
        server_name  example.com www.example.com;
		

        location / {
            root   /home/ec2-user/files/web;
            index  index.html index.htm;
        }
		
		
		# SSL Certificate Files
		ssl_certificate /etc/nginx/ssl/prod/your_domain.crt;
		ssl_certificate_key /etc/nginx/ssl/prod/your_domain.key;

		# SSL Protocols and Ciphers
		ssl_protocols TLSv1.2 TLSv1.3;
		ssl_ciphers HIGH:!aNULL:!MD5;

		# redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }

        
    }
	
}
````
Assume you have `/home/ec2-user/files` folder which has `web` folder containing all UI pages. `files` directory and all sub Directories can have 755 permissions. Standard files can have 644 permissions. Compress `files` folder to `files.tar.gz`. 

Assume you have `/etc/nginx/ssl/prod` folder containing `your_domain.crt`, `your_domain.key` files. `ssl`, `prod` directories can have 755 permissions. `your_domain.crt` can have 644 permissions. `your_domain.key` can have 600 permissions. Compress `prod` folder to `prod.tar.gz`.

Visit AWS website (https://console.aws.amazon.com/console/home). Navigate to S3 -> Buckets -> mybucket and <mark>upload `nginx.conf`, `files.tar.gz`, `prod.tar.gz` files to the bucket<mark>.

Create a `backup-notes-nginx-linux.txt` file with below content and attach it to a `backup_nginx_linux` Scratchpad:

```
/home/ec2-user/files.tar.gz D s3://mybucket/nginx/linux/files.tar.gz ec2-user:ec2-user 755
/etc/nginx/ssl/prod.tar.gz D s3://mybucket/nginx/linux/prod.tar.gz root:root 755
/etc/nginx/nginx.conf F s3://mybucket/nginx/linux/nginx.conf root:root 644 
```

#### nginx custom configuration on Windows  

Create `nginx.conf` file with below content:

````
worker_processes  auto;

events {
    worker_connections  1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    
    sendfile        on;
    
    keepalive_timeout  65;

    
	server {
		listen       443 ssl;
        server_name  example.com www.example.com;
		

        location / {
            root   C:/files/web;
            index  index.html index.htm;
        }
		
		
		# SSL Certificate Files
		ssl_certificate C:/files/your_domain.crt;
		ssl_certificate_key C:/files/your_domain.key;

		# SSL Protocols and Ciphers
		ssl_protocols TLSv1.2 TLSv1.3;
		ssl_ciphers HIGH:!aNULL:!MD5;

		# redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }

        
    }
	
}
````
Assume you have `C:/files` folder which has `your_domain.crt`, `your_domain.key` files and `web` folder containing all UI pages. Compress `files` folder to `files.zip` file. 

Visit AWS website (https://console.aws.amazon.com/console/home). Navigate to S3 -> Buckets -> mybucket and <mark>upload `nginx.conf`, `files.zip` files to the bucket<mark>.

Create a `backup-notes-nginx-windows.txt` file with below content and attach it to a `backup_nginx_windows` Scratchpad:

```
C:\files.zip D s3://mybucket/nginx/windows/files.zip
C:\cloudadopt\software\nginx\conf\nginx.conf F s3://mybucket/nginx/windows/nginx.conf 
```


## Install and configure nginx
Run `setup_nginx_linux_default` or `setup_nginx_windows_default` Task based on Linux or Windows machine respectively.  

If you choose the default configuration option, Nginx will run on port 80 with its default settings.

If you choose the custom configuration option then when prompted for the Scratchpad and attachment name provide the name of the Scratchpad and the name of its attached backup notes file created during [backup](#take-backup). Assuming `backup_nginx_linux` is the scrachpad and `backup-notes-nginx-linux.txt` is the backup notes file on Linux, `backup_nginx_windows` is the scrachpad and `backup-notes-nginx-windows.txt` is the backup notes file on Windows created during [backup](#take-backup),

Enter below values in sequence when prompted for Linux:

````
1


backup_nginx
backup-notes-nginx-linux.txt
````

In case of windows enter below values in sequence when prompted:

````
1

backup_nginx
backup-notes-nginx-windows.txt
````



**Note:** Above setup_nginx Tasks will automatically open required ports at the OS level. If the target machine is AWS VM then user should ensure required ports are open in the Security Group. Refer https://github.com/cloudadopt/cloudadopt/wiki/AWS-VPC-Subnets-SecurityGroups for more details on Security Group configuration.

