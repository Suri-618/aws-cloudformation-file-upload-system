# AWS CloudFormation – Cloud File Upload & Notification System

An Infrastructure-as-Code project that provisions a cloud-based file upload application on AWS using **AWS CloudFormation**. Users upload files through a Flask web application hosted on Amazon EC2. Files are stored in a private Amazon S3 bucket, and upload notifications are delivered by Amazon SNS.

The project explores CloudFormation stack creation and updates, event-driven serverless integration, IAM permissions, and reliable notification handling.

## Architecture

The project contains two infrastructure versions:

- **v1 – Direct notification:** Amazon S3 object-created events are sent directly to Amazon SNS.
- **v2 – Formatted notification:** S3 events invoke an AWS Lambda function, which formats the notification and publishes it to SNS. Lambda asynchronous invocation is configured with retry attempts and an SQS failure destination for events that cannot be processed successfully.

### v1 workflow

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

### v2 workflow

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

Lambda asynchronous failures
 |
 v
Amazon SQS Failure Queue
```

## AWS Services

| Service | Purpose |
|---|---|
| AWS CloudFormation | Infrastructure provisioning and updates |
| Amazon EC2 | Hosts the Flask application |
| Amazon VPC | Network isolation |
| Amazon S3 | Private file storage |
| Amazon SNS | Email notifications |
| AWS Lambda | Notification formatting in v2 |
| Amazon SQS | Lambda failure handling in v2 |
| AWS IAM | Service permissions |
| Amazon CloudWatch | Execution logs and monitoring |

## Application Features

- Web-based file upload interface built with Flask.
- Supports TXT, PDF, PNG, JPG and JPEG files.
- Maximum upload size of 5 MiB.
- Stores uploaded objects under the `uploads/` prefix in S3.
- S3 server-side encryption using AES-256.
- S3 Block Public Access and bucket ownership controls.
- IAM instance profile for EC2 access.
- SNS email notifications.
- Lambda-based notification formatting in v2.
- Configured asynchronous Lambda retries and SQS failure destination.

## CloudFormation Templates

| Template | Description |
|---|---|
| `file-upload-v1.yaml` | Base infrastructure with direct S3-to-SNS notifications |
| `file-upload-v2.yaml` | Lambda notification formatting with SQS failure handling |

The templates use parameters for the S3 bucket name, notification email, network CIDRs, EC2 instance type and environment. The subnet Availability Zone is selected dynamically.

## Repository Structure

```text
aws-cloudformation-file-upload-system/
├── templates/
│   ├── file-upload-v1.yaml
│   └── file-upload-v2.yaml
├── docs/
│   ├── architecture.md
│   ├── deployment-guide.md
│   └── change-set-guide.md
├── screenshots/
├── README.md
├── .gitignore
└── LICENSE
```

## Deployment

### Prerequisites

- AWS account with the required resource permissions.
- AWS CLI or AWS Management Console.
- An email address for SNS subscription confirmation.
- A globally unique S3 bucket name.
- Public IPv4 address in CIDR notation.

**Deployment region:** `us-east-1` (US East – N. Virginia).

### Deployment Workflow

1. Validate the CloudFormation template.
2. Create a stack using `templates/file-upload-v1.yaml`.
3. Configure the required parameters.
4. Confirm the SNS email subscription.
5. Test the Flask application and file upload flow.
6. Create and review a CloudFormation change set using `templates/file-upload-v2.yaml`.
7. Execute the change set and verify the updated infrastructure.

Review all parameters before deployment. AWS resources may incur charges.

## Validation and Development Tools

- **cfn-lint:** CloudFormation template linting.
- **AWS CloudFormation validate-template:** AWS template validation.
- **Git:** Version control and change tracking.

```powershell
cfn-lint .\templates\file-upload-v1.yaml
cfn-lint .\templates\file-upload-v2.yaml
```

## Security Considerations

- S3 Block Public Access is enabled.
- Uploaded objects use server-side encryption.
- EC2 uses temporary credentials through an IAM instance profile.
- The application can upload objects only to the designated S3 prefix.
- HTTP ingress is restricted using the `AllowedHttpCIDR` parameter.
- Basic file validation is implemented; malware scanning is not included.

**Important:** This lab uses HTTP rather than HTTPS. Do not upload sensitive or confidential files. A production deployment should include HTTPS, malware scanning, stronger monitoring and a security review.

## Documentation

- [System Architecture](docs/architecture.md)
- [AWS Deployment Guide](docs/deployment-guide.md)
- [CloudFormation Change Set Guide](docs/change-set-guide.md)

## Author

**Surendra Kumar Battagani**

GitHub: [Suri-618](https://github.com/Suri-618)

---

*Built as a hands-on AWS project to explore Infrastructure as Code, cloud networking, secure object storage and event-driven serverless integrations.*
