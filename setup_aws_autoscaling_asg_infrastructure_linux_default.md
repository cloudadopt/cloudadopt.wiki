**Prerequisites:** This task must be executed on a machine with the AWS CLI and jq already installed.
if loadbalancer, in awsconsole ec2->load balancer ->load balancer name page copy dns name and try in browser.

For CloudMap with cutstom healthcheck type ensure below configuration:
The subnets you provide for the ASG/Lambda have a path to a NAT Gateway (so the script doesn't skip creating the VPC Endpoints).
Or, if you are using private subnets without a NAT Gateway, ensure your VPC has DNS hostnames and DNS resolution enabled so the script successfully builds the internal VPC Endpoints for Boto3.
Your Security Group allows inbound HTTPS (Port 443) from itself.

**Testing:**