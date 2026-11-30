---
title: "Week 6 Worklog"
date: 2026-10-19
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Prepare private S3 storage for SecureLearn's raw videos, HLS output, and AI model.
* Protect keys and secrets with AWS KMS and AWS Secrets Manager.
* Compare RDS and DynamoDB for SecureLearn's data, and compare ways to produce encrypted HLS video (FFmpeg and Elemental MediaConvert).

### Period

**19/10/2026 – 25/10/2026** · Team **Rito3077** · Project **SecureLearn**

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | Set up a private bucket with separate `videos/`, `hls/`, and `models/` prefixes, turned on versioning, added a rule to expire raw uploads, and generated short-lived presigned links for upload and download. | 19/10/2026 | 19/10/2026 | [S3 pre-signed URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html), [Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html), and [S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |
| Tue | Created a customer managed KMS key with a key policy, enabled SSE-KMS on S3, stored database credentials in Secrets Manager encrypted with the key, and reviewed key usage in CloudTrail. | 20/10/2026 | 20/10/2026 | [Key Management with AWS KMS](https://000033.awsfcaj.com) and [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) |
| Wed | Launched a PostgreSQL database for users and lessons in private subnets, tried a Multi-AZ failover, and restored the data from an automated snapshot. | 21/10/2026 | 21/10/2026 | [Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html), [automated backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html), and [read replica promotion](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.Promote.html) |
| Thu | Designed DynamoDB tables with partition and sort keys, compared on-demand and provisioned capacity (RCU/WCU), reviewed GSIs, and benchmarked CRUD operations against RDS with a boto3 script. | 22/10/2026 | 22/10/2026 | [Advanced Architecture with Amazon DynamoDB](https://000039.awsfcaj.com), [capacity modes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/capacity-mode.html), and [Boto3 DynamoDB](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/dynamodb.html) |
| Fri | Tested an Elemental MediaConvert job that outputs AES-128 encrypted HLS from an MP4 in S3, then compared it with running FFmpeg inside the backend container on cost and control, and chose FFmpeg for SecureLearn. | 23/10/2026 | 23/10/2026 | [AWS Elemental MediaConvert](https://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html) and [FFmpeg HLS muxer](https://ffmpeg.org/ffmpeg-formats.html#hls-2) |

### Week 6 Achievements:

* Organized private S3 storage by content type with versioning, expiry rules, and presigned access.
* Managed encryption keys with KMS and stored credentials securely in Secrets Manager.
* Decided to keep relational data in PostgreSQL and high-volume playback logs in DynamoDB.
* Compared MediaConvert and FFmpeg for encrypted HLS and chose FFmpeg on ECS for SecureLearn's protected streaming.
