# AWS Lambda S3 Large File Upload Notification

This repository contains an AWS Lambda function written in Python. Amazon S3 invokes the function when an object is uploaded. The function checks whether the object exceeds 10 GB and, if it does, publishes a notification to Amazon SNS.

## Repository contents

| File | Description |
| --- | --- |
| [`Lambda Function (Python)`](Lambda%20Function%20%28Python%29) | Python source for the Lambda handler |
| `README.md` | Project documentation |
| `.gitignore` | Standard Python ignore rules |

## Overview

When a new object is uploaded to an S3 bucket, S3 can send an `ObjectCreated` event to this Lambda function. The handler reads the bucket name and object key from the event, calls `head_object` to get the object size, and compares that size with 10 GB (`10 * 1024 * 1024 * 1024` bytes). Objects larger than 10 GB trigger an SNS notification. Smaller objects are logged and do not generate a notification.

### Features

- Triggers on S3 `ObjectCreated` events (file uploads)
- Checks the size of the uploaded object
- Sends an SNS notification if the file size is greater than 10 GB

## Prerequisites

Before deploying the Lambda function, ensure you have:

- **AWS account** with IAM permissions to configure Lambda, S3 event notifications, SNS, and the execution role
- **S3 bucket** where files will be uploaded
- **SNS topic** for operator notifications (for example, email)
- **IAM role** that allows the Lambda function to call `s3:HeadObject` on the bucket objects and `sns:Publish` on the topic

## AWS services used

- **AWS Lambda**: Runs the Python handler when S3 delivers an upload event
- **Amazon S3**: Stores uploaded objects and emits the trigger event
- **Amazon SNS**: Delivers the large-file notification

## Configuration

Set the Lambda environment variable `SNS_TOPIC_ARN` to the ARN of the SNS topic that should receive alerts. The handler reads this value when the module loads.

The size threshold is 10 GB, defined in the handler as `10 * 1024 * 1024 * 1024` bytes.

## Lambda function code

The source lives in [`Lambda Function (Python)`](Lambda%20Function%20%28Python%29). It is Python 3.x and uses the AWS SDK for Python (`boto3`).

```python
import json
import boto3
import os

# Initialize AWS clients
s3_client = boto3.client('s3')
sns_client = boto3.client('sns')

# SNS topic ARN (to notify the operator)
SNS_TOPIC_ARN = os.environ['SNS_TOPIC_ARN']  # You can set this in Lambda environment variables

def lambda_handler(event, context):
    # Extract bucket name and object key from the event
    bucket_name = event['Records'][0]['s3']['bucket']['name']
    object_key = event['Records'][0]['s3']['object']['key']

    try:
        # Fetch object metadata to get the size of the uploaded file
        response = s3_client.head_object(Bucket=bucket_name, Key=object_key)
        object_size = response['ContentLength']  # Size in bytes

        # Check if the file size is greater than 10GB (10GB = 10 * 1024 * 1024 * 1024 bytes)
        if object_size > 10 * 1024 * 1024 * 1024:
            # Send SNS notification if the object is larger than 10GB
            message = f"Warning: An object with size {object_size / (1024 ** 3):.2f} GB was uploaded to S3 bucket '{bucket_name}'. Object Key: {object_key}"
            sns_client.publish(
                TopicArn=SNS_TOPIC_ARN,
                Message=message,
                Subject='Large File Upload Notification'
            )
            print(f"Notification sent for large file upload: {object_key}, size: {object_size / (1024 ** 3):.2f} GB")
        else:
            print(f"Object '{object_key}' is within size limits: {object_size / (1024 ** 3):.2f} GB")
    
    except Exception as e:
        print(f"Error occurred: {str(e)}")
        raise e
```
