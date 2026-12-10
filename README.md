# AWS CloudFormation – Cloud File Upload & Notification System

An Infrastructure-as-Code project that provisions an AWS-based file upload application using **AWS CloudFormation**. Users can upload files through a Flask web application hosted on Amazon EC2, with files stored securely in Amazon S3 and upload notifications delivered through Amazon SNS.

## Project Overview

This project demonstrates how to automate AWS infrastructure provisioning, manage infrastructure updates through CloudFormation templates, and integrate AWS services into a cloud-based application.

The infrastructure is defined in two CloudFormation templates:

- **v1:** Direct S3 event notifications to an SNS topic.
- **v2:** Uses AWS Lambda to format S3 object-created events before publishing notifications to SNS.

## Architecture

```text
                 User
                   |
                   v
            Flask Web Application
                (Amazon EC2)
                   |
                   v
             Amazon S3 Bucket
              (Private Storage)
                   |
             Object Created Event
                   |
                   v
            AWS Lambda Function
           (v2 Notification Formatter)
                   |
                   v
              Amazon SNS
                   |
                   v
             Email Notification
```

In v1, S3 sends object-created notifications directly to SNS. In v2, Lambda processes the event and publishes a formatted notification to SNS.

## AWS Services Used

| Service | Purpose |
|---|---|
| AWS CloudFormation | Infrastructure provisioning and updates |
| Amazon EC2 | Hosts the Flask application |
| Amazon VPC | Provides network isolation |
| Amazon S3 | Stores uploaded files |
| Amazon SNS | Sends email notifications |
| AWS Lambda | Formats upload event notifications in v2 |
| AWS IAM | Manages service permissions |
| Amazon CloudWatch | Supports Lambda execution logging |

## Application Features

- Web-based file upload interface.
- Supports TXT, PDF, PNG and JPG/JPEG files.
- Maximum upload size of 5 MiB.
- Stores uploaded objects under the `uploads/` prefix in S3.
- S3 server-side encryption using AES-256.
- S3 public-access blocking and bucket ownership controls.
- IAM-based EC2 access to upload objects.
- SNS email subscription for upload notifications.
- Lambda-based notification formatting in v2.

## Infrastructure Management

The project demonstrates:

1. Creating a CloudFormation stack using the initial template.
2. Preparing and applying a CloudFormation change set.
3. Updating infrastructure configuration and resource tags.
4. Enabling S3 bucket versioning through template parameters.
5. Integrating Lambda into the S3 notification workflow.
6. Managing infrastructure changes through versioned YAML templates.

## Repository Structure

```text
aws-cloudformation-file-upload-system/
├── templates/
│   ├── file-upload-v1.yaml
│   └── file-upload-v2.yaml
├── docs/
├── screenshots/
├── README.md
├── .gitignore
└── LICENSE
```

## Deployment

**Prerequisites**

- An AWS account with permission to create the required resources.
- AWS Management Console or AWS CLI.
- An email address that you can use to confirm the SNS subscription.

**Deployment region:** `us-east-1` (US East – N. Virginia)

1. Open the AWS CloudFormation console.
2. Create a stack using `templates/file-upload-v1.yaml`.
3. Provide the required parameters, including a globally unique S3 bucket name and your email address.
4. Restrict HTTP access to your own public IPv4 address using the `AllowedHttpCIDR` parameter with `/32`.
5. Deploy the stack and wait for creation to complete.
6. Confirm the SNS email subscription.
7. Use the CloudFormation change-set workflow to update the stack with `templates/file-upload-v2.yaml`.

Review the template parameters before deployment. AWS resources may incur charges.

## Security Considerations

- S3 public access is blocked.
- S3 objects use server-side encryption.
- EC2 uses an IAM instance profile instead of hardcoded AWS credentials.
- The application has permission to upload objects only to the designated S3 prefix.
- HTTP ingress is restricted to the configured IPv4 address.
- Use test files only; the application does not provide malware scanning.

**Important:** This lab uses HTTP rather than HTTPS. Do not use it to upload sensitive or confidential files.

## Project Status

- [x] Initial CloudFormation stack created successfully.
- [x] Change-set update applied successfully.
- [x] Lambda notification formatter included in v2.
- [ ] End-to-end upload and email notification verification.
- [ ] CloudFormation drift detection exercise.
- [ ] Additional architecture and deployment screenshots.

## Learning Outcomes

- Infrastructure as Code using AWS CloudFormation.
- AWS networking fundamentals.
- EC2 application deployment.
- S3 storage and event notifications.
- SNS email notifications.
- AWS Lambda integration.
- IAM roles and least-privilege permissions.
- CloudFormation change sets and infrastructure lifecycle management.

## Author

**Surendra Kumar Battagani**

GitHub: [Suri-618](https://github.com/Suri-618)

---

*Built as a hands-on AWS CloudFormation project to explore cloud infrastructure automation and serverless event-driven integrations.*
## Documentation

Detailed project documentation:

- [System Architecture](docs/architecture.md)
- [AWS Deployment Guide](docs/deployment-guide.md)
- [CloudFormation Change Set Guide](docs/change-set-guide.md)

## Screenshots

AWS console screenshots will be added here after the deployment evidence is captured.

