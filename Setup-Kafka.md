## Prerequisites
1. AWS IAM account with permissions AmazonEC2FullAccess, AmazonS3FullAccess. Visit AWS website (https://console.aws.amazon.com/console/home), IAM -> IAM Users then create User with required permissions.
2. Visit [CloudAdopt](https://cloudadopt.net/) and configure Cloud -> Cloud Config -> AWS Config screen.

# Testing:
Create a VPC with 2 Subnets and 2 Security Groups following instructions at https://github.com/cloudadopt/cloudadopt/wiki/AWS-VPC-Subnets-SecurityGroups     
* Assume a VPC `vpc-0d038be0a605d38c2` with subnets `subnet-06b5211a1a82fc0f3`,`subnet-06df98bdcc0e93890` exists.  
* Assume security group ID  `sg-04318e691ce33fdc2` with name `test sg5` (Producers & Consumers) allowing incoming traffic on port 22 and allowing all outbound traffic exists.  
* Assume security group ID  `sg-04860980c81d9d25a` with name `test sg6` allowing incoming traffic on port 9092 from `test sg5`, allowing incoming traffic on port 9094 from `test sg5` if TLS/SASL encryption enabled, allowing incoming traffic on port 9092 from the same Security Group (Inter-Broker Traffic (Multi-node only)), allowing incoming traffic on port 9093 from the same Security Group (KRaft Controller Quorum (Multi-node only)) and allowing all outbound traffic exists. Note: Do Not Open Port 9092 or 9094 or 9093 to 0.0.0.0/0 ((All traffic)  

Assume a key pair with name `testKeyPair' exists.

Assume a ubuntu-noble-24.04 vm running with AMI `ami-001e7cc215773c7fb` named `UbuntuVM`, instance type `t3a.micro`, VPC `vpc-0d038be0a605d38c2`, subnet `subnet-06b5211a1a82fc0f3` and security group ID  `sg-04860980c81d9d25a`(In case of Windows OS, assume Windows_Server-2025-English-Full-Base vm running with AMI `ami-017bc606d6a02cb3a` named `WindowsVM`, instance type `t3a.small`, other details remain same).  
  
In Cloud -> VMs page select UbuntuVM then execute tasks `setup_aws_cli_linux_default`, `setup_jq_json_processor_linux_default`. 
Run `setup_kafka_linux_default`, enter below values in sequence when prompted (In case of Windows, In Cloud -> VMs page select `WindowsVM` execute task `setup_aws_cli_windows_default`, later run `setup_kafka_windows_default`):  
```     
test-api  
test.internal  
HTTP  
  
CUSTOM  
  
  

``` 