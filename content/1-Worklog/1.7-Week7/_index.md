---
title: "Week 7 Worklog"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Learn the serverless building blocks that SecureLearn's AI and alerting branch will run on.
* Write Lambda functions in Python and practice the different ways they can be invoked.
* Secure APIs with Amazon Cognito and API Gateway, and use SNS and SQS for alerts and asynchronous processing.

### Period

**26/10/2026 – 01/11/2026** · Team **Rito3077** · Project **SecureLearn**

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | Developed Python Lambda functions that read and write objects in S3 and items in DynamoDB, triggered by S3 events and using least-privilege execution roles. | 26/10/2026 | 26/10/2026 | [Serverless - Lambda interacting with S3 and DynamoDB](https://000078.awsfcaj.com/) and [Using AWS Lambda with Amazon S3](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html) |
| Tue | Turned on a stream for a test table so every new item invokes a Lambda function, then added an EventBridge Scheduler rule that runs the same function every five minutes as a backup. | 27/10/2026 | 27/10/2026 | [Using AWS Lambda with DynamoDB](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html) and [EventBridge Scheduler](https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html) |
| Wed | Created a Cognito user pool for sign-up and sign-in, issued JWTs, and protected API Gateway endpoints with a Cognito authorizer and request validation. | 28/10/2026 | 28/10/2026 | [Serverless - Authentication with Amazon Cognito](https://000081.awsfcaj.com/) and [API request validation](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-method-request-validation.html) |
| Thu | Configured SNS topics with email subscriptions for administrator alerts and SQS queues to decouple asynchronous processing. | 29/10/2026 | 29/10/2026 | [Serverless - Processing orders with SQS and SNS](https://000083.awsfcaj.com/) and [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) |
| Fri | Integrated the event triggers, authenticated API endpoints, queues, and topics into a serverless pipeline, then monitored it with CloudWatch Logs, metrics, and X-Ray traces. | 30/10/2026 | 30/10/2026 | [Serverless - Monitoring with CloudWatch and X-Ray](https://000085.awsfcaj.com/) |

### Week 7 Achievements:

* Wrote Python Lambda functions and invoked them from S3 uploads, table changes, and timed schedules.
* Secured REST endpoints with Cognito user pools, JWT authorizers, and API Gateway request validation.
* Used SNS for administrator notifications and SQS to decouple asynchronous services.
* Monitored the serverless pipeline end to end with CloudWatch and X-Ray.
