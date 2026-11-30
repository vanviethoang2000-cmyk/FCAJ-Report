---
title: "Week 9 Worklog"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Deploy the SecureLearn backend to ECS Fargate behind an ALB with RDS, and put CloudFront and AWS WAF in front of the system.
* Record playback activity in DynamoDB and define the behavioral features used for anomaly detection.
* Train the Isolation Forest model and connect the anomaly-detection Lambda with DynamoDB Streams, EventBridge, and SNS.

### Period

**09/11/2026 – 15/11/2026** · Team **Rito3077** · Project **SecureLearn**

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | Containerized the Spring Boot backend, pushed the image to ECR, and deployed it on ECS Fargate behind an ALB connected to RDS PostgreSQL; loaded the DB password and token-signing key from Secrets Manager. | 09/11/2026 | 09/11/2026 | [Amazon ECS on Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html) and [Secrets Manager with ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/specifying-sensitive-data-secrets.html) |
| Tue | Served the React build from S3 through CloudFront, routed `/api/*` to the ALB, attached a WAF web ACL with managed rules, rate limiting, and an IP allow-list for admin APIs, and locked security groups to the CloudFront → ALB → ECS → RDS chain. | 10/11/2026 | 10/11/2026 | [CloudFront origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html) and [AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html) |
| Wed | Wrote an `AccessLog` record to DynamoDB on every playback request and defined behavioral features such as request count, download interval, sequential ratio, error rate, and unique IP, device, and video counts. | 11/11/2026 | 11/11/2026 | [DynamoDB core components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) and SecureLearn telemetry notes |
| Thu | Trained an Isolation Forest model on normal and simulated scraping or account-sharing sessions, evaluated the results, and stored the model in the S3 `models/` prefix. | 12/11/2026 | 12/11/2026 | [scikit-learn IsolationForest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.IsolationForest.html) |
| Fri | Built the anomaly-detection Lambda with DynamoDB Streams on `AccessLog` as the main trigger and an EventBridge schedule every five minutes as a fallback; saved results to `AnomalyAlert` and sent SNS email alerts to administrators. | 13/11/2026 | 13/11/2026 | [Lambda with DynamoDB Streams](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html), [EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html), and [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) |

### Week 9 Achievements:

* Deployed the backend on ECS Fargate with RDS and served the full system through CloudFront protected by WAF.
* Captured playback activity in DynamoDB and turned it into behavioral features for the AI model.
* Trained and stored the Isolation Forest model, and connected near-real-time scoring with a scheduled fallback.
* Sent automatic SNS alerts to administrators when suspicious behavior is detected.
