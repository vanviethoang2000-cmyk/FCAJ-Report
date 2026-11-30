---
title: "Week 12 Worklog"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

* Fix the remaining bugs and polish SecureLearn's user interface before the final demo.
* Produce the final deliverables: demo video, technical blog, and workshop lab guide.
* Look back on the first 12 weeks and summarize what was learned before submitting the report.

### Period

**30/11/2026** · Report submission day · Team **Rito3077** · Project **SecureLearn**

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | Fixed the last bugs from security testing, refined the player and admin dashboard UI, and confirmed the full upload, playback, and alert flows on the deployed system. | 30/11/2026 | 30/11/2026 | [Week 10: testing](../1.10-week10/) and [Week 11: security review](../1.11-week11/) |
| Mon | Recorded a 5–7 minute demo video, published the technical blog, finalized the workshop lab guide, and listed resources to clean up after the program. | 30/11/2026 | 30/11/2026 | [Workshop](../../5-workshop/) and [Week 8: architecture](../1.8-week8/) |
| Mon | Reviewed all weekly worklogs and wrote a summary of the technical and teamwork lessons from the program. | 30/11/2026 | 30/11/2026 | [Week 1: AWS foundations](../1.1-week1/), [Week 4: containers](../1.4-week4/), and [Week 7: serverless](../1.7-week7/) |

### Review of Key Learning:

* **Foundations and identity:** Secured the AWS account, controlled costs with Budgets, and applied IAM users, roles, and least privilege; used IAM roles instead of access keys for workloads.
* **Networking, delivery, and edge security:** Built VPCs, ALB, and Auto Scaling, and delivered content through Route 53, CloudFront, ACM, and AWS WAF.
* **Containers and CI/CD:** Packaged the Spring Boot backend with Docker, stored images in ECR, ran them on ECS Fargate, and automated deployments from GitHub.
* **Data and protection:** Used S3 presigned URLs, RDS PostgreSQL, DynamoDB, KMS, and Secrets Manager to store and protect videos, keys, and credentials; produced AES-128 encrypted HLS with FFmpeg.
* **Serverless and AI:** Combined Lambda, DynamoDB Streams, EventBridge, and SNS with an Isolation Forest model to detect scraping and account sharing, supported by watermarking and leak tracing.
* **Teamwork and delivery:** Planned sprints, reviewed code through pull requests, ran security tests, estimated costs, and presented the solution through a proposal, demo, blog, and workshop.

### Week 12 Achievements:

* Delivered a stable SecureLearn demo covering protected upload, playback, anomaly alerts, and leak tracing.
* Completed the demo video, technical blog, and workshop guide as final deliverables.
* Summarized the AWS and teamwork skills gained in the program to carry into future cloud projects.
