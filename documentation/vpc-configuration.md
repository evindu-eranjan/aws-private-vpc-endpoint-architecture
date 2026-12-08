# VPC Configuration

## VPC

- Name: enterprise-vpc
- Region: ap-southeast-1 (Singapore)
- IPv4 CIDR: 10.20.0.0/16
- DNS Resolution: Enabled
- DNS Hostnames: Enabled

## Private Subnet

- Name: private-subnet-01
- Auto-assign Public IPv4: Disabled
- Associated Route Table: private-rt

## Private Route Table

| Destination | Target |
|---|---|
| VPC CIDR | Local |
| S3 Managed Prefix List | S3 Gateway Endpoint |

## EC2 Instances

- Operating System: Amazon Linux 2023
- Public IP: Disabled
- IAM Role: VPCEndpointEC2Role
- Security Group: private-ec2-sg
- Remote Access: AWS Systems Manager Session Manager

## Network Design

- No NAT Gateway required.
- No direct internet access from private instances.
- No bastion host required.
- AWS services accessed through VPC Endpoints.
