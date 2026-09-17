User can setup nginx automation by following below steps:
1. Take backup of a successfully running nginx configuration and dependency files.
2. Install nginx.
3. Configure nginx by Restoring the backup taken in step 1.

## Prerequisites
1. AWS IAM account with permissions AmazonEC2FullAccess, AmazonS3FullAccess. Visit AWS website (https://console.aws.amazon.com/console/home), IAM -> IAM Users then create User with required permissions.
2. Visit [CloudAdopt](https://cloudadopt.net/) and configure Cloud -> Cloud Config -> AWS Config screen.
3. Before running any of the CloudAdopt Tasks mentioned in the below sections first run `setup_aws_cli_linux_default` or  `setup_aws_cli_windows_default` based on the Linux or Windows machine respectively.

## Take backup
If you already have a successfully running nginx server then use this step to take backup of its configuration and dependency files.
Otherwise directly proceed to the below [Install](#install-and-configure-nginx) section.

Run `backup_to_aws_s3_linux_default` or `backup_to_aws_s3_windows_default` Task to take backup from Linux and Windows machines respectively. Backup Task output displays the Scratchpad Backup notes file name that got created. Refer to https://github.com/cloudadopt/cloudadopt/wiki/Backup-notes-file-format to understand more details about the Backup notes file.

## Install and configure nginx
Run `setup_nginx_linux_default` or `setup_nginx_windows_default` Task based on Linux or Windows machine respectively.  

If you choose the default configuration option, Nginx will run on port 80 with its default settings.

If you choose the custom configuration option then when prompted for the Scratchpad and attachment name provide the name of the Scratchpad and the name of its attached backup notes file created during [backup](#take-backup).

**Note:** Above setup_nginx Tasks will automatically open required ports at the OS level. If the target machine is AWS VM then user should ensure required ports are open in the Security Group. Refer https://github.com/cloudadopt/cloudadopt/wiki/AWS-VPC-Subnets-SecurityGroups for more details on Security Group configuration.
