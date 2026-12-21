When a new AWS account is created, AWS automatically creates a default VPC in each region (not just one region).  

Each default VPC includes:
* One VPC (/16 CIDR)
* One default Subnet per Availability Zone (/20 CIDR)
* One Internet Gateway
* One Route table (with a route to the IGW)
* One default Security Group
* One default network ACL
So, you have a fully working, internet-connected network out of the box.

Default ACL allows inbound traffic from internet on all ports and outbound traffic to internet on all ports.  

For every VPC, there is a default main Route table. A VPC can have many Route tables.  

For default VPC, there will be a default Route table with a route to default IGW. For custom created VPC there is no IGW, IGW has to be explicitly created and connected to a route in Route table. A VPC can have only one IGW.  

AWS console -> vpcs -> select a vpc -> resource map tab shows links between Subnets - Route table - Gateway. Links will not be present if they are not mapped to each other.

Every VPC has one default Security Group. It allows all types of inbound traffic from the same Security Group only and allows all outbound traffic. 

# Create a VPC with Internet access and 2 Subnets    
In CloudAdopt Cloud -> Create VM page, select `AWS` in the `Select a Cloud Provider` drop down.  
Click on `Create New VPC` button and enter below values in sequence when prompted:  
``` 
172.34.0.0/16
click on the Yes button
0.0.0.0/0 
click on the No button
```  
VPC creation automatically creates a default Security Group which allows inbound traffic from the same Security Group only and allows all outbound traffic.

Click on `Create New Subnet` button and enter below values in sequence when prompted. If VPC got created in region `ap-south-1` (find the region configured in CloudAdopt Cloud Config -> AWS Config page)  then enter one of the availability zones under that region for the respective input prompt, for example availability zone as `ap-south-1a`. If public IP not required for resources launched in this subnet then click on `No` button for the respective input prompt: 
```  
172.34.32.0/20
ap-south-1a
click on Yes button
```  
Click on `Create New Subnet` button and enter below values in sequence when prompted. If VPC got created in region `ap-south-1` (find the region configured in CloudAdopt Cloud Config -> AWS Config page)  then enter one of the availability zones under that region for the respective input prompt, for example availability zone as `ap-south-1b`. If public IP not required for resources launched in this subnet then click on `No` button for the respective input prompt: 
```  
172.34.16.0/20
ap-south-1b
click on Yes button
```  
# Create a VPC with Internet access, DNS hostnames enabled and 2 Subnets    
In CloudAdopt Cloud -> Create VM page, select `AWS` in the `Select a Cloud Provider` drop down.  
Click on `Create New VPC` button and enter below values in sequence when prompted:  
``` 
172.35.0.0/16
click on the Yes button
0.0.0.0/0 
click on the Yes button  
```  
VPC creation automatically creates a default Security Group which allows inbound traffic from the same Security Group only and allows all outbound traffic.

Click on `Create New Subnet` button and enter below values in sequence when prompted. If VPC got created in region `ap-south-1` (find the region configured in CloudAdopt Cloud Config -> AWS Config page)  then enter one of the availability zones under that region for the respective input prompt, for example availability zone as `ap-south-1a`. If public IP not required for resources launched in this subnet then click on `No` button for the respective input prompt: 
```  
172.35.32.0/20
ap-south-1a
click on Yes button
```  
Click on `Create New Subnet` button and enter below values in sequence when prompted. If VPC got created in region `ap-south-1` (find the region configured in CloudAdopt Cloud Config -> AWS Config page)  then enter one of the availability zones under that region for the respective input prompt, for example availability zone as `ap-south-1b`. If public IP not required for resources launched in this subnet then click on `No` button for the respective input prompt: 
```  
172.35.16.0/20
ap-south-1b
click on Yes button
``` 
# Create a Security Group  
CloudAdopt allows user to define custom rules for inbound and outbound traffic only while creating a new Security Group. To modify rules for an existing Security Group, visit AWS website (https://console.aws.amazon.com/console/home), EC2 -> Security Groups -> select a Security Group to be edited -> Select `Inbound rules`/`Outbound rules` tab -> Click on `Edit Inbound rules`/`Edit Outbound rules` button -> Add, delete or change the rules as per the requirement and finally click on `Save rules` button.

During Security Group creation through CloudAdopt, if no custom traffic rules added, default rules (allow inbound from the same security group only and permit all outbound traffic) get applied. To add custom inbound/outbound rules, User must explicitly specify 'inbound'/'outbound', if any other fields are left empty by default All is assumed. If configuring a single port, enter the same port number for both the 'Start of Port Range' and 'End of Port Range.' For inbound rules, the CIDR block defines the source IP range; for outbound rules, it defines the destination IP range. For inbound/outbound rules when all protocols are allowed then all ports are automatically allowed, if specific port has to be allowed then explicitly specify the protocol.

## Allow inbound traffic on port 8082, outbound to all destinations
In CloudAdopt Cloud -> Create VM page, select `AWS` in the `Select a Cloud Provider` drop down.  
Select a VPC under `Select a VPC` drop down.  
Click on `Create New Security Group` button and enter below values in sequence when prompted:  
``` 
test sg3  
test sg3 desc  
inbound  
tcp    
8082  
8082  
  
  
Click on OK button
Click Yes button when confirmation asked 
```  
visit AWS website (https://console.aws.amazon.com/console/home), EC2 -> Security Groups -> select the above created `test sg3` Security Group, check the `Inbound rules` and `Outbound rules` tabs.

## Allow inbound traffic on port 80 from everywhere, all inbound traffic from same Security Group and `test sg3` Security Group, outbound to all destinations  
In CloudAdopt Cloud -> Create VM page, select `AWS` in the `Select a Cloud Provider` drop down.  
Select a VPC under `Select a VPC` drop down.  
Click on `Create New Security Group` button and enter below values in sequence when prompted, assume `sg-04318e691ce33fdc2` is `test sg3` Security Group ID:  
``` 
test sg2  
test sg2 desc  
inbound  
tcp    
80  
80  
  
  
Click on Add button  
inbound  
tcp    
443    
443    
SAME_SG  
 
Click on Add button  
inbound  
tcp    
443    
443    
sg-04318e691ce33fdc2  
 
Click on OK button
Click Yes button when confirmation asked 
```  
visit AWS website (https://console.aws.amazon.com/console/home), EC2 -> Security Groups -> select the above created `test sg2` Security Group, check the `Inbound rules` and `Outbound rules` tabs.

## Allow inbound traffic on port 80, outbound to all destinations
In CloudAdopt Cloud -> Create VM page, select `AWS` in the `Select a Cloud Provider` drop down.  
Select a VPC under `Select a VPC` drop down.  
Click on `Create New Security Group` button and enter below values in sequence when prompted:  
``` 
test sg1  
test sg1 desc  
inbound  
tcp    
80  
80  
  
  
Click on OK button
Click Yes button when confirmation asked 
```  
visit AWS website (https://console.aws.amazon.com/console/home), EC2 -> Security Groups -> select the above created `test sg1` Security Group, check the `Inbound rules` and `Outbound rules` tabs.


