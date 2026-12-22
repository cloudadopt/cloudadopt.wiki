## Prerequisites
1. AWS IAM account with permissions AmazonEC2FullAccess, AmazonS3FullAccess. Visit AWS website (https://console.aws.amazon.com/console/home), IAM -> IAM Users then create User with required permissions.
2. Visit [CloudAdopt](https://cloudadopt.net/) and configure Cloud -> Cloud Config -> AWS Config screen.

# Testing:
Create a VPC with 2 Subnets and 2 Security Groups following instructions at https://github.com/cloudadopt/cloudadopt/wiki/AWS-VPC-Subnets-SecurityGroups     
* Assume a VPC `vpc-0d038be0a605d38c2` with subnets `subnet-06b5211a1a82fc0f3`,`subnet-06df98bdcc0e93890` exists.  
* Assume security group ID  `sg-04318e691ce33fdc2` with name `test sg5` (Producers & Consumers) allowing incoming traffic on port 22 and allowing all outbound traffic exists.  
* Assume security group ID  `sg-04860980c81d9d25a` with name `test sg6` allowing incoming traffic on port 9092 from `test sg5`, allowing incoming traffic on port 9094 from `test sg5` if TLS/SASL encryption enabled, allowing incoming traffic on port 9092 from the same Security Group (Inter-Broker Traffic (Multi-node only)), allowing incoming traffic on port 9093 from the same Security Group (KRaft Controller Quorum (Multi-node only)) and allowing all outbound traffic exists. Note: Do Not Open Port 9092 or 9094 or 9093 to 0.0.0.0/0 ((All traffic)  

Assume a key pair with name `testKeyPair' exists.