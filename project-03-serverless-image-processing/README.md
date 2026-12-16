
# Serverless Image Processing (S3 and Lambda)

This project demonstrates an event-driven image-upload workflow using Amazon S3 and AWS Lambda. The architecture diagram shows users uploading images to a source bucket, an S3 event notification invoking Lambda, and a destination bucket intended for processed images.

## Architecture

```text
User uploads image
       |
       v
S3 source bucket -- ObjectCreated event --> Lambda
                                           |
                                           v
                                   S3 destination bucket
```

See [`Architecture image.png`](./Architecture%20image.png) for the architecture diagram. The screenshots record bucket creation, Lambda setup, event notification configuration, an upload, and Lambda execution logs.

## Folder contents

- `lambda_function.py` — starter Lambda handler that logs the incoming event and returns a success response.
- `Architecture image.png` — intended source-to-destination S3 processing flow.
- `Screenshots/` — setup and test evidence.

## Current implementation status

The current Lambda handler only prints the event and a confirmation message. It does **not** download, transform, inspect, or copy the image, and it does not write to the destination bucket. Implement the processing logic and required IAM permissions before treating this as a functional image-processing service.

## Reproducing the event flow

1. Create a private source S3 bucket and a destination bucket (or separate prefixes).
2. Create a Lambda execution role with permission to read source objects and write only the intended output location.
3. Configure an S3 `ObjectCreated` notification for the source bucket to invoke the Lambda function.
4. Upload a test image and inspect the function's CloudWatch Logs.
5. Add the desired image operation and verify the resulting object in the destination.

Use separate source and output buckets or restrict the event notification to an input prefix. Otherwise, Lambda-written output can retrigger the same notification.

## Costs and security

S3, Lambda, and CloudWatch Logs may incur charges. Keep buckets private, limit event notifications to the required object types/prefix, and avoid broad IAM permissions.
