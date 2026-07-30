**Prerequisites:** This task must be executed on a machine with the AWS CLI and jq already installed.
if loadbalancer, in awsconsole ec2->load balancer ->load balancer name page copy dns name and try in browser.

**AWS Auto Scaling (ASG):** AWS Auto Scaling is a service that automatically adjusts your compute resources based on real-time application demand. When you create an ASG, you establish the boundaries for your scale: 
* Minimum Capacity: The absolute lowest number of instances that must be running at all times (e.g., 2 instances for high availability).
* Maximum Capacity: The upper limit of instances to prevent runaway costs during massive traffic spikes.
* Desired Capacity: The target number of instances you want running right now.

**Launch Template:** Before AWS can automatically spin up a new instance, it needs instructions on exactly what to build. The launch template defines the Amazon Machine Image (AMI), instance type (e.g., t3.medium), security groups, network settings, and storage volumes. 

**Load Balancer:** AS ASG keeps manages compute resources in the background, Load Balancer can act as the single, static front door for your entire application. Load Balancer constantly pings the compute resources. If one server crashes or freezes, the Load Balancer instantly marks it as "Unhealthy" and reroutes all traffic to the remaining healthy servers until the ASG replaces the broken one. ASG sees the Load Balancer's Unhealthy flag. The ASG launches a brand-new, fresh EC2 instance to replace it, restoring your desired capacity.

**CloudMap (Service Discovery):** If an Internal service has to use ASG managed compute resources, cost of a load balancer can be avoided by using CloudMap. ASG automatically registers new launched compute resources private IP address in a private DNS registry (e.g., backend.domainname.local). Internal service can simply route traffic to backend.domainname.local

For CloudMap with cutstom healthcheck type ensure below configuration:
The subnets you provide for the ASG/Lambda have a path to a NAT Gateway (so the script doesn't skip creating the VPC Endpoints).
Or, if you are using private subnets without a NAT Gateway, ensure your VPC has DNS hostnames and DNS resolution enabled so the script successfully builds the internal VPC Endpoints for Boto3.
Your Security Group allows inbound HTTPS (Port 443) from itself.

**Testing:**