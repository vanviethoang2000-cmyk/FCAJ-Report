---
title: "Week 2 Worklog"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Build networking and compute foundations with Amazon VPC and Amazon EC2.
* Grant applications access to AWS services through IAM roles instead of access keys.
* Practice core storage and database services: Amazon S3 static website hosting and Amazon RDS.

### Period

**21/09/2026 – 27/09/2026**

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | Created a VPC with public and private subnets across two Availability Zones, an Internet Gateway, route tables, and security groups. | 21/09/2026 | 21/09/2026 | [Deploy network infrastructure with Amazon VPC](https://000003.awsfcaj.com) |
| Tue | Studied AMIs, instance types, key pairs, and security groups; launched and connected to an EC2 instance and deployed a sample application. | 22/09/2026 | 22/09/2026 | [Getting Started and Deploying Applications on Amazon EC2](https://000004.awsfcaj.com) |
| Wed | Created an IAM role with an instance profile so an application on EC2 can access S3 without storing access keys. | 23/09/2026 | 23/09/2026 | [Grant application permissions through IAM Role](https://000048.awsfcaj.com) |
| Thu | Hosted a static website on S3, reviewed Block Public Access, bucket policies, and encryption, and noted how a React frontend could be served from S3. | 24/09/2026 | 24/09/2026 | [Hosting static website with Amazon S3](https://000057.awsfcaj.com) |
| Fri | Created an RDS database in a private subnet with a DB subnet group and security group, connected to it from EC2, and reviewed automated backups and snapshots. | 25/09/2026 | 25/09/2026 | [Create a database on Amazon RDS](https://000005.awsfcaj.com) |

### Week 2 Achievements:

* Built a basic VPC layout and understood how subnets, route tables, and security groups control traffic.
* Launched EC2 instances and used IAM roles to grant them secure access to AWS services.
* Hosted static content on S3 and connected an application to a private RDS database.
