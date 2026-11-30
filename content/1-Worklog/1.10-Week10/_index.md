---
title: "Week 10 Worklog"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Stabilize the anomaly-detection pipeline by fixing data-handling bugs and tuning the model threshold.
* Develop the dynamic watermark and device fingerprint to support leak tracing.
* Improve observability with CloudWatch and CloudTrail, and test the full playback token lifecycle.

### Period

**16/11/2026 – 22/11/2026** · Team **Rito3077** · Project **SecureLearn**

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | Debugged the Lambda pipeline: converted floats to `Decimal` for DynamoDB writes, sorted access logs by timestamp before building feature windows, and handled empty or partial batches from the stream. | 16/11/2026 | 16/11/2026 | [Boto3 DynamoDB types](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/customizations/dynamodb.html) and SecureLearn debugging notes |
| Tue | Tuned the Isolation Forest contamination threshold with replayed sessions, reduced false positives, and started logging flagged cases for later retraining. | 17/11/2026 | 17/11/2026 | [scikit-learn outlier detection](https://scikit-learn.org/stable/modules/outlier_detection.html) |
| Wed | Built a JavaScript dynamic watermark that overlays the learner's user ID and IP on the video and moves its position over time so it is hard to crop out. | 18/11/2026 | 18/11/2026 | SecureLearn frontend notes |
| Thu | Added a device fingerprint to playback requests, created CloudWatch log groups, metric filters, and alarms for the backend and Lambda, and reviewed CloudTrail events for sensitive API calls. | 19/11/2026 | 19/11/2026 | [CloudWatch metric filters](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringLogData.html) and [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) |
| Fri | Tested the token lifecycle end to end: valid playback, expired tokens, reused tokens on another device, expired segment URLs, and the resulting anomaly alerts. | 20/11/2026 | 20/11/2026 | SecureLearn test cases |

### Week 10 Achievements:

* Made the anomaly-detection Lambda reliable with correct data types, ordering, and batch handling.
* Reduced false positives by tuning the model threshold and recording flagged cases.
* Delivered a moving dynamic watermark and device fingerprinting for leak tracing.
* Verified token expiry and misuse scenarios end to end with CloudWatch monitoring in place.
