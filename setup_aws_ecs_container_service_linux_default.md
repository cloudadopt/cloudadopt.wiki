# Prerequisites 
AWS IAM account with permissions AmazonECS_FullAccess, ElasticLoadBalancingFullAccess and inline permissions mentioned in the Testing section. This task must be executed on a machine with the AWS CLI and jq already installed.

# Note 
AWS charges Load Balancer at hourly rate and traffic. Delete Load Balancer if not needed. 

# Task description
This task accepts an ECS container task definition file as input. It orchestrates the AWS environment by automatically provisioning the necessary Load Balancer, ECS Cluster, then launching or updating the ECS Service for the specified task if they do not already exist.

Supported launch types: 
1. EC2 
2. FARGATE  

`FARGATE` supports only `awsvpc` network mode. EC2 supports `awsvpc`, `bridge`, `host`, or `none` network modes. If mode is empty script defaults to `awsvpc`.  
In `awsvpc` mode, every single Task gets its own Elastic Network Interface (ENI) and a private IP address straight from your AWS VPC.

When Launch type is `EC2`, user must provision EC2 instances with Docker and ECS Agent installed on them and register them to ECS cluster.  
Amazon ECS-Optimized AMIs comes with Docker and ECS Agent pre-installed.  
When Launch Type is `EC2` and Network Mode is `awsvpc`, run `setup_aws_ec2_ecs_agent_linux_default` task on EC2 instances if the AMI image is not Amazon ECS-Optimized AMI .

ECS runs the required number of Tasks (which contain one or more containers) as specified by the ECS Service configuration, using the blueprint provided by the Task Definition.  

In the Fargate launch type, tasks are run on server-less compute infrastructure fully managed by AWS (Pay per container).  

In the EC2 launch type, tasks are run on Amazon EC2 instances registered to your ECS cluster, where you are responsible for provisioning, scaling, and managing the underlying host servers (Pay for the server).  

A single task can have multiple containers, all those containers are placed together on the exact same underlying host, all share the same lifecycle (they are started and stopped together), the same network interface.

# Testing   
AWS IAM account with permissions AmazonECS_FullAccess, ElasticLoadBalancingFullAccess and below inline permissions. 

Visit AWS website (https://console.aws.amazon.com/console/home), create below inline policy named `AllowCloudWatchLogsFromEC2Instance` for the IAM user used with CloudAdopt:  
```json
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Effect": "Allow",
			"Action": [
				"logs:CreateLogGroup",
				"logs:CreateLogStream",
				"logs:PutLogEvents",
				"logs:DescribeLogStreams"
			],
			"Resource": "arn:aws:logs:*:*:*"
		}
	]
}  
```  
Visit AWS website (https://console.aws.amazon.com/console/home), create below inline policy named `Allow-ECS-Task-Execution-Role-Creation` for the IAM user used with CloudAdopt:  
```json
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "AllowECSTaskExecutionRoleCreation",
			"Effect": "Allow",
			"Action": [
				"iam:CreateRole",
				"iam:AttachRolePolicy",
				"iam:GetRole",
				"iam:PutRolePolicy",
				"iam:CreateInstanceProfile",
				"iam:AddRoleToInstanceProfile",
				"iam:PassRole"
			],
			"Resource": "arn:aws:iam::*:role/CloudAdoptTaskExecutionRole"
		},
		{
			"Sid": "AllowPassToECS",
			"Effect": "Allow",
			"Action": "iam:PassRole",
			"Resource": "arn:aws:iam::*:role/CloudAdoptEC2InstanceRole",
			"Condition": {
				"StringEquals": {
					"iam:PassedToService": "ec2.amazonaws.com"
				}
			}
		}
	]
}  
```  

In CloudAdopt, create a scratchpad `aws_ecs_nginx_task` attachment `1777717611_32_aws_ecs_nginx_task.txt` with below code:  
```json  
{
    "family": "cloudadoptin_Enter APP Name_",
    "networkMode": "cloudadoptin_Enter network Mode (Ex: awsvpc)_",
    "containerDefinitions": [{
        "name": "cloudadoptin_Enter Container Name_",
        "image": "cloudadoptin_Enter Image URI (Ex: nginx:latest)_",
        "portMappings": [{"containerPort": cloudadoptin_Enter Port Number (Ex: 80)_, "hostPort": cloudadoptinrep_Enter Port Number (Ex: 80)_, "protocol": "tcp"}],
        "logConfiguration": {
            "logDriver": "awslogs",
            "options": {
                "awslogs-group": "/ecs/cloudadoptinrep_Enter APP Name_",
                "awslogs-region": "cloudadoptaws_region",
                "awslogs-stream-prefix": "ecs",
                "awslogs-create-group": "true"
            }
        }
    }],
    "requiresCompatibilities": ["EC2"],
    "cpu": "cloudadoptin_Enter the number of CPU units (Ex: 256 for 0.25 vCPU, 1024 for 1 vCPU)_",
    "memory": "cloudadoptin_Enter the memory in MB (Ex: 512 for 512 MB of RAM)_"
}  
```  
Assume a VPC `vpc-03a2557a68f99cc4b` with subnets `subnet-0130397c218b87fd4,subnet-01f8c2fda8ba10b80` and security group `sg-01bdf05f3eb7e4737` exists.  

Assume 2 ubuntu vms launched with AMI `ami-02d26659fd82cf299`, one with name `'UbuntuVM'` and another with name `'ubuntuEcs1'`.  

In Cloud -> VMs page select `'ubuntuEcs1'` then execute tasks `setup_aws_cli_linux_default`, `setup_docker_container_engine_linux_default` and `setup_aws_ec2_ecs_container_agent_linux_default`. Enter below value when `setup_aws_ec2_ecs_container_agent_linux_default` task prompts  
```  
test-cluster17  
```  

In Cloud -> VMs page select `UbuntuVM` then execute tasks `setup_aws_cli_linux_default`, `setup_jq_json_processor_linux_default`. Run `setup_aws_ecs_container_service_linux_default` task, enter below values in sequence when prompted:  
```  
aws_ecs_nginx_task  
1785142319_24_aws_ecs_nginx_task.txt  
test-app  
awsvpc  
testnginx  
nginx:latest  
80  
256  
512  
vpc-03a2557a68f99cc4b  
subnet-0130397c218b87fd4,subnet-01f8c2fda8ba10b80  
sg-01bdf05f3eb7e4737  
test-cluster17  
EC2  
1
```  
Amazon ECS will pull the `nginx:latest` image directly from Docker Hub, which is the default public container registry. Upon successful execution, in AWS website (https://console.aws.amazon.com/console/home) a Load Balancer `'test-app-alb'`, an ECS Cluster `'test-cluster17'` running 1 Nginx container can be found. In Elastic container service -> clusters page, click on `'test-cluster17'` -> `'test-cluster17'` page Tasks tab shows the running tasks. In EC2 -> Load Balancer page select the load balancer `'test-app-alb'`, copy DNS name (ex: http://test-app-alb-1658280223.ap-south-1.elb.amazonaws.com/) and run it in browser it will display 'Welcome to nginx!' web page. CloudWatch -> Log management page Log Groups tab shows `/ecs/test-app` log group, click on the `/ecs/test-app' group page  Log Streams tab shows the captured log files.

Run `cleanup_aws_ecs_service_linux_default` task to teardown the above created ECS infrastructure when it is no longer needed. Remember when launch type is EC2, user has to explicitly delete the provisioned EC2 instances. 