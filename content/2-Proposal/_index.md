---
title: "Proposal"
date: 2026-09-28
weight: 2
chapter: false
pre: " <b> 2. </b> "
---
# SecureLearn: Digital Content Protection System for Educational Platforms — AWS Well-Architected Standards
## Digital Content Protection System for Educational Platforms — AWS Well-Architected Standards

### 1. Executive Summary
SecureLearn is a low-cost video content protection solution for small and medium-sized training centers (SMEs) that runs entirely on AWS.
* A Spring Boot backend on Amazon ECS Fargate handles authentication (Amazon Cognito), authorization, video processing and business logic.
* The ReactJS frontend is delivered through Amazon S3 + Amazon CloudFront and protected by AWS WAF.
* Instructors upload videos to private Amazon S3 using presigned URLs. The Spring Boot backend on ECS Fargate uses FFmpeg to create AES-128-encrypted HLS output; learners access playback through Cognito JWTs, a 2-hour playback token and 60-second segment URLs.
* The system combines behavioral AI (Isolation Forest on AWS Lambda) with dynamic watermarking to protect intellectual property.
* DynamoDB Streams trigger near-real-time anomaly scoring; EventBridge provides a five-minute fallback trigger, and alerts are recorded in DynamoDB and sent through SNS.

### 2. Problem Statement
### What’s the Problem?
In the era of digital education, small and medium-sized training centers (SMEs) and e-learning platforms face serious intellectual-property loss as lecture videos are downloaded, screen-recorded and redistributed without permission on social networks. Large-scale commercial DRM solutions (such as Google Widevine and Microsoft PlayReady) carry very high licensing costs and integration complexity, beyond the budget of most SMEs.

### The Solution
SecureLearn uses a serverless container architecture on AWS:
* **Video processing:** Instructors upload source videos directly to private S3 using a presigned URL. The Spring Boot backend on Amazon ECS Fargate uses FFmpeg to create AES-128-encrypted HLS output in S3, updates the lesson in RDS and deletes the source video after processing.
* **Data:** course data lives in Amazon RDS for PostgreSQL, access logs in Amazon DynamoDB, and videos in private Amazon S3.
* **Delivery:** Amazon CloudFront, AWS WAF and an Application Load Balancer deliver the frontend and API securely.
* **Core features:** JWT authentication through Amazon Cognito, 2-hour HMAC-SHA256 playback tokens, AI anomaly detection with Isolation Forest on Lambda, DynamoDB Streams and an EventBridge fallback, dynamic watermarking, and automatic alerts through Amazon SNS.

**Comparative Table of Current Issues, Business Impacts, and AWS Solutions:**
| Current Issue | Business Impact | SecureLearn Solution (AWS) |
| --- | --- | --- |
| Videos downloaded & illegally shared | Revenue loss, leakage of exclusive lecture IP | FFmpeg-generated AES-128-encrypted HLS; the decryption key is only returned to holders of a valid playback token; segments are only downloadable through 60-second S3 presigned URLs |
| Lack of proactive monitoring | Failure to detect account sharing or video crawling in real time | Playback activity is recorded in DynamoDB; DynamoDB Streams trigger near-real-time Isolation Forest scoring, with EventBridge as a five-minute fallback and SNS alerts |
| Inability to trace leaks | Unable to identify culprits when videos are screen-recorded | A dynamic watermark shows the learner ID and IP, moving continuously over the video player |
| High commercial DRM costs | SMEs cannot afford infrastructure upkeep | AWS managed services (ECS Fargate, RDS, S3, CloudFront), no server administration, no commercial DRM licensing fees; AWS Free Tier credits may help cover the initial phase |

### Benefits and Return on Investment
The solution needs no physical or virtual server administration and no commercial DRM licensing. It protects exclusive content, helps detect unauthorized account sharing, monitors anomalies automatically and supports leak tracing. Estimated infrastructure cost is about $165 USD/month running 24/7 (about $60–75 USD/month when ECS and RDS run only during working hours). FFmpeg processing uses the included ECS capacity; the optional MediaConvert exercise is separate and is not included in this estimate.

