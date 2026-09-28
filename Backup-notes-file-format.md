# Backup notes format 
## Windows backup notes format 
Backup notes file will have below format for Windows backups:

```
"fileSystemPath" F/D "cloudLocationPath"
```
## Linux backup notes format
Backup notes file will have below format for Linux backups:

```
"fileSystemPath" F/D "cloudLocationPath" ownername:ownergroupname permissions
```

## Field Definitions
fileSystemPath - The filesystem location of the file or directory  
cloudLocationPath - The Cloud location of the file or directory  
F - file  
D - Directory. Directories will be represented in zip format for Windows backups and in tar.gz format for Linux backups  
ownername - Owner user name   
ownergroupname - Owner user group name  
permissions - Three-digit security permissions for owner, ownergroup and other users.  

# Examples

## Linux Directory Backup notes 

Backup of `/etc/nginx/ssl/prod` directory on Linux will show up as below in the Backup notes file:

```
"/etc/nginx/ssl/prod.tar.gz" D "s3://srinj63u-backup/prod.tar.gz" root:root 755 
```

## Linux File Backup notes 

Backup of `/etc/nginx/nginx.conf` file on Linux will show up as below in the Backup notes file: 

```
"/etc/nginx/nginx.conf" F "s3://srinj63u-backup/nginx-ubuntu2.conf" root:root 644
```
