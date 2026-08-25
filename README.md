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

## Deployment

## Design Decisions

|Decision|Why|
|-|-|
|VPC CIDR|Address range that allows future subnets allocation|
|Public subnet|A single EC2 instance on one subnet for infrastructure simplicity and directly internet-facing through the IGW|
|CIDR range|Limited the range to /28 as sufficient for only one EC2 instance and a little wiggle room for flexibility|
|EC2 internet-reachable|The NGINX page is intentionally public and there is no load balancer or other infrastructure in between, the EC2 itself is the inbound path|
|Allow inbound access to port 80 TCP| Port 80 serves the nginx default page |
|Allow inbound access to port 22 TCP from personal computer's public IP|This allows administration access to the EC2|
|Allow all outbound traffic|There is no specific outbound restriction needed|

## Recommendations