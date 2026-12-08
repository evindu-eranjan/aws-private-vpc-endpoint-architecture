# Security Group Configuration

## Private EC2 Security Group

Name: private-ec2-sg
VPC: enterprise-vpc

### Inbound Rules

No inbound rules configured.

### Outbound Rules

| Type | Protocol | Port | Destination |
|---|---|---|---|
| All traffic | All | All | 0.0.0.0/0 |

## Interface Endpoint Security Group

Name: ssm-endpoint-sg
VPC: enterprise-vpc

### Inbound Rules

| Type | Protocol | Port | Source |
|---|---|---|---|
| HTTPS | TCP | 443 | private-ec2-sg |

### Outbound Rules

| Type | Protocol | Port | Destination |
|---|---|---|---|
| All traffic | All | All | 0.0.0.0/0 |

## Security Design

- Both EC2 instances share the same security group.
- Both Interface Endpoints share the same endpoint security group.
- EC2 instances initiate outbound HTTPS connections.
- No inbound SSH access is required.
- Security groups are stateful.
- S3 Gateway Endpoints do not use security groups.

## Traffic Flow

Private EC2 -> HTTPS 443 -> Interface Endpoint -> AWS Service

## Future Security Improvements

- Restrict EC2 outbound traffic.
- Implement restrictive VPC Endpoint policies.
- Enable Session Manager audit logging.

These improvements are not implemented in the current lab.
