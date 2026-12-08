# Testing and Validation

## Test 01 - Private EC2 Connectivity

Objective:
Access private EC2 instances without public IP addresses,
a bastion host, or inbound SSH access.

Method:
Connect using AWS Systems Manager Session Manager.

Result: PASS (confirmed during the lab)

## Test 02 - Shared Interface Endpoints

Objective:
Use the same SSM and SSMMessages Interface Endpoints
for multiple private EC2 instances.

Validation commands:

    hostname
    hostname -I

    getent hosts ssm.ap-southeast-1.amazonaws.com

    getent hosts ssmmessages.ap-southeast-1.amazonaws.com

Expected results:

- Different EC2 hostnames.
- Different EC2 private IP addresses.
- Shared endpoint private IP addresses.
- Successful Session Manager connectivity.

Result: Both instances reported connected.
DNS command outputs were not retained.

## Test 03 - Private S3 Connectivity

Objective:
Access Amazon S3 through the S3 Gateway Endpoint.

Command:

    aws s3 ls s3://YOUR_BUCKET_NAME

Result: PASS

The test.txt object was successfully listed.

## Test 04 - S3 Object Download

Command:

    aws s3 cp s3://YOUR_BUCKET_NAME/test.txt /tmp/test.txt

Expected result: Successful download.

## Test 05 - IAM Least Privilege

Command:

    aws s3 cp /tmp/upload-test.txt s3://YOUR_BUCKET_NAME/

Expected result: AccessDenied.

The IAM policy grants read-only access and does not
grant s3:PutObject permissions.

## Test 06 - Internet Isolation

Command:

    curl -I --connect-timeout 5 https://example.com

Expected result: Connection failure or timeout.

## Validation Summary

| Test | Status |
|---|---|
| Private EC2 connectivity | Passed |
| Shared Session Manager connectivity | User confirmed |
| Shared endpoint DNS resolution | Output not retained |
| S3 object listing | Passed |
| S3 object download | Output not retained |
| Unauthorized S3 upload | Output not retained |
| Direct internet isolation | Output not retained |

## Conclusion

The lab demonstrated private AWS service connectivity
using shared Interface Endpoints and an S3 Gateway
Endpoint without requiring a NAT Gateway.

