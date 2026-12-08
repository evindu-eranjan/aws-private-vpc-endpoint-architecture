# VPC Endpoint Configuration

## S3 Gateway Endpoint

- Name: enterprise-s3-endpoint
- Service: com.amazonaws.ap-southeast-1.s3
- Type: Gateway
- VPC: enterprise-vpc
- Route Table: private-rt
- Endpoint Policy: Full Access

Purpose:
Enable private connectivity to Amazon S3 without
requiring a NAT Gateway or Internet Gateway.

## SSM Interface Endpoint

- Name: enterprise-ssm-endpoint
- Service: com.amazonaws.ap-southeast-1.ssm
- Type: Interface
- VPC: enterprise-vpc
- Subnet: private-subnet-01
- Private DNS: Enabled
- Security Group: ssm-endpoint-sg
- Endpoint Policy: Full Access

Purpose:
Enable Systems Manager API communication.

## SSMMessages Interface Endpoint

- Name: enterprise-ssmmessages-endpoint
- Service: com.amazonaws.ap-southeast-1.ssmmessages
- Type: Interface
- VPC: enterprise-vpc
- Subnet: private-subnet-01
- Private DNS: Enabled
- Security Group: ssm-endpoint-sg
- Endpoint Policy: Full Access

Purpose:
Provide Session Manager control and data channels.

## Shared Endpoint Architecture

Both private EC2 instances use the same SSM and
SSMMessages Interface Endpoints.

Separate endpoints are not required for each instance.

## Authorization

VPC Endpoints provide private network connectivity.
IAM policies control access to AWS resources.

A Full Access endpoint policy does not independently
grant S3 permissions to EC2 instances.
