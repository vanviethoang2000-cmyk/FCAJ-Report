---
title: "Week 11 Worklog"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Integrate the watermark and device fingerprint into the player and build a leak-tracing tool.
* Run internal security testing on SecureLearn's APIs, access controls, and secrets handling.
* Review costs and complete the technical proposal against the AWS Well-Architected Framework.

### Period

**23/11/2026 – 29/11/2026** · Team **Rito3077** · Project **SecureLearn**

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | Integrated the dynamic watermark and device fingerprint into the hls.js player and built a leak-tracing tool that matches a leaked clip's watermark with `AccessLog` records to identify the source account. | 23/11/2026 | 23/11/2026 | SecureLearn leak-tracing notes |
| Tue | Performed internal security tests: called APIs without or with forged JWTs, reused playback tokens, requested keys and segments directly from S3, and checked WAF rate limiting. | 24/11/2026 | 24/11/2026 | [OWASP API Security Top 10](https://owasp.org/API-Security/) and SecureLearn test cases |
| Wed | Reviewed IAM roles, security groups, KMS key policies, and Secrets Manager access to confirm least privilege, and fixed the issues found during testing. | 25/11/2026 | 25/11/2026 | [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| Thu | Estimated monthly costs with the AWS Pricing Calculator, removed the NAT Gateway, planned stopping ECS and RDS outside working hours, and set AWS Budgets alerts for the team account. | 26/11/2026 | 26/11/2026 | [AWS Pricing Calculator](https://calculator.aws/) and [AWS Budgets](https://000007.awsfcaj.com) |
| Fri | Reviewed the design against the six Well-Architected pillars and finalized the technical proposal with the architecture, data flows, risks, and cost estimate. | 27/11/2026 | 27/11/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) and SecureLearn technical proposal |

### Week 11 Achievements:

* Integrated watermarking and fingerprinting into playback and built a working leak-tracing tool.
* Verified through internal testing that keys, segments, and APIs cannot be accessed without valid credentials.
* Tightened IAM, security group, and key policies to least privilege.
* Completed a cost-optimized technical proposal reviewed against the Well-Architected Framework.
