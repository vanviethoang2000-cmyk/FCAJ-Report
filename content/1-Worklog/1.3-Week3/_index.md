---
title: "Week 3 Worklog"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Make applications highly available with an Application Load Balancer and EC2 Auto Scaling.
* Monitor and audit AWS resources with Amazon CloudWatch and AWS CloudTrail.
* Learn the edge layer: DNS with Route 53, content delivery with CloudFront, TLS certificates with ACM, and protection with AWS WAF.

### Period

**28/09/2026 – 04/10/2026**

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | Created a launch template, an Auto Scaling group across two Availability Zones, and an Application Load Balancer with target groups and health checks; configured a target-tracking scaling policy. | 28/09/2026 | 28/09/2026 | [Automate Application Scaling with Amazon EC2 Auto Scaling](https://000006.awsfcaj.com) |
| Tue | Viewed metrics, collected logs, built a dashboard, and created alarms with notifications in CloudWatch; enabled a CloudTrail trail to record API activity. | 29/09/2026 | 29/09/2026 | [Create System Monitor with Amazon CloudWatch](https://000008.awsfcaj.com) and [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) |
| Wed | Studied Route 53 hosted zones, record types, and routing policies, and practiced hybrid DNS resolution between a local network and a VPC. | 30/09/2026 | 30/09/2026 | [Hybrid DNS with Amazon Route 53](https://000010.awsfcaj.com) and [Route 53 routing policies](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html) |
| Thu | Configured a CloudFront distribution in front of an S3 origin with Origin Access Control, cache behaviors, and an ACM certificate for HTTPS; reviewed signed URLs for private content. | 01/10/2026 | 01/10/2026 | [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html), [signed URLs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PrivateContent.html), and [AWS Certificate Manager](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html) |
| Fri | Created an AWS WAF web ACL with managed rules and a rate-based rule, attached it to the CloudFront distribution, and tested blocked requests. | 02/10/2026 | 02/10/2026 | [Securing Applications and APIs with AWS WAF](https://000026.awsfcaj.com) |

### Week 3 Achievements:

* Deployed a load-balanced, auto-scaling web tier and verified health checks and scaling behavior.
* Set up CloudWatch dashboards, alarms, and CloudTrail auditing for visibility into resources and API calls.
* Built an edge layer with Route 53, CloudFront, ACM, and WAF, and learned how signed URLs protect private content.
