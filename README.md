# aws-terraform-infra-cicd

## Project Statement

This project aims to build an AWS infrastructure to host a simple webpage. This infrastructure will be provisioned using Terraform. The source code will be stored in GitHub. Code formatting and validation will be performed alongside Trivy security misconfiguration scanning through a CI/CD pipeline in GitHub Actions.

This project aims to demonstrate infrastructure lifecycle management through Terraform and a CI/CD pipeline. It also aims to demonstrate basic AWS infrastructure design and implementation.

## Stack

## Architecture
### Network

#### CIDR Range
|Subnet|CIDR Range|
|-|-|
|VPC CIDR|`10.0.0.0/24`|
|Public Subnet|`10.0.0.0/28`|

### Route
|Destination|Target|
|-|-|
|`10.0.0.0/24`|local|
|`0.0.0.0/0`|IGW|

### Security Group
|Direction|Protocol|Port|Source/Destination|
|-|-|-|-|
|Inbound|TCP|80|`0.0.0.0/0`|
|Inbound|TCP|22|`<device-public-IP>/32`|
|Outbound|All|All|`0.0.0.0/0`|

#### AWS

Internet --> Internet Gateway --> VPC Routing --> Public Subnet --> EC2 Instance --> NGINX

### Compute

#### EC2
- AMI: Amazon Linux 2023
- Instance Type: t3.micro

### Bootstrap
1. EC2 Launches
2. Shell script is passed using EC2 `user_data`
3. Cloud-init executes the script in EC2
4. Script installs Nginx
5. Script creates `index.html` into the Nginx web root `/var/www/html/`
<!--TODO: Verify correct path once EC2 is launched and Nginx is installed-->
6. Script starts and enables Nginx

### Verification
|Verification|Command|
|-|-|
|Nginx starts|`systemctl status nginx`|
|Nginx returns the static HTML|`curl http://<EC2-public-ip>`|

### Prerequisites
1. Generate SSH key pair and copy the public key path into an input variable into `public_key = file(var.public_key_path)` in the EC2 configuration.

### Troubleshooting
- EC2 admin user is accessible using a locally generated SSH key pair with the public key registered as an `aws_key_pair` and referenced when the EC2 is launched. The private key remains local in the machine.

## Deployment

## Design Decisions

|Decision|Why|
|-|-|
|VPC CIDR|Address range that allows future subnets allocation|
|Public subnet|A single EC2 instance on one subnet for infrastructure simplicity and directly internet-facing through the IGW|
|CIDR range|Limited the range to /28 as sufficient for only one EC2 instance and a little wiggle room for flexibility|
|EC2 internet-reachable|Nginx is serving the status webpage to a port that is intentionally public and there is no load balancer or other infrastructure in between, the EC2 itself is the inbound path|
|SSH instead of SSM|For simplicity of the architecture |
|Allow inbound access to port 80 TCP| Port 80 serves the static index.html |
|Allow inbound access to port 22 TCP from personal computer's public IP|This allows administration access to the EC2|
|Allow all outbound traffic|There is no specific outbound restriction needed|
|Amazon Linux 2023 as AMI|Lightweight, AWS native, and available in the free plan account|
|t3.micro as EC2 instance type|2 vCPU and 1GB RAM is enough for minimal nginx workload with extra wiggle room|
|Nginx as workload|Quick and lightweight installation that serves a static webpage|


## Learnings and Recommendations

- In this project I used SSH as main entry point into the EC2 instance. In production environments, I would explore Systems Manager Session Manager to avoid handling SSH keys and exposing an inbound port.