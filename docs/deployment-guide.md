# AWS Deployment Guide

## Prerequisites

Before deployment, make sure you have:

- An AWS account.
- Access to AWS CloudFormation, EC2, S3, SNS and IAM.
- An email address for SNS notifications.
- An IPv4 address or CIDR range permitted to access the application.
- The AWS CloudFormation template files from this repository.

## Deployment Region

The original lab deployment used:

`us-east-1` (US East – N. Virginia)

You can select another region only after checking that the required resources and AMI parameter are supported there.

## Step 1: Prepare the Template

Choose the version you want to deploy:

- Version 1: `templates/file-upload-v1.yaml`
- Version 2: `templates/file-upload-v2.yaml`

Review the template parameters before deployment.

## Step 2: Open CloudFormation

1. Sign in to the AWS Management Console.
2. Open AWS CloudFormation.
3. Select the deployment region.
4. Choose Create stack.
5. Select With new resources (standard).
6. Upload the selected YAML template.

## Step 3: Configure Parameters

Provide the required parameter values in the CloudFormation console.

Examples of parameters include:

- EC2 instance type.
- S3 bucket name.
- Notification email address.
- Allowed HTTP CIDR.
- VPC and subnet configuration.
- Environment and resource tags.

Use your own values. Do not publish personal email addresses, account IDs, credentials, or sensitive network information.

## Step 4: Create the Stack

1. Review the configured parameters.
2. Check the required IAM capabilities.
3. Acknowledge the IAM resource creation capability if requested.
4. Submit the stack.
5. Monitor the Events tab until the stack reaches CREATE_COMPLETE.

## Step 5: Update Using Version 2

If version 1 is already deployed:

1. Open the existing CloudFormation stack.
2. Choose Update.
3. Upload `templates/file-upload-v2.yaml`.
4. Review the parameter values.
5. Create and review a change set.
6. Execute the change set.
7. Monitor the stack until UPDATE_COMPLETE.

Version 2 introduces a Lambda function to format S3 event notifications before publishing them to SNS.

## Step 6: Verify the Deployment

Check the following:

- CloudFormation stack status.
- EC2 instance status.
- S3 bucket configuration.
- Lambda function configuration in version 2.
- SNS topic and email subscription confirmation.
- Application accessibility.
- File upload and email notification behavior.

Do not consider the end-to-end workflow verified until you have successfully tested an upload and received the expected email notification.

## Cleanup

When you no longer need the lab environment:

1. Review the resources created by the stack.
2. Back up any files you need.
3. Empty the S3 bucket if required.
4. Delete the CloudFormation stack.
5. Confirm that the stack and its resources have been removed.

Check for retained resources and any resources that require manual cleanup to avoid unexpected AWS charges.

## Important Security Notes

This is a learning project, not a production-ready deployment.

- The application currently uses HTTP rather than HTTPS.
- Malware scanning is not implemented.
- Keep the S3 bucket private.
- Restrict inbound network access.
- Never commit AWS credentials or sensitive deployment parameter values.

