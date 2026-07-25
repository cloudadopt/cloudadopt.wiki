**Prerequisites:** AWS IAM account with permissions AmazonECS_FullAccess, ElasticLoadBalancingFullAccess. This task must be executed on a machine with the AWS CLI and jq already installed.

****Note:**** AWS charges Load Balancer at hourly rate and traffic. Delete Load Balancer if not needed. 

This task accepts an ECS container task definition file as input. It orchestrates the AWS environment by automatically provisioning the necessary Load Balancer, ECS Cluster, then launching or updating the ECS Service for the specified task if they do not already exist.

Supported launch types: 
1. EC2 
2. FARGATE  

FARGATE	supports only awsvpc network mode. EC2	supports awsvpc, bridge, host, or none network modes. If mode is empty script defaults to awsvpc.  
In awsvpc mode, every single Task gets its own Elastic Network Interface (ENI) and a private IP address straight from your AWS VPC.

When Launch type is EC2, user must provision EC2 instances with Docker and ECS Agent installed on them and register them to ECS cluster.  
Amazon ECS-Optimized AMIs comes with Docker and ECS Agent pre-installed.  
When Launch Type is EC2 and Network Mode is awsvpc, run **setup_aws_ec2_ecs_agent_linux_default** task on EC2 instances if the AMI image is not Amazon ECS-Optimized AMI .

ECS runs the required number of Tasks (which contain one or more containers) as specified by the ECS Service configuration, using the blueprint provided by the Task Definition.  

In the Fargate launch type, tasks are run on serverless compute infrastructure fully managed by AWS (Pay per container).  

In the EC2 launch type, tasks are run on Amazon EC2 instances registered to your ECS cluster, where you are responsible for provisioning, scaling, and managing the underlying host servers (Pay for the server).  

A single task can have multiple containers, all those containers are placed together on the exact same underlying host, all share the same lifecycle (they are started and stopped together), the same network interface.

Testing:  
Assume there is a scratchpad "aws_ecs_nginx_task" attachment "1777717611_32_aws_ecs_nginx_task.txt" with below code:  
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
Assume a VPC vpc-03a2557a68f99cc4b with subnets subnet-0130397c218b87fd4,subnet-01f8c2fda8ba10b80 and security group sg-01bdf05f3eb7e4737 exists.
Assume 2 ubuntu vms exists with AMI ami-02d26659fd82cf299, one with name 'UbuntuVM' and another   
Run setup_aws_ecs_container_service_linux_default task, give below values in sequence for each prompt when prompted:  
```  
aws_ecs_nginx_task  
1777717611_32_aws_ecs_nginx_task.txt  
test-app  
test-cluster17  
vpc-03a2557a68f99cc4b  
subnet-0130397c218b87fd4,subnet-01f8c2fda8ba10b80  
sg-01bdf05f3eb7e4737  
EC2  
1
nginx:latest  
80  
awsvpc  
testnginx  
```  
