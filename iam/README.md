# IAM Configuration

## IAM Role

Role Name: VPCEndpointEC2Role

Trusted Entity: Amazon EC2

## Attached Policies

1. AmazonSSMManagedInstanceCore
   - AWS managed policy
   - Enables Systems Manager connectivity

2. VPCEndpointS3ReadOnlyPolicy
   - Customer managed policy
   - Allows listing and reading objects from a specific S3 bucket

## Security Principles

- Least privilege access
- Temporary IAM credentials
- No hardcoded access keys
- EC2 instance profile authentication
- IMDSv2 enabled

Replace YOUR_BUCKET_NAME in the S3 policy before deployment.
