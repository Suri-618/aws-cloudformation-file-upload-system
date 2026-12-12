# AWS CloudFormation – Cloud File Upload & Notification System

An Infrastructure-as-Code project that provisions a cloud-based file upload application on AWS using **AWS CloudFormation**. Users upload files through a Flask web application hosted on Amazon EC2. Files are stored in a private Amazon S3 bucket, and upload notifications are delivered through Amazon SNS.

This project demonstrates CloudFormation stack creation and updates, cloud networking, event-driven serverless integration, IAM permissions, and reliable notification handling.

## Architecture

The project contains two infrastructure versions.

- **Version 1 – Direct Notification:** Amazon S3 object-created events are sent directly to Amazon SNS.
- **Version 2 – Formatted Notification:** S3 events invoke an AWS Lambda function that formats the notification and publishes it to SNS. Lambda asynchronous invocation is configured with retry attempts and an SQS failure destination for events that cannot be processed successfully.

### Version 1 – Architecture Flow

```text
User
  |
  v
Flask Web Application (Amazon EC2)
  |
  v
Private Amazon S3 Bucket
  |
  v
Amazon SNS
  |
  v
Email Notification
```

### Version 2 – Architecture Flow

```text
User
  |
  v
Flask Web Application (Amazon EC2)
  |
  v
Private Amazon S3 Bucket
  |
  v
AWS Lambda Notification Formatter
  |
  v
Amazon SNS
  |
  v
Email Notification

Lambda Asynchronous Failures
  |
  v
Amazon SQS Failure Queue
```

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| AWS CloudFormation | Infrastructure provisioning and updates |
| Amazon EC2 | Hosts the Flask web application |
| Amazon VPC | Provides network isolation |
| Amazon S3 | Stores uploaded files privately |
| Amazon SNS | Sends email notifications |
| AWS Lambda | Formats notifications in Version 2 |
| Amazon SQS | Stores failed Lambda events |
| AWS IAM | Manages permissions and access |
| Amazon CloudWatch | Logs and monitoring |

## Application Features

- Web-based file upload interface built with Flask.
- Supports TXT, PDF, PNG, JPG, and JPEG files.
- Maximum upload size of 5 MiB.
- Stores uploaded objects under the `uploads/` prefix in S3.
- S3 server-side encryption using AES-256.
- S3 Block Public Access enabled.
- S3 bucket ownership controls.
- IAM instance profile for EC2 access.
- SNS email notifications for uploaded files.
- Lambda-based notification formatting in Version 2.
- Configured asynchronous Lambda retries.
- SQS failure destination for unsuccessful Lambda processing.

## CloudFormation Templates

| Template | Description |
|---|---|
| `file-upload-v1.yaml` | Base infrastructure with direct S3-to-SNS notifications |
| `file-upload-v2.yaml` | Enhanced infrastructure with Lambda notification formatting and SQS failure handling |

The templates use parameters for:

- S3 bucket name
- Notification email address
- VPC and subnet CIDR blocks
- Allowed HTTP CIDR
- EC2 instance type
- Environment configuration
- S3 versioning
- Resource ownership tags
- AMI ID

The subnet Availability Zone is selected dynamically using CloudFormation intrinsic functions.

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
│   ├── cloudformation-stack.png
│   ├── cloudformation-resource-changes.png
│   ├── drift-detection.png
│   ├── sns-notification.png
│   ├── stack-resources.png
│   └── upload-webpage.png
│
├── README.md
├── .gitignore
└── LICENSE
```

## Deployment

### Prerequisites

- AWS account with the required permissions.
- AWS CLI or AWS Management Console.
- An email address for SNS subscription confirmation.
- A globally unique S3 bucket name.
- Public IPv4 address in CIDR notation.

**Deployment Region:** `us-east-1` (US East – N. Virginia).

### Deployment Workflow

1. Validate the CloudFormation template.
2. Create a stack using `templates/file-upload-v1.yaml`.
3. Configure the required parameters.
4. Confirm the SNS email subscription.
5. Access the Flask application and test file uploads.
6. Create and review a CloudFormation change set using `templates/file-upload-v2.yaml`.
7. Execute the change set.
8. Verify the updated infrastructure and notification configuration.

Review all parameters before deployment. AWS resources may incur charges.

## Validation and Development Tools

| Tool | Purpose |
|---|---|
| AWS CLI | AWS resource management and validation |
| AWS CloudFormation | Infrastructure deployment and updates |
| cfn-lint | CloudFormation template linting |
| Git | Version control |
| GitHub | Source code hosting |

### CloudFormation Template Validation

Run the following commands:

```powershell
cfn-lint .\templates\file-upload-v1.yaml
cfn-lint .\templates\file-upload-v2.yaml
```

Validate templates using AWS CLI:

```powershell
aws cloudformation validate-template --template-body file://templates/file-upload-v1.yaml --region us-east-1

aws cloudformation validate-template --template-body file://templates/file-upload-v2.yaml --region us-east-1
```

## Security Considerations

- S3 Block Public Access is enabled.
- Uploaded objects use server-side encryption.
- EC2 accesses S3 through an IAM instance profile.
- Application permissions are restricted to the designated S3 prefix.
- HTTP ingress is restricted using the `AllowedHttpCIDR` parameter.
- Basic file validation is implemented.
- Malware scanning is not included.

**Important:** This lab uses HTTP rather than HTTPS. Do not upload sensitive or confidential files. A production deployment should include HTTPS, malware scanning, stronger monitoring, and a security review.

## Documentation

- [System Architecture](docs/architecture.md)
- [AWS Deployment Guide](docs/deployment-guide.md)
- [CloudFormation Change Set Guide](docs/change-set-guide.md)

## Screenshots

### 1. File Upload Web Application

![Upload Webpage](screenshots/upload-webpage.png)

### 2. CloudFormation Stack

![CloudFormation Stack](screenshots/cloudformation-stack.png)

### 3. Stack Resources

![Stack Resources](screenshots/stack-resources.png)

### 4. CloudFormation Resource Changes

![CloudFormation Resource Changes](screenshots/cloudformation-resource-changes.png)

### 5. CloudFormation Drift Detection

![Drift Detection](screenshots/drift-detection.png)

### 6. SNS Email Notification

![SNS Notification](screenshots/sns-notification.png)

## Author

**Surendra Kumar Battagani**

- GitHub: [Suri-618](https://github.com/Suri-618)
- Repository: [AWS CloudFormation – Cloud File Upload & Notification System](https://github.com/Suri-618/aws-cloudformation-file-upload-system)

---

*Built as a hands-on AWS project to explore Infrastructure as Code, cloud networking, secure object storage, and event-driven serverless integrations.*
