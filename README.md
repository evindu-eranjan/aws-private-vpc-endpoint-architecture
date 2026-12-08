# AWS Private VPC Endpoint Architecture

## Project Overview

A production-oriented AWS networking lab demonstrating
secure access to AWS services from private EC2 instances
using VPC Gateway and Interface Endpoints.

The architecture eliminates the need for public IP addresses,
NAT Gateways, bastion hosts, and inbound SSH access.

## Project Objectives

- Establish private connectivity to Amazon S3.
- Manage private EC2 instances using AWS Systems Manager.
- Share VPC Interface Endpoints across multiple EC2 instances.
- Implement least-privilege IAM permissions.
- Troubleshoot network connectivity and IAM credential issues.

## Architecture

```mermaid
flowchart TD
    User[Cloud Engineer] --> SSM[AWS Systems Manager]

    subgraph VPC[Enterprise VPC]
        subgraph Private[Private Subnet]
            EC1[Private EC2 01]
            EC2[Private EC2 02]
            EP1[SSM Interface Endpoint]
            EP2[SSMMessages Interface Endpoint]

            EC1 --> EP1
            EC1 --> EP2
            EC2 --> EP1
            EC2 --> EP2
        end

        GW[S3 Gateway Endpoint]
        EC1 --> GW
        EC2 --> GW
    end

    EP1 --> SSM
    EP2 --> SSM
    GW --> S3[Amazon S3]
```

## AWS Services Used

| Service | Purpose |
|---|---|
| Amazon VPC | Isolated network environment |
| Amazon EC2 | Private compute instances |
| Amazon S3 | Object storage |
| AWS Systems Manager | Secure instance management |
| AWS IAM | Authentication and authorization |
| VPC Interface Endpoints | Private service connectivity |
| VPC Gateway Endpoint | Private S3 connectivity |
| Security Groups | Network access control |

## Security Implementation

- Private EC2 instances without public IP addresses.
- No inbound SSH or port 22 access.
- Session Manager for remote administration.
- IAM role-based authentication.
- Least-privilege S3 read-only permissions.
- HTTPS communication through Interface Endpoints.
- IMDSv2 for instance metadata security.
- Security group-based endpoint access control.

## VPC Endpoints

| Endpoint | Type |
|---|---|
| com.amazonaws.ap-southeast-1.s3 | Gateway |
| com.amazonaws.ap-southeast-1.ssm | Interface |
| com.amazonaws.ap-southeast-1.ssmmessages | Interface |

## Key Features

- Shared endpoints across multiple EC2 instances.
- Private AWS service communication.
- No NAT Gateway dependency.
- Centralized instance management.
- Separation of network connectivity and IAM permissions.

## Troubleshooting

The project included troubleshooting of:

- SSM Agent connectivity issues.
- IAM credential acquisition failures.
- IAM trust relationships.
- Instance Metadata Service configuration.
- Endpoint DNS resolution.

## Skills Demonstrated

- AWS Cloud Networking
- VPC Endpoint Configuration
- AWS PrivateLink
- IAM Security
- Linux Administration
- Cloud Infrastructure Troubleshooting
- Secure Remote Server Management




## AWS Architecture Diagram

![AWS Architecture](architecture/architecture.svg)
