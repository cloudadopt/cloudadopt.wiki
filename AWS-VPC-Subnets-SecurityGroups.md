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

For default VPC, there will be a default Route table with a route to default IGW. For custom created VPC there is no IGW, IGW has to be explicitly created and connect to a route in Route table. A VPC can have only one IGW.  

AWS console -> vpcs -> select a vpc -> resource map tab shows links between Subnets - Route table - Gateway. Links will not be present if they are not mapped to each other.

Every VPC has one default Security Group. It allows all types of inbound and outbound traffic.
