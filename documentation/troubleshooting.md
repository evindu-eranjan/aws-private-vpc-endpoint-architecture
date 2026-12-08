# Troubleshooting Guide

## Issue 01 - SSM Agent Credential Acquisition Failure

### Symptoms

- SSM Agent unable to acquire credentials.
- No valid credentials could be retrieved for EC2 identity.
- Session Manager connection unavailable.
- Default Host Management Configuration not enabled.

### Troubleshooting Steps

1. Verified the EC2 IAM instance profile.
2. Verified AmazonSSMManagedInstanceCore policy.
3. Verified the IAM role trust relationship.
4. Checked Instance Metadata Service configuration.
5. Confirmed IMDSv2 was enabled.
6. Configured metadata response hop limit to 1.
7. Rebooted the second EC2 instance.
8. Rechecked Session Manager connectivity.

### Result

Session Manager connectivity was restored.

The exact root cause was not conclusively identified.
A metadata hop limit of 2 is not normally an error
for an SSM Agent running directly on an EC2 host.

## Issue 02 - SSM Endpoint Connectivity

### Troubleshooting Checklist

- Verify VPC DNS resolution.
- Verify VPC DNS hostnames.
- Verify Interface Endpoint status.
- Verify Private DNS configuration.
- Verify endpoint security group inbound HTTPS rules.
- Verify EC2 outbound traffic rules.

### Diagnostic Commands

    sudo systemctl status amazon-ssm-agent

    getent hosts ssm.ap-southeast-1.amazonaws.com

    getent hosts ssmmessages.ap-southeast-1.amazonaws.com

## Issue 03 - S3 Access Troubleshooting

### Connection Timeout

Possible causes:

- Missing S3 Gateway Endpoint.
- Incorrect route table association.
- Network connectivity restrictions.

### Access Denied

Possible causes:

- Missing IAM permissions.
- Incorrect S3 resource ARN.
- Restrictive bucket policy.
- Restrictive endpoint policy.

## Key Lessons

- Network connectivity and IAM authorization are separate.
- VPC Endpoints do not independently grant IAM permissions.
- SSM Agent initiates outbound connections.
- Inbound SSH access is not required for Session Manager.
- Multiple EC2 instances can share Interface Endpoints.
- Troubleshooting should identify the root cause before
  making unnecessary infrastructure changes.