### 3. Solution Architecture
The system runs entirely on AWS, with no traditional server administration, and is organized into 4 functional layers:
1. **Media Pipeline (Upload & Processing):** Instructors request a 15-minute presigned URL from the backend and upload the raw video directly to private Amazon S3 (`videos/`, SSE-KMS at rest).
The instructor then requests processing through the backend. The Spring Boot service on ECS Fargate runs FFmpeg synchronously to create AES-128-encrypted HLS output, including `segment_XXX.ts`, `content.key` and `master.m3u8`, in the `hls/` prefix.
After processing, the backend updates the lesson in RDS PostgreSQL and deletes the raw source video. Long processing requests may exceed CloudFront's 60-second response timeout.
2. **Delivery & Access Control:** Learners sign in through Amazon Cognito and receive a JWT.
The backend validates the JWT, issues an HMAC-SHA256 playback token (2-hour lifetime) and rewrites the manifest so both the key and the segments must go through the backend.
The AES-128 key is only returned to the token holder. Each segment is redirected (302) to a 60-second S3 presigned URL.
The ReactJS frontend is served from S3 through CloudFront; /api/* goes through CloudFront → ALB → ECS.
3. **Security & Key Management:** AWS WAF filters requests at CloudFront: managed rules, rate limiting and an IP allow-list for admin APIs.
AWS KMS and AWS Secrets Manager protect the database password, the Cognito client secret and the token-signing key.
The backend uses an IAM role instead of access keys. Security groups only allow the CloudFront → ALB → ECS → RDS chain.
AWS CloudTrail records audit logs.
4. **AI & Tracing:** The Isolation Forest model is stored in Amazon S3. DynamoDB Streams on `AccessLog` trigger the anomaly-detection Lambda for near-real-time scoring; EventBridge provides a five-minute fallback trigger. Results are recorded in DynamoDB `AnomalyAlert` and notifications are sent through Amazon SNS. CloudWatch Logs capture processing diagnostics, while the JavaScript watermark displays the learner's user ID and IP.

The optional AWS Elemental MediaConvert workshop exercise is a separate test flow. It writes to `mediaconvert-output/` and is not used by the active FFmpeg upload and playback pipeline.

**Data Flow Diagrams:**
- Upload flow: Instructor → React frontend on CloudFront → ALB → ECS (issue 15-minute presigned URL) → Browser PUTs the source video to S3 `videos/` → backend `/upload/process` runs FFmpeg → encrypted HLS and key stored in S3 `hls/` → backend updates the lesson in RDS and deletes the source video.
- Playback flow: Learner → Cognito JWT → CloudFront → ALB → ECS (validate JWT, issue 2-hour playback token, write `AccessLog` to DynamoDB) → Manifest and AES-128 key → Segments downloaded from S3 via 60-second presigned URLs → HLS player → Dynamic watermark showing user ID and IP.
- AI branch: DynamoDB `AccessLog` Streams → Lambda Anomaly Detection → Isolation Forest → DynamoDB `AnomalyAlert` and SNS email to administrators. EventBridge Scheduler invokes the same Lambda every five minutes as a fallback.

**General diagram:**
![](../images/2-Proposal/general.png)

### AWS Services Used
- **AWS Lambda & AWS EventBridge:** Score playback activity with the Isolation Forest model; DynamoDB Streams are the primary trigger and EventBridge invokes the Lambda every five minutes as a fallback.
- **Amazon DynamoDB:** On-demand storage for `AccessLog` and `AnomalyAlert` data.
- **Amazon CloudWatch & AWS CloudTrail:** Centralize audit trails and application logs.
- **AWS KMS & AWS Secrets Manager:** Secure cryptographic keys and API tokens.
- **Amazon SNS:** Broadcasts automated email alerts to administrators upon detecting anomalies.
- **Amazon ECS Fargate, Amazon ECR & Application Load Balancer:** Run the Spring Boot backend (API, Cognito JWT validation, playback tokens and FFmpeg video processing) as a container without server administration.
- **Amazon RDS for PostgreSQL:** Stores course, chapter and lesson data.
- **Amazon S3:** Stores raw videos, encrypted HLS, the static frontend and the AI model.
- **AWS Elemental MediaConvert:** Optional standalone workshop exercise only; it is not part of the active FFmpeg pipeline and its charges are excluded from the estimate.
- **Amazon CloudFront, AWS WAF, Amazon Route 53 & AWS Certificate Manager:** Deliver the frontend/API over HTTPS, protect the edge and manage the domain.
### Evaluation Against 6 AWS Well-Architected Pillars
| Pillar | Implementation Design | AWS Services Used |
| --- | --- | --- |
| **Security** | Least-privilege IAM roles, no static access keys; encryption at rest (SSE-KMS) & in transit (TLS); AES-128 encrypted HLS content; secrets in Secrets Manager; edge protection with AWS WAF; security-group chain allowing only CloudFront → ALB → ECS → RDS; Cognito group authorization in Spring Security. |AWS IAM, KMS, Secrets Manager, WAF, Cognito, VPC |
| **Reliability** | ALB across 2 AZs with health checks; ECS restarts failed tasks; RDS automated backups for 7 days; S3 durability of 11 nines (99.999999999%). RDS can be upgraded to Multi-AZ and ECS to 2 tasks in production. | Amazon ECS, ALB, RDS, S3 |
| **Operational Excellence** | Centralized logs with CloudWatch Logs and CloudTrail; automatic anomaly alerts through Amazon SNS; backend packaged as a Docker image in ECR and redeployed with a single ECS service update. | Amazon CloudWatch, AWS CloudTrail, SNS, ECR |
| **Performance Efficiency** | Frontend cached at CloudFront edge locations; FFmpeg runs in ECS Fargate with configured CPU, memory and ephemeral storage; video segments download directly from S3 without passing through the backend; DynamoDB on-demand scales automatically. | Amazon CloudFront, ECS Fargate, S3, DynamoDB |
| **Cost Optimization** | Pay-as-you-go; no commercial DRM licensing; FFmpeg runs within the ECS capacity already included in the estimate; no NAT Gateway; AWS Free Tier credits and eligible free-tier services; ECS/RDS can be stopped outside working hours. Optional MediaConvert exercise charges are excluded. | AWS Free Tier, ECS Fargate, Lambda, DynamoDB, EventBridge |
| **Sustainability** | Shared AWS managed infrastructure; Fargate provisions the configured CPU/RAM; the AI Lambda runs on AccessLog stream events with a five-minute fallback; lifecycle rules delete leftover raw videos. | AWS Fargate, Lambda, S3 Lifecycle |

### 4. Technical Implementation
**Implementation Scope:**
- **In-Scope:** Protection of AES-128 encrypted HLS video, JWT authentication through Cognito, 2-hour playback tokens validated by the backend, segment delivery from private S3 via 60-second presigned URLs, access logging to DynamoDB, near-real-time AI scoring triggered by DynamoDB Streams with an EventBridge fallback, SNS alerts, and dynamic watermarking.
- **Out-of-Scope:** Protection of PDF/Word documents, hardware DRM (HDCP) or commercial DRM (Widevine/PlayReady/FairPlay) integration, real-time livestream processing.

**Implementation Phases:**
- **Week 1-3:** Study Cognito, ECS Fargate, RDS, S3, KMS; design the AWS architecture; set up accounts, the VPC and the dev environment (Spring Boot, React, Docker).
- **Week 4-6:** Create the S3 bucket and presigned-URL upload flow; implement the backend's FFmpeg HLS processing with AES-128 encryption; build a basic React player with hls.js.
- **Week 7-8:** Build the playback-token API, manifest rewriting, key delivery and segment redirects; integrate Cognito (sign-up, OTP, sign-in, groups); package with Docker and deploy to ECS Fargate + ALB + RDS; configure CloudFront and AWS WAF.
- **Week 9-10:** Test the token lifecycle; write `AccessLog` to DynamoDB; train the Isolation Forest model and store it in S3 (`models/`); configure DynamoDB Streams as the primary Lambda trigger and EventBridge as a five-minute fallback; record alerts in `AnomalyAlert`, integrate CloudWatch and SNS, and develop the dynamic watermark.
- **Week 11:** Integrate the dynamic watermark and device fingerprint into the video player; build the leak-tracing tool; internal security testing (pen-test, API authorization checks); cost optimization and AWS Budgets review.
- **Week 12:** Fix bugs, refine UI/UX, record demo video (5-7 mins), write technical blog, finalize workshop lab guide.

### 5. Timeline & Milestones
- **Week 1-3:** Architecture design, account setup, and theoretical research.
- **Week 4-6:** S3 upload flow and FFmpeg-based HLS processing.
- **Week 7-8:** Access control, JWT authentication, and secure playback integration.
- **Week 9-10:** AI anomaly detection integration and token lifecycle testing.
- **Week 11:** Dynamic watermarking integration and security penetration testing.
- **Week 12:** Bug fixing, demo recording, documentation, and final presentation.

### 6. Budget Estimation
Estimated total infrastructure cost is about ~$165 USD/month running 24/7 in the Singapore region (scenario: 100 hours of stored video + 100 hours watched/month). Running ECS and RDS only during working hours (~8 hours/day) brings it down to about ~$60–75 USD/month.
*Note: Actual costs vary based on usage, region, pricing plans, and AWS Free Tier eligibility.*

**Infrastructure Cost Breakdown:**
- **Amazon ECS Fargate:** ~$93 (1 task 2 vCPU / 4 GB + 50 GB ephemeral storage)
- **Application Load Balancer:** ~$23 (1 ALB, low traffic)
- **Amazon RDS for PostgreSQL:** ~$21 (db.t4g.micro Single-AZ + 20 GB gp3)
- **Amazon Cognito:** $0.00 (User Pool authentication)
- **AWS WAF:** ~$12 (1 Web ACL + 7 rules)
- **AWS Route 53:** ~$0.50 (1 hosted zone, domain registration not included)
- **Amazon S3:** ~$2 (~70 GB of HLS + frontend + model)
- **AWS Secrets Manager:** ~$0.40 (API tokens and credentials)
- **Amazon CloudFront:** $0.00 (estimated within the stated usage assumptions)
- **AWS KMS:** ~$1.15 (Customer Managed Key for secrets encryption)
- **AWS Lambda:** $0.00 (Covered by Free Tier for 50k invocations)
- **Amazon DynamoDB:** $0.00 (On-Demand Free Tier)
- **Amazon CloudWatch & ECR:** ~$0.75 (Audit logs and alarms)
- **AWS EventBridge:** $0.00 (Five-minute fallback trigger for anomaly detection)

*The estimate covers the active FFmpeg-on-ECS pipeline. The optional MediaConvert exercise incurs separate, usage-based charges and is not included.*

**Resource Clean-up Plan:**
- *AWS:* Delete the remaining resources (CloudFront, WAF, S3, ECR, Lambda, DynamoDB, SNS, EventBridge, Cognito, KMS, Secrets Manager, VPC, CloudWatch Log Groups and Route 53 records).
- *Priority:* Delete the ECS service/cluster, the ALB and RDS right after recording the demo, since they are billed hourly.

### 7. Risk Assessment
**Risk Matrix & Mitigation Strategies:**
- **Long video processing exceeding timeouts (Medium impact, medium probability):** The `/upload/process` API runs FFmpeg synchronously while CloudFront waits at most 60 seconds. Demo with short videos; a future improvement is background processing (return `202` and poll the status).
- **AWS lacks full native DRM (High impact, low probability):** Clearly define scope around secure video access, anti-sharing, and traceability. Use Cognito JWT authorization, the documented 2-hour playback token, 60-second S3 presigned segment URLs and watermarks. The MVP does not equal Widevine/PlayReady/FairPlay.
- **Playback token leakage or incorrect expiration (Medium impact, medium probability):** Validate token ownership and expiration, keep the documented 2-hour playback-token and 60-second segment-URL lifetimes consistent, and combine access controls with AI anomaly detection.
- **AI model false-positive predictions (Medium impact, medium probability):** Start with Isolation Forest, tune contamination thresholds properly, and log false-positives for periodic retraining.
- **Short internship duration (6 weeks) (High impact, low probability):** Prioritize MVP first: Upload → Process → Authorization → Secure Playback, then integrate AI and watermarks.
- **Cost overruns (Medium impact, low probability):** Setup strict budget alerts on AWS.

### 8. Expected Outcomes
**Technical Improvements:** Build an automated secure media pipeline (AES-128 HLS transcoding + encryption), apply a serverless container architecture on AWS and integrate automatic AI anomaly detection. 
**Long-Term Value:** Provide a cost-effective, highly scalable digital content protection framework that helps SME education platforms comprehensively protect their intellectual property.