# Prerequisites 
This task must be executed on a machine with the AWS CLI and jq already installed.
if loadbalancer, in awsconsole ec2->load balancer ->load balancer name page copy dns name and try in browser.

# Note on Load Balancer 
Load balancer attracts a monthly charge and data processing fees for every gigabyte of traffic that flows through it

# Note on Cloud Map 
You are charged for the number of active IP addresses currently stored in the Cloud Map.You are charged every time Cloud Map service discovery is used. If  Cloud Map use standard DNS queries (use domain like backend.domainname.local instead of making an explicit AWS API call), you pay Amazon Route 53 rates for DNS Hosted Zone and DNS Queries.

# AWS Auto Scaling (ASG) 
AWS Auto Scaling is a service that automatically adjusts your compute resources based on real-time application demand. When you create an ASG, you establish the boundaries for your scale: 
* Minimum Capacity: The absolute lowest number of instances that must be running at all times (e.g., 2 instances for high availability).
* Maximum Capacity: The upper limit of instances to prevent runaway costs during massive traffic spikes.
* Desired Capacity: The target number of instances you want running right now.

**Launch Template:** Before AWS can automatically spin up a new instance, it needs instructions on exactly what to build. The launch template defines the Amazon Machine Image (AMI), instance type (e.g., t3.medium), security groups, network settings, and storage volumes. 

## Load Balancer 
AS ASG keeps manages compute resources in the background, Load Balancer can act as the single, static front door for your entire application. Load Balancer constantly pings the compute resources. If one server crashes or freezes, the Load Balancer instantly marks it as "Unhealthy" and reroutes all traffic to the remaining healthy servers until the ASG replaces the broken one. ASG sees the Load Balancer's Unhealthy flag. The ASG launches a brand-new, fresh EC2 instance to replace it, restoring your desired capacity.  
A Load Balancer can be marked as internet-facing.For an internet-facing Load Balancer to actually work, it must be placed in Public Subnets. Here is how to verify that it is:
* Still on the Load Balancer's Details tab, scroll down to the Network mapping section.
* Note the Subnets it is attached to (e.g., subnet-0123abcd).
* Click on one of those subnets to open the VPC Dashboard.
* Click on the Route table tab for that subnet.
* Look at the routes. For the subnet to be public (and therefore for your Load Balancer to actually reach the internet), there must be a route where the Destination is 0.0.0.0/0 and the Target is an Internet Gateway (e.g., igw-0abc123).  
If that igw- route is missing, your Load Balancer is trapped in a private network, regardless of what its "Scheme" says.


## Cloud Map (Service Registry) 
If an Internal service has to use ASG managed compute resources, cost of a load balancer can be avoided by using CloudMap. ASG automatically registers newly launched compute resources private IP address in a private DNS registry (e.g., backend.domainname.local). Internal service can simply route traffic to backend.domainname.local. Unlike an Application Load Balancer, AWS Cloud Map (Service Discovery) does not have a native mechanism to tell the Auto Scaling Group (ASG) that your application has crashed.ASG only uses EC2 Health Checks. It only checks if the underlying virtual machine is powered on and the hypervisor can reach it.To solve this, you must implement Custom Health Checks.  
As soon as ASG launches a compute resource, new compute resource registers its IP (10.0.1.55) to Cloud Map. When a Service queries Cloud Map, Cloud Map returns current active list of IPs (e.g., 10.0.1.55 and 10.0.2.89), service will use on of the IPs. CloudMap constantly pings the instances. If 10.0.1.55 stops responding, immediately deletes it from active list of IPs. AWS Cloud Map does not natively have its own internal pinging engine. Instead, it delegates that responsibility to Amazon Route 53 or relies on Custom integrations. Route 53 (or your custom script) tells Cloud Map the instance is unhealthy. Cloud Map stops sending it traffic. The ASG detects the failure (via your custom script or a CloudWatch alarm). As the EC2 instance shuts down, the ASG automatically sends a DeregisterInstance command to Cloud Map, permanently deleting the IP address from the registry. The ASG does NOT know that Cloud Map is being used, the ASG has native, built-in communication with Load Balancers to handle registration and deregistration automatically, whereas Service Discovery requires you to build these custom User Data scripts and Lambda lifecycle hooks to keep the network accurate.  
Cloud Map’s three-tier structure:
* Namespace: The highest level. It defines the logical boundary for your applications (e.g., myapp.internal).
* Service: A specific component within that namespace (e.g., auth-api or database).
* Instance: The actual running resource (e.g., a specific IP address and port where auth-api is currently running).  

A namespace determines how your services will discover each other. You have two main choices:
* API calls only (HTTP): Services query Cloud Map via the AWS API to find endpoints. This is cheaper and works well if you want to pass custom attributes.
* API calls and DNS queries: Cloud Map automatically creates an Amazon Route 53 hosted zone. Services can discover each other using standard DNS lookups (e.g., ping auth-api.myapp.internal).  

When you configure AWS Cloud Map to use DNS queries, you are essentially provisioning an under-the-hood integration with Amazon Route 53. Because of this, your costs will be a combination of Cloud Map registry charges and Route 53 DNS charges.  
Here is the exact breakdown of the costs involved:
* Resource Registration (Cloud Map Charge)
* Hosted Zone (Route 53 Charge)
* DNS Queries (Route 53 Charge)
* Health Checks (Optional Route 53 Charge)  
Cloud Map builds the final DNS name by combining the Service Name and the Namespace.

When you create a namespace, you get to define the root domain name.
* Private DNS Namespaces: If you create a private namespace (which only resolves inside your specific AWS VPC), you can use literally any name you want. You do not need to purchase or register it. For example, you could name it internal.system, corp.local, or secure-backend.net.
* Public DNS Namespaces: If you want the DNS name to be resolvable on the public internet, you must use a real domain that you actually own and have hosted on Amazon Route 53 (like api.yourdomain.com). If your domain name is registered with a third-party registrar, point your domain registrar's Name Servers (NS) to the four Route 53 Name Servers listed in your hosted zone's NS record.  

## Custom Health Checks 
Custom Health Checks are a must if:
* Your instances are in a Private Subnet without public IP addresses (because standard Route 53 health checkers live on the public internet and cannot reach private IPs).
* You are using an HTTP-only namespace.
* Your definition of "Healthy" is complex (e.g., the web server is running, but you only want to report "Healthy" to Cloud Map if the web server can also successfully connect to the database).  

For CloudMap with cutstom healthcheck type ensure below configuration:
The subnets you provide for the ASG/Lambda have a path to a NAT Gateway (so the script doesn't skip creating the VPC Endpoints).
Or, if you are using private subnets without a NAT Gateway, ensure your VPC has DNS hostnames and DNS resolution enabled so the script successfully builds the internal VPC Endpoints for Boto3.
Your Security Group allows inbound HTTPS (Port 443) from itself.

# Testing Application Load balancer approach
AWS IAM account with permissions AmazonEC2FullAccess, AmazonS3FullAccess, ElasticLoadBalancingFullAccess.  

Create a VPC with 2 Subnets and 2 Security Groups following instructions at https://github.com/cloudadopt/cloudadopt/wiki/AWS-VPC-Subnets-SecurityGroups   
* Assume a VPC `vpc-0b8d62abecef91e69` with subnets `subnet-01b675fb200189290`,`subnet-0a0f6fc190d3c9c5c` exists.  
* Assume security group ID  `sg-069a4b7fe6940e327` with name `test sg3` allowing incoming traffic on port 8082 and allowing all outbound traffic exists.  
* Assume security group ID  `sg-04a8a7d3730f75275` with name `test sg1` allowing incoming traffic on port 80 and allowing all outbound traffic exists. 

Assume a key pair with name `testKeyPair' exists.  

Assume a ubuntu-noble-24.04 vm running with AMI `ami-001e7cc215773c7fb` named `UbuntuVM`, instance type `t3a.micro`, VPC `vpc-0b8d62abecef91e69`, subnet `subnet-01b675fb200189290` and security group ID  `sg-069a4b7fe6940e327`(In case of Windows OS, assume Windows_Server-2025-English-Full-Base vm running with AMI `ami-017bc606d6a02cb3a` named `WindowsVM`, instance type `t3a.small`, other details remain same).  

In Cloud -> VMs page select `UbuntuVM` then execute tasks `setup_aws_cli_linux_default`, `setup_jq_json_processor_linux_default`. Run `setup_aws_autoscaling_asg_infrastructure_linux_default`, enter below values in sequence when prompted (In case of Windows, In Cloud -> VMs page select `WindowsVM` execute task `setup_aws_cli_windows_default`, later run `setup_aws_autoscaling_asg_infrastructure_windows_default`):  
```  
setup_aws_cli_linux_default,setup_nginx_linux_default    
s3-asg1  
1  
testASGTemplate1  
testASGName1  
ami-001e7cc215773c7fb  
t3a.micro  
sg-04a8a7d3730f75275  
subnet-01b675fb200189290,subnet-0a0f6fc190d3c9c5c
testKeyPair  
testASGLBName1  
ALB  
testASGLBTargetGroupName1  
HTTP
80  
  
ELB  
1200  
HTTP  
80  
/  
1  
2  
1
70.0  
```  
**Note:** The value "1200" entered above represents the load balancer health check grace period (in seconds) for newly launched ASG VMs. You should know how long your VM takes to finish bootstrapping (such as running setup scripts like setup_aws_cli_linux_default and setup_nginx_linux_default) and enter a higher value if needed.     

Upon successful execution, in AWS website (https://console.aws.amazon.com/console/home) a Load Balancer `testASGLBName1`, an ASG `testASGName1` running 1 Nginx VM can be found. In EC2 -> Auto Scaling groups page, click on `testASGName1` -> `testASGName1` page Instance management tab shows the running VM.   

In EC2 -> Load Balancer page select the load balancer `testASGLBName1`, copy DNS name (ex: http://testASGLBName1-1613799513.ap-south-1.elb.amazonaws.com/) and run it in browser it will display 'Welcome to nginx!' web page (Note: It might take some time for `testASGLBName1` status to change from `Provisioning` to `Active`, wait for a while untill status changes to `Active`).

In EC2 -> Load Balancer page select the load balancer `testASGLBName1`, Resource map tab shows which ASG launched instances are healthy with green healthy tick.

Run `cleanup_aws_autoscaling_asg_infrastructure_linux_default` task to tear down the above created ASG infrastructure when it is no longer needed, enter below values in sequence when prompted (In case of Windows OS, run `cleanup_aws_autoscaling_asg_infrastructure_windows_default`):  
``` 
testASGName1  
testASGTemplate1  
yes  
yes   
```  
<mark>**Note:**</mark> To prevent charges for unused storage, manually delete the objects associated with the terminated ASG's s3 bucket `s3-asg1`, Navigate to S3 -> Buckets -> s3-asg1, select all the objects related to the terminated ASG, click Delete and enter the confirmation message for deletion.  

# Testing Cloud Map approach:
AWS IAM account with permissions `AmazonEC2FullAccess`, `AmazonS3FullAccess`, `AWSCloudMapFullAccess` and below inline permissions.  

Visit AWS website (https://console.aws.amazon.com/console/home), create below inline policy named `CloudMap-Lambda-Deployment-Policy` for the IAM user used with CloudAdopt:  
```  
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "AllowLambdaRoleCreation",
			"Effect": "Allow",
			"Action": [
				"iam:CreateRole",
				"iam:PutRolePolicy",
				"iam:AttachRolePolicy",
				"iam:DetachRolePolicy",
				"iam:DeleteRolePolicy",
				"iam:DeleteRole",
				"iam:GetRole"
			],
			"Resource": "arn:aws:iam::*:role/*HealthMonitorRole"
		},
		{
			"Sid": "AllowPassRoleToLambda",
			"Effect": "Allow",
			"Action": "iam:PassRole",
			"Resource": "arn:aws:iam::*:role/*HealthMonitorRole",
			"Condition": {
				"StringEquals": {
					"iam:PassedToService": "lambda.amazonaws.com"
				}
			}
		},
		{
			"Sid": "AllowLambdaAndEventBridgeDeployment",
			"Effect": "Allow",
			"Action": [
				"lambda:CreateFunction",
				"lambda:UpdateFunctionCode",
				"lambda:UpdateFunctionConfiguration",
				"lambda:AddPermission",
				"lambda:GetFunction",
				"lambda:DeleteFunction",
				"events:PutRule",
				"events:PutTargets",
				"events:RemoveTargets",
				"events:DeleteRule"
			],
			"Resource": [
				"arn:aws:lambda:*:*:function:*HealthMonitor",
				"arn:aws:lambda:*:*:function:*CloudMap-Sync",
				"arn:aws:events:*:*:rule/*HealthMonitor-Trigger"
			]
		}
	]
}    
```  
Create a VPC with 2 Subnets and 2 Security Groups following instructions at https://github.com/cloudadopt/cloudadopt/wiki/AWS-VPC-Subnets-SecurityGroups. Also refer [Custom Health Checks](#Custom-Health-Checks) for VPC specific instructions like VPC should have DNS hostnames enabled     
* Assume a VPC `vpc-0d038be0a605d38c2` with subnets `subnet-06b5211a1a82fc0f3`,`subnet-06df98bdcc0e93890` exists.  
* Assume security group ID  `sg-04318e691ce33fdc2` with name `test sg3` allowing incoming traffic on port 8082 and allowing all outbound traffic exists.  
* Assume security group ID  `sg-04860980c81d9d25a` with name `test sg2` allowing incoming traffic on port 80, allowing incoming traffic on port 443 from the same Security Group and allowing all outbound traffic exists.   

Assume a key pair with name `testKeyPair' exists.

Assume a ubuntu-noble-24.04 vm running with AMI `ami-001e7cc215773c7fb` named `UbuntuVM`, instance type `t3a.micro`, VPC `vpc-0d038be0a605d38c2`, subnet `subnet-06b5211a1a82fc0f3` and security group ID  `sg-04318e691ce33fdc2`(In case of Windows OS, assume Windows_Server-2025-English-Full-Base vm running with AMI `ami-017bc606d6a02cb3a` named `WindowsVM`, instance type `t3a.small`, other details remain same).  
  
In Cloud -> VMs page select UbuntuVM then execute tasks `setup_aws_cli_linux_default`, `setup_jq_json_processor_linux_default`. 
Run `setup_aws_cloudmap_linux_default`, enter below values in sequence when prompted (In case of Windows, In Cloud -> VMs page select `WindowsVM` execute task `setup_aws_cli_windows_default`, later run `setup_aws_cloudmap_windows_default`):  
```     
test-api  
test.internal  
HTTP  
  
CUSTOM  
  
  

```
Run `setup_aws_autoscaling_asg_infrastructure_linux_default`, enter below values in sequence when prompted (In case of Windows, execute task `setup_aws_autoscaling_asg_infrastructure_windows_default`):  
```  
setup_aws_cli_linux_default,setup_nginx_linux_default    
s3-asg1  
2  
testASGTemplate1  
testASGName1  
ami-001e7cc215773c7fb  
t3a.micro  
sg-04860980c81d9d25a  
subnet-06b5211a1a82fc0f3,subnet-06df98bdcc0e93890
testKeyPair
test.internal    
test-api  
SERVICE
1  
http  
80  
/    
1  
2  
1
70.0  
```  
Upon successful execution, in AWS website (https://console.aws.amazon.com/console/home) a CloudMap namespace `test.internal` with a service `test-api`, an ASG `testASGName1` running 1 Nginx VM can be found. In EC2 -> Auto Scaling groups page, click on `testASGName1` -> `testASGName1` page Instance management tab shows the running VM. In AWS Cloud Map -> Namespaces -> `test.internal` -> 'test-api' service Discoverable by `API Calls Only` can be found. 2 lambda functions can be found under Lambda -> Functions, one is `testASGName1-SERVICE-CloudMap-Sync` another is `testASGName1-SERVICE-HealthMonitor`. Click on `testASGName1-SERVICE-HealthMonitor` and health statistics can watched by clicking on the Monitor tab.

Run `cleanup_aws_autoscaling_asg_infrastructure_linux_default` task to tear down the above created ASG infrastructure and lambda functions when it is no longer needed, enter below values in sequence when prompted (In case of Windows OS, run `cleanup_aws_autoscaling_asg_infrastructure_windows_default`):  
``` 
testASGName1  
testASGTemplate1  
yes  
yes   
```  
Run `cleanup_aws_cloudmap_linux_default` task to tear down Cloud Map namespace and service, enter below values in sequence when prompted (In case of Windows OS, run `cleanup_aws_cloudmap_windows_default`):  
``` 
test.internal 
test-api  
YES     
```  

<mark>**Note:**</mark> To prevent charges for unused storage, manually delete the objects associated with the terminated ASG's s3 bucket `s3-asg1`, Navigate to S3 -> Buckets -> s3-asg1, select all the objects related to the terminated ASG, click Delete and enter the confirmation message for deletion.   

# Testing Cloud Map Private DNS approach:
AWS IAM account with permissions `AmazonEC2FullAccess`, `AmazonS3FullAccess`, `AWSCloudMapFullAccess` and below inline permissions.  

Visit AWS website (https://console.aws.amazon.com/console/home), create below inline policy named `CloudMap-Lambda-Deployment-Policy` for the IAM user used with CloudAdopt:  
```  
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "AllowLambdaRoleCreation",
			"Effect": "Allow",
			"Action": [
				"iam:CreateRole",
				"iam:PutRolePolicy",
				"iam:AttachRolePolicy",
				"iam:DetachRolePolicy",
				"iam:DeleteRolePolicy",
				"iam:DeleteRole",
				"iam:GetRole"
			],
			"Resource": "arn:aws:iam::*:role/*HealthMonitorRole"
		},
		{
			"Sid": "AllowPassRoleToLambda",
			"Effect": "Allow",
			"Action": "iam:PassRole",
			"Resource": "arn:aws:iam::*:role/*HealthMonitorRole",
			"Condition": {
				"StringEquals": {
					"iam:PassedToService": "lambda.amazonaws.com"
				}
			}
		},
		{
			"Sid": "AllowLambdaAndEventBridgeDeployment",
			"Effect": "Allow",
			"Action": [
				"lambda:CreateFunction",
				"lambda:UpdateFunctionCode",
				"lambda:UpdateFunctionConfiguration",
				"lambda:AddPermission",
				"lambda:GetFunction",
				"lambda:DeleteFunction",
				"events:PutRule",
				"events:PutTargets",
				"events:RemoveTargets",
				"events:DeleteRule"
			],
			"Resource": [
				"arn:aws:lambda:*:*:function:*HealthMonitor",
				"arn:aws:lambda:*:*:function:*CloudMap-Sync",
				"arn:aws:events:*:*:rule/*HealthMonitor-Trigger"
			]
		}
	]
}    
```  
Create a VPC with 2 Subnets and 2 Security Groups following instructions at https://github.com/cloudadopt/cloudadopt/wiki/AWS-VPC-Subnets-SecurityGroups. Also refer [Custom Health Checks](#Custom-Health-Checks) for VPC specific instructions like VPC should have DNS hostnames enabled   
* Assume a VPC `vpc-0d038be0a605d38c2` with subnets `subnet-06b5211a1a82fc0f3`,`subnet-06df98bdcc0e93890` exists.  
* Assume security group ID  `sg-04318e691ce33fdc2` with name `test sg3` allowing incoming traffic on port 8082 and allowing all outbound traffic exists.  
* Assume security group ID  `sg-04860980c81d9d25a` with name `test sg2` allowing incoming traffic on port 80, allowing incoming traffic on port 443 from the same Security Group and allowing all outbound traffic exists.   

Assume a key pair with name `testKeyPair' exists.

Assume a ubuntu-noble-24.04 vm running with AMI `ami-001e7cc215773c7fb` named `UbuntuVM`, instance type `t3a.micro`, VPC `vpc-0d038be0a605d38c2`, subnet `subnet-06b5211a1a82fc0f3` and security group ID  `sg-04318e691ce33fdc2` (In case of Windows OS, assume Windows_Server-2025-English-Full-Base vm running with AMI `ami-017bc606d6a02cb3a` named `WindowsVM`, instance type `t3a.small`, other details remain same).  
  
In Cloud -> VMs page select UbuntuVM then execute tasks `setup_aws_cli_linux_default`, `setup_jq_json_processor_linux_default`. 
Run `setup_aws_cloudmap_linux_default`, enter below values in sequence when prompted (In case of Windows, In Cloud -> VMs page select `WindowsVM` execute task `setup_aws_cli_windows_default`, later run `setup_aws_cloudmap_windows_default`):  
```     
test-api  
test.internal  
DNS_PRIVATE  
vpc-0d038be0a605d38c2  
CUSTOM  

  
```  
Upon successful execution, in AWS website (https://console.aws.amazon.com/console/home) a CloudMap namespace `test.internal` with a service `test-api`, a Route53 Hosted Zone `test.internal` of type `Private` can be found. 

Run `setup_aws_autoscaling_asg_infrastructure_linux_default`, enter below values in sequence when prompted (In case of Windows, execute task `setup_aws_autoscaling_asg_infrastructure_windows_default`):  
```  
setup_aws_cli_linux_default,setup_nginx_linux_default    
s3-asg1  
2  
testASGTemplate1  
testASGName1  
ami-001e7cc215773c7fb  
t3a.micro  
sg-04860980c81d9d25a  
subnet-06b5211a1a82fc0f3,subnet-06df98bdcc0e93890
testKeyPair
test.internal    
test-api  
SERVICE
1  
http  
80  
/    
1  
2  
1
70.0  
```  
Upon successful execution, in AWS website (https://console.aws.amazon.com/console/home) a CloudMap namespace `test.internal` with a service `test-api`, an ASG `testASGName1` running 1 Nginx VM can be found. In EC2 -> Auto Scaling groups page, click on `testASGName1` -> `testASGName1` page Instance management tab shows the running VM. In AWS Cloud Map -> Namespaces -> `test.internal` -> 'test-api' service Discoverable by `API Calls and DNS Queries` can be found. 2 lambda functions can be found under Lambda -> Functions, one is `testASGName1-SERVICE-CloudMap-Sync` another is `testASGName1-SERVICE-HealthMonitor`. Click on `testASGName1-SERVICE-HealthMonitor` and health statistics can watched by clicking on the Monitor tab.

AWS Cloud Map -> Namespaces -> `test.internal` -> 'test-api' -> Service instances section should display instances with Heath as `Healthy`. 
Route 53 -> Hosted zones -> `test.internal` should display type as `Private` -> `test.internal` page `Records` tab should display A records for ASG launched EC2 instances (Note: It might take some time for ASG launched EC2 instances to display under Hosted zone, wait for a while if instances not showing up) 

`test-api.test.internal` resolves to ASG instances in AWS environment. 
Run `execute_command_default` task and enter below value when prompted, this will show the IP addresses of instances being resolved (Note: It might take some time for ASG launched EC2 instances to display under Hosted zone, wait for a while if instances not showing up) :
``` 
nslookup test-api.test.internal 
```  

Run `cleanup_aws_autoscaling_asg_infrastructure_linux_default` task to tear down the above created ASG infrastructure and lambda functions when it is no longer needed, enter below values in sequence when prompted (In case of Windows OS, run `cleanup_aws_autoscaling_asg_infrastructure_windows_default`):  
``` 
testASGName1  
testASGTemplate1  
yes  
yes   
```  
Run `cleanup_aws_cloudmap_linux_default` task to tear down Cloud Map namespace and service, enter below values in sequence when prompted (In case of Windows OS, run `cleanup_aws_cloudmap_windows_default`):  
``` 
test.internal 
test-api  
YES     
```  

<mark>**Note:**</mark> To prevent charges for unused storage, manually delete the objects associated with the terminated ASG's s3 bucket `s3-asg1`, Navigate to S3 -> Buckets -> s3-asg1, select all the objects related to the terminated ASG, click Delete and enter the confirmation message for deletion. 

# Testing Cloud Map Public DNS approach:
AWS IAM account with permissions `AmazonEC2FullAccess`, `AmazonS3FullAccess`, `AWSCloudMapFullAccess` and below inline permissions.  

Visit AWS website (https://console.aws.amazon.com/console/home), create below inline policy named `CloudMap-Lambda-Deployment-Policy` for the IAM user used with CloudAdopt:  
```  
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "AllowLambdaRoleCreation",
			"Effect": "Allow",
			"Action": [
				"iam:CreateRole",
				"iam:PutRolePolicy",
				"iam:AttachRolePolicy",
				"iam:DetachRolePolicy",
				"iam:DeleteRolePolicy",
				"iam:DeleteRole",
				"iam:GetRole"
			],
			"Resource": "arn:aws:iam::*:role/*HealthMonitorRole"
		},
		{
			"Sid": "AllowPassRoleToLambda",
			"Effect": "Allow",
			"Action": "iam:PassRole",
			"Resource": "arn:aws:iam::*:role/*HealthMonitorRole",
			"Condition": {
				"StringEquals": {
					"iam:PassedToService": "lambda.amazonaws.com"
				}
			}
		},
		{
			"Sid": "AllowLambdaAndEventBridgeDeployment",
			"Effect": "Allow",
			"Action": [
				"lambda:CreateFunction",
				"lambda:UpdateFunctionCode",
				"lambda:UpdateFunctionConfiguration",
				"lambda:AddPermission",
				"lambda:GetFunction",
				"lambda:DeleteFunction",
				"events:PutRule",
				"events:PutTargets",
				"events:RemoveTargets",
				"events:DeleteRule"
			],
			"Resource": [
				"arn:aws:lambda:*:*:function:*HealthMonitor",
				"arn:aws:lambda:*:*:function:*CloudMap-Sync",
				"arn:aws:events:*:*:rule/*HealthMonitor-Trigger"
			]
		}
	]
}    
```  
Create a VPC with 2 Subnets and 2 Security Groups following instructions at https://github.com/cloudadopt/cloudadopt/wiki/AWS-VPC-Subnets-SecurityGroups   
* Assume a VPC `vpc-0d038be0a605d38c2` with subnets `subnet-06b5211a1a82fc0f3`,`subnet-06df98bdcc0e93890` exists.  
* Assume security group ID  `sg-04318e691ce33fdc2` with name `test sg3` allowing incoming traffic on port 8082 and allowing all outbound traffic exists.  
* Assume security group ID  `sg-04860980c81d9d25a` with name `test sg2` allowing incoming traffic on port 80, allowing incoming traffic on port 443 from the same Security Group and allowing all outbound traffic exists.   

Assume a key pair with name `testKeyPair' exists.

Assume a ubuntu-noble-24.04 vm running with AMI `ami-001e7cc215773c7fb` named `UbuntuVM`, instance type `t3a.micro`, VPC `vpc-0d038be0a605d38c2`, subnet `subnet-06b5211a1a82fc0f3` and security group ID  `sg-04318e691ce33fdc2` (In case of Windows OS, assume Windows_Server-2025-English-Full-Base vm running with AMI `ami-017bc606d6a02cb3a` named `WindowsVM`, instance type `t3a.small`, other details remain same).  
  
In Cloud -> VMs page select UbuntuVM then execute tasks `setup_aws_cli_linux_default`, `setup_jq_json_processor_linux_default`. Run `setup_aws_cloudmap_linux_default`, enter below values in sequence when prompted (In case of Windows, In Cloud -> VMs page select `WindowsVM` execute task `setup_aws_cli_windows_default`, later run `setup_aws_cloudmap_windows_default`):  
```     
test-api  
test.external  
DNS_PUBLIC  
  
ROUTE53  
HTTP  
/  
```  
Upon successful execution, in AWS website (https://console.aws.amazon.com/console/home) a CloudMap namespace `test.external` with a service `test-api`, a Route53 Hosted Zone `test.external` of type `Public` can be found. 

Run `setup_aws_autoscaling_asg_infrastructure_linux_default`, enter below values in sequence when prompted (In case of Windows, execute task `setup_aws_autoscaling_asg_infrastructure_windows_default`):  
```  
setup_aws_cli_linux_default,setup_nginx_linux_default    
s3-asg1  
2  
testASGTemplate1  
testASGName1  
ami-001e7cc215773c7fb  
t3a.micro  
sg-04860980c81d9d25a  
subnet-06b5211a1a82fc0f3,subnet-06df98bdcc0e93890
testKeyPair
test.external    
test-api  
SERVICE
1  
http  
80  
/    
1  
2  
1
70.0  
```  
Upon successful execution, in AWS website (https://console.aws.amazon.com/console/home) a CloudMap namespace `test.external` with a service `test-api`, an ASG `testASGName1` running 1 Nginx VM can be found. In EC2 -> Auto Scaling groups page, click on `testASGName1` -> `testASGName1` page Instance management tab shows the running VM. In AWS Cloud Map -> Namespaces -> `test.external` -> 'test-api' service Discoverable by `API Calls and DNS Queries` can be found. 1 lambda function can be found under Lambda -> Functions, `testASGName1-SERVICE-CloudMap-Sync.  

AWS Cloud Map -> Namespaces -> `test.external` -> 'test-api' -> Service instances section should display instances with Heath as `Healthy`.
Route 53 -> Hosted zones -> `test.external` should display type as `Public` -> `test.external` page `Records` tab should display A records for ASG launched EC2 instances (Note: It might take some time for ASG launched EC2 instances to display under Hosted zone, wait for a while if instances not showing up) 

`test-api.test.external` must be a real, registered domain name that you own. Point your domain registrar's Name Servers (NS) to the four Route 53 Name Servers listed in your hosted zone's NS record. Then `http://test-api.test.external` run it in browser, it will display 'Welcome to nginx!' web page.

Run `cleanup_aws_autoscaling_asg_infrastructure_linux_default` task to tear down the above created ASG infrastructure and lambda functions when it is no longer needed, enter below values in sequence when prompted (In case of Windows OS, run `cleanup_aws_autoscaling_asg_infrastructure_windows_default`):  
``` 
testASGName1  
testASGTemplate1  
yes  
yes   
```  
Run `cleanup_aws_cloudmap_linux_default` task to tear down Cloud Map namespace and service, enter below values in sequence when prompted (In case of Windows OS, run `cleanup_aws_cloudmap_windows_default`):  
``` 
test.external 
test-api  
YES     
```  

<mark>**Note:**</mark> To prevent charges for unused storage, manually delete the objects associated with the terminated ASG's s3 bucket `s3-asg1`, Navigate to S3 -> Buckets -> s3-asg1, select all the objects related to the terminated ASG, click Delete and enter the confirmation message for deletion.  

# Troubleshooting
**Note**: Enter all example values without any trailing spaces. All the data in the above examples have trailing spaces, remove those trailing spaces if you are copy pasting.     

If ASG continuously kept launching new VMs and deleting old VMs, it means on ASG launched VMs bootstrap scripts or tasks did not run well leading to the failure of health checks,. For troublehsooting first stop the load balancer/lambda healthchecks so that already launched VMs won't get deleted then login to the VM and analyze the logs at the paths shown below

To SSH to UbuntuVM the SecurityGroup (test sg1, test sg2) assocated with the VM should allow incoming traffic over port 22  
To RDP to WindowsVM the SecurityGroup (test sg1, test sg2) assocated with the VM should allow incoming traffic over port 3389  

## UbuntuVM  
/var/log/cloud-init-output.log
## WindowsVM  
C:\Windows\system32\config\systemprofile\AppData\Local\Temp
