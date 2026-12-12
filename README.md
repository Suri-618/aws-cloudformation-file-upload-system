# AWS CloudFormation – Cloud File Upload & Notification System

A cloud-based file upload and notification system built using AWS CloudFormation. This project demonstrates Infrastructure as Code (IaC), automated resource provisioning, S3 file storage, SNS notifications, Lambda integration, and failure handling.

## Overview

This project provides a web-based file upload system hosted on AWS infrastructure.

It uses AWS CloudFormation to provision and manage the required resources through reusable YAML templates.

Two versions are implemented:

- **Version 1:** Direct S3-to-SNS notification architecture.
- **Version 2:** S3-to-Lambda-to-SNS architecture with SQS-based failure handling.

## Architecture

### Version 1 – Direct S3 to SNS

When a file is uploaded to the S3 bucket, an event notification is triggered and sent directly to an SNS topic. Subscribers receive an email notification.

**Workflow:**

1. User uploads a file through the web application.
2. The file is stored in an Amazon S3 bucket.
3. S3 generates an object-created event.
4. The event triggers an SNS notification.
5. Subscribers receive an email notification.

### Version 2 – S3, Lambda, SNS and SQS

Version 2 introduces AWS Lambda to process and format notifications before sending them through SNS.

An SQS queue is configured as the failure destination for asynchronous Lambda invocation failures.

**Workflow:**

1. User uploads a file through the web application.
2. The file is stored in an Amazon S3 bucket.
3. S3 triggers the Lambda function.
4. Lambda processes the event and formats the notification.
5. The formatted notification is published to SNS.
6. Subscribers receive an email notification.
7. Failed asynchronous Lambda events are sent to an SQS failure queue.

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| AWS CloudFormation | Infrastructure as Code |
| Amazon EC2 | Hosts the file upload web application |
| Amazon S3 | Stores uploaded files |
| Amazon SNS | Sends email notifications |
| AWS Lambda | Processes and formats S3 event notifications |
| Amazon SQS | Stores failed Lambda invocation events |
| Amazon VPC | Provides network isolation |
| Amazon EC2 Security Groups | Controls inbound and outbound traffic |
| AWS IAM | Manages permissions and access |

## Application Features

- Web-based file upload interface.
- Cloud-based file storage using Amazon S3.
- Automated notifications using Amazon SNS.
- Infrastructure provisioning using CloudFormation.
- Separate CloudFormation templates for Version 1 and Version 2.
- Lambda-based notification processing in Version 2.
- SQS failure destination for asynchronous Lambda invocation.
- Configurable infrastructure parameters.
- Resource tagging and environment configuration.

## CloudFormation Templates

| Template | Description |
|---|---|
| `templates/file-upload-v1.yaml` | Creates the Version 1 infrastructure with direct S3-to-SNS notifications. |
| `templates/file-upload-v2.yaml` | Creates the Version 2 infrastructure with Lambda notification processing and SQS failure handling. |

## Repository Structure

```text
aws-cloudformation-file-upload-system/
│
├── templates/
│   ├── file-upload-v1.yaml
│   └── file-upload-v2.yaml
│
├── docs/
│   ├── architecture.md
│   ├── deployment-guide.md
│   └── change-set-guide.md
│
├── screenshots/
│   ├── Resource changes.png
│   ├── cloudformation-stack.png
│   ├── drift resource.png
│   ├── resources.png
│   ├── sns-notification.png
│   └── webpage.png
│
├── .gitignore
├── LICENSE
└── README.md
```

## Prerequisites

Before working with this project, make sure you have:

- An AWS account.
- AWS CLI installed and configured.
- AWS credentials with the required permissions.
- CloudFormation access.
- `cfn-lint` installed for template validation.

## Configuration

Configure your AWS CLI credentials:

```bash
aws configure
```

Provide the following information:

- AWS Access Key ID
- AWS Secret Access Key
- Default region name
- Default output format

## Template Validation

Validate the CloudFormation templates using `cfn-lint`:

```bash
cfn-lint templates/file-upload-v1.yaml
cfn-lint templates/file-upload-v2.yaml
```

Validate the templates using AWS CLI:

```bash
aws cloudformation validate-template \
  --template-body file://templates/file-upload-v1.yaml \
  --region us-east-1
```

```bash
aws cloudformation validate-template \
  --template-body file://templates/file-upload-v2.yaml \
  --region us-east-1
```

## CloudFormation Parameters

The templates use configurable parameters, including:

- `NotificationEmail`
- `SnsDisplayName`
- `SubnetCIDR`
- `BucketName`
- `VpcCIDR`
- `AllowedHttpCIDR`
- `Environment`
- `InstanceType`
- `EnableVersioning`
- `OwnerTag`
- `AmiId`

These parameters allow infrastructure settings to be customized without modifying the template itself.

## Security Considerations

- S3 buckets are configured for private file storage.
- IAM roles and policies provide service-specific permissions.
- Security groups control network access.
- CloudFormation manages infrastructure through declarative templates.
- Lambda permissions are configured for the required event processing.
- SQS provides a failure destination for asynchronous Lambda invocations.

## Screenshots

### 1. File Upload Webpage

![File Upload Webpage](screenshots/webpage.png)

### 2. CloudFormation Stack

![CloudFormation Stack](screenshots/cloudformation-stack.png)

### 3. Stack Resources

![Stack Resources](screenshots/resources.png)

### 4. CloudFormation Resource Changes

![Resource Changes](screenshots/Resource%20changes.png)

### 5. CloudFormation Drift Detection

![Drift Detection](screenshots/drift%20resource.png)

### 6. SNS Email Notification

![SNS Notification](screenshots/sns-notification.png)

## Documentation

Additional project documentation:

- [Architecture Documentation](docs/architecture.md)
- [Deployment Guide](docs/deployment-guide.md)
- [Change Set Guide](docs/change-set-guide.md)

## Useful AWS Documentation

- [AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)
- [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)

## Author

**Surendra Kumar Battagani**

- GitHub: [Suri-618](https://github.com/Suri-618)
- LinkedIn: [Surendra Kumar](https://www.linkedin.com/in/surendra-kumar-202b76337/)
