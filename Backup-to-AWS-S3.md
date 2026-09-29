Run `backup_to_aws_s3_linux_default` or `backup_to_aws_s3_widnows_default` Tasks to take backup from Linux and Windows machines respectively.

## Prerequisites ##
1. AWS IAM account with permissions AmazonEC2FullAccess, AmazonS3FullAccess. Visit AWS website (https://console.aws.amazon.com/console/home), IAM -> IAM Users then create User with required permissions.
2. Visit [CloudAdopt](https://cloudadopt.net/) and configure Cloud -> Cloud Config -> AWS Config screen.
3. Before running any of the CloudAdopt Tasks mentioned in the below sections first run setup_aws_cli_linux_default or setup_aws_cli_windows_default based on the Linux or Windows machine respectively.

## Linux example: ##
To backup `/home/ubuntu/test space` (this can be comma separated list when multiple files, directories to be backed up) directory to s3 bucket `mybucket` `test` directory and create CloudAdopt scratchpad `testBackupLinux` with backup notes file `testBackupNotesLinux.txt`, enter below values in sequence when prompted:

````
mybucket
test
/home/ubuntu/test space
testBackupNotesLinux.txt
testBackupLinux
````

## Windows example: ##
To backup `C:\files` directory and `C:\test.txt` file to AWS S3 bucket `mybucket` `test` directory and create CloudAdopt scratchpad `testBackupWindows` with backup notes file `testBackupNotesWindows.txt`, enter below values in sequence when prompted:

````
mybucket
test
C:\files,C:\test.txt
testBackupNotesWindows.txt
testBackupWindows
````

**Note:** <mark>S3 bucket name mybucket should be universally unique across all AWS users, choose a unique bucket name, bucket and directories get created if they do not exist.</mark> 

**Note:** <mark>This task creates a new scratchpad with attached backup notes. Because scratchpad names must be unique per user, you should either choose a different name for each run or delete the scratchpad from the previous run before starting a new one.<mark> Refer to https://github.com/cloudadopt/cloudadopt/wiki/Backup-notes-file-format to understand more details about the Backup notes file format.