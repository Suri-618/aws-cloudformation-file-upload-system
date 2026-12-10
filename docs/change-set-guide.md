# AWS CloudFormation Change Set Guide

## What Is a Change Set?

A CloudFormation change set lets you preview the changes that will be applied to an existing stack before executing an update.

It helps you understand how an update may affect existing AWS resources.

## Project Upgrade: Version 1 to Version 2

This project uses two CloudFormation templates:

- Version 1: `templates/file-upload-v1.yaml`
- Version 2: `templates/file-upload-v2.yaml`

### Version 1

The initial architecture uses:

- Amazon EC2 for the Flask application.
- Amazon S3 for file storage.
- Amazon SNS for email notifications.

S3 sends object-created notifications directly to SNS.

### Version 2

The updated architecture introduces:

- AWS Lambda notification formatter.
- Lambda execution role.
- Permission for S3 to invoke Lambda.
- Permission for Lambda to publish to SNS.

The updated notification flow is:

`Amazon S3 → AWS Lambda → Amazon SNS → Email`

## Steps to Create a Change Set

1. Open AWS CloudFormation.
2. Select the existing project stack.
3. Choose Update.
4. Upload the version 2 template.
5. Keep the required parameter values consistent with the existing stack.
6. Choose Create change set.
7. Provide a meaningful change set name.
8. Review the proposed resource changes.

## Review Before Execution

Before executing a change set, examine:

- Resources being added.
- Resources being modified.
- Resources being replaced.
- Resources being removed.
- Any changes that could affect existing data or availability.

Pay special attention to resource replacement and deletion.

## Execute the Change Set

1. Open the created change set.
2. Review the changes again.
3. Choose Execute change set.
4. Monitor the CloudFormation Events tab.
5. Confirm the final stack status.

## Project Result

The version 2 update was successfully applied in the AWS lab environment, and the stack reached:

`UPDATE_COMPLETE`

End-to-end file upload and email notification verification should be documented separately after testing.

## Best Practices

- Review every change set before execution.
- Avoid unnecessary resource replacement.
- Keep parameter values consistent during updates.
- Never publish sensitive parameter values.
- Check stack events if an update fails.
- Use CloudFormation drift detection to identify differences between the template and deployed resources.

