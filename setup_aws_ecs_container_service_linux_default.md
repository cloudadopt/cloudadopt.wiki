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