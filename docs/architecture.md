# System Architecture

## Project Overview

This project uses AWS CloudFormation to provision a cloud-based file upload and notification system.

The application allows users to upload files through a Flask web application hosted on Amazon EC2. Uploaded files are stored in a private Amazon S3 bucket, and Amazon SNS handles email notifications.

## Architecture Components

| AWS Service | Responsibility |
|---|---|
| Amazon VPC | Provides network isolation |
| Public Subnet | Hosts the EC2 instance |
| Internet Gateway | Enables internet connectivity |
| Amazon EC2 | Runs the Flask application |
| AWS IAM | Controls application permissions |
| Amazon S3 | Stores uploaded files privately |
| Amazon SNS | Sends email notifications |
| AWS Lambda | Formats notifications in version 2 |
| AWS CloudFormation | Provisions infrastructure as code |

## Version 1: Direct S3-to-SNS Notification

```mermaid
flowchart TD
    A[User] --> B[Flask Web Application]
    B --> C[Amazon EC2]
    C --> D[Private Amazon S3 Bucket]
    D -->|Object Created Event| E[Amazon SNS]
    E --> F[Email Notification]
```

In version 1, S3 sends object-created event notifications directly to SNS.

## Version 2: Lambda-Based Notification

```mermaid
flowchart TD
    A[User] --> B[Flask Web Application]
    B --> C[Amazon EC2]
    C --> D[Private Amazon S3 Bucket]
    D -->|Object Created Event| E[AWS Lambda]
    E -->|Formatted Message| F[Amazon SNS]
    F --> G[Email Notification]
```

In version 2, Lambda processes the S3 event and formats the notification before publishing it to SNS.

## Security Considerations

- S3 Block Public Access is enabled.
- S3 server-side encryption uses AES-256.
- S3 bucket ownership is configured with bucket-owner-enforced settings.
- EC2 uses an IAM instance profile for AWS access.
- HTTP access is restricted through a configurable CIDR parameter.
- The application does not currently provide HTTPS or malware scanning.

## Infrastructure Deployment

Both versions are defined using AWS CloudFormation templates:

- `templates/file-upload-v1.yaml`
- `templates/file-upload-v2.yaml`

Version 1 creates the initial infrastructure. Version 2 introduces Lambda-based notification formatting.

