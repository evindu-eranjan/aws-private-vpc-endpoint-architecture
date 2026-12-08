# Implementation Guide

## 1. Create VPC

- Create enterprise-vpc.
- Enable DNS resolution and DNS hostnames.
- Create a private subnet.
- Disable automatic public IPv4 assignment.
- Create and associate a private route table.

## 2. Configure Amazon S3

- Create an S3 bucket in ap-southeast-1.
- Enable Block Public Access.
- Upload a sample test.txt file.

## 3. Configure IAM

- Create a custom S3 read-only policy.
- Create VPCEndpointEC2Role.
- Select EC2 as the trusted service.
- Attach AmazonSSMManagedInstanceCore.
- Attach the custom S3 read-only policy.

## 4. Create Security Groups

### Private EC2 Security Group

- Name: private-ec2-sg
- Inbound: No rules
- Outbound: All traffic

### Endpoint Security Group

- Name: ssm-endpoint-sg
- Inbound: HTTPS TCP 443
- Source: private-ec2-sg

## 5. Create Interface Endpoints

Create the following endpoints:

- com.amazonaws.ap-southeast-1.ssm
- com.amazonaws.ap-southeast-1.ssmmessages

Configuration:

- Type: Interface
- VPC: enterprise-vpc
- Subnet: private-subnet-01
- Private DNS: Enabled
- Security Group: ssm-endpoint-sg
- Endpoint Policy: Full Access

## 6. Create S3 Gateway Endpoint

- Service: com.amazonaws.ap-southeast-1.s3
- Type: Gateway
- VPC: enterprise-vpc
- Route Table: private-rt
- Endpoint Policy: Full Access

## 7. Launch Private EC2 Instances

Launch two EC2 instances using:

- AMI: Amazon Linux 2023
- Subnet: private-subnet-01
- Public IP: Disabled
- Security Group: private-ec2-sg
- IAM Role: VPCEndpointEC2Role
- Instance Metadata Service: Enabled
- IMDS Version: V2 only
- Metadata Response Hop Limit: 1

## 8. Connect Using Session Manager

Navigate to:

EC2 > Instances > Connect > Session Manager

Connect to both private EC2 instances independently.

## 9. Verify Private Connectivity

Run the following commands on both instances:

    hostname
    hostname -I

    getent hosts ssm.ap-southeast-1.amazonaws.com

    getent hosts ssmmessages.ap-southeast-1.amazonaws.com

Verify S3 connectivity:

    aws s3 ls s3://YOUR_BUCKET_NAME --region ap-southeast-1

Download a test object:

    aws s3 cp s3://YOUR_BUCKET_NAME/test.txt /tmp/test.txt

## 10. Validate Security

- Confirm EC2 instances have no public IP.
- Confirm no inbound SSH rules exist.
- Confirm private endpoint DNS resolution.
- Confirm both instances share the interface endpoints.
- Confirm S3 access follows IAM permissions.

## 11. Cleanup

When the lab is no longer required:

- Terminate both EC2 instances.
- Delete both Interface Endpoints.
- Delete the S3 Gateway Endpoint.
- Remove dedicated security groups.
- Remove lab-specific IAM roles and policies.
- Empty and delete the test S3 bucket.
- Delete dedicated subnets and route tables.
- Delete the VPC if it is no longer required.

Do not delete resources shared with other workloads.

## Cost Considerations

Interface Endpoints incur hourly and data processing charges.

EC2 instances and EBS volumes may incur charges.

S3 Gateway Endpoints have no additional endpoint charge,
but standard S3 charges still apply.

