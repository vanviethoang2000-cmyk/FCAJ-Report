---
title: "Week 8 Worklog"
date: 2026-11-02
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Finalize SecureLearn's four-layer AWS architecture: media pipeline, delivery and access control, security, and AI tracing.
* Build the video upload and processing flow: presigned upload to S3 and FFmpeg HLS encryption on the Spring Boot backend.
* Implement protected playback with Cognito sign-in, playback tokens, and a React HLS player.

### Period

**02/11/2026 – 08/11/2026** · Team **Rito3077** · Project **SecureLearn**

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | Drew the SecureLearn architecture diagram and documented the upload, playback, and AI data flows across CloudFront, WAF, S3, ALB, ECS Fargate, RDS, Cognito, DynamoDB, Lambda, EventBridge, SNS, KMS, and Secrets Manager. | 02/11/2026 | 02/11/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) and SecureLearn architecture diagram |
| Tue | Implemented the upload API that issues a 15-minute S3 presigned URL so instructors upload raw videos directly to the private `videos/` prefix with SSE-KMS encryption. | 03/11/2026 | 03/11/2026 | [Uploading objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html) |
| Wed | Added FFmpeg processing to the Spring Boot backend to convert uploaded videos into AES-128 encrypted HLS (`master.m3u8`, segments, and `content.key`) in the `hls/` prefix, then update the lesson in RDS. | 04/11/2026 | 04/11/2026 | [FFmpeg HLS muxer](https://ffmpeg.org/ffmpeg-formats.html#hls-2) and SecureLearn backend notes |
| Thu | Built the playback API: validate the Cognito JWT, issue a 2-hour HMAC-SHA256 playback token, rewrite the manifest, return the key only to token holders, and redirect each segment to a 60-second presigned URL. | 05/11/2026 | 05/11/2026 | [Verifying Cognito JWTs](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html) and SecureLearn API design |
| Fri | Integrated Cognito sign-up, OTP verification, sign-in, and user groups into the React app, and built a basic player with hls.js that plays the protected stream. | 06/11/2026 | 06/11/2026 | [Amazon Cognito user pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html) and [hls.js](https://github.com/video-dev/hls.js) |

### Week 8 Achievements:

* Completed the SecureLearn architecture and data-flow documentation for all four layers.
* Delivered the upload and FFmpeg processing flow that stores AES-128 encrypted HLS in private S3.
* Implemented token-based playback so keys and segments are only served to signed-in learners with a valid token.
* Connected Cognito authentication and a working hls.js player in the React frontend.
