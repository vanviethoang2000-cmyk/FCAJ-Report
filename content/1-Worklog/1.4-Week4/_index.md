---
title: "Week 4 Worklog"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Containerize applications with Docker and store images in Amazon ECR.
* Run containers on Amazon ECS with AWS Fargate behind an Application Load Balancer.
* Automate builds and deployments from GitHub with AWS CodePipeline, and practice a private, highly available architecture.

### Period

**05/10/2026 – 11/10/2026**

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | Wrote Dockerfiles, built and ran container images locally, used Docker Compose for a multi-container app, and pushed images to Amazon ECR. | 05/10/2026 | 05/10/2026 | [Deploy Applications with Docker](https://000015.awsfcaj.com) and [Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html) |
| Tue | Created an ECS cluster, task definitions, and services, and exposed the containers through an Application Load Balancer. | 06/10/2026 | 06/10/2026 | [Deploy Applications to Amazon ECS](https://000016.awsfcaj.com) |
| Wed | Ran ECS services on AWS Fargate in private subnets, configured task roles, awsvpc networking, CloudWatch Logs, and service auto scaling. | 07/10/2026 | 07/10/2026 | [AWS Fargate for Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html) |
| Thu | Built a CI/CD pipeline that pulls source code from GitHub, builds the image with CodeBuild, pushes it to ECR, and deploys it to ECS automatically. | 08/10/2026 | 08/10/2026 | [Deploy Applications with AWS CodePipeline](https://000017.awsfcaj.com) |
| Fri | Deployed a highly available web application with EC2 and Multi-AZ RDS in private subnets, VPC endpoints, Session Manager access, and the database password stored in Secrets Manager. | 09/10/2026 | 09/10/2026 | [Deploying WordPress on AWS Cloud](https://000021.awsfcaj.com) and [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) |

### Week 4 Achievements:

* Packaged applications as Docker images and managed them in Amazon ECR.
* Ran containerized services on ECS Fargate behind an ALB without managing servers.
* Automated container builds and deployments from GitHub with CodePipeline.
* Practiced a private, highly available architecture with VPC endpoints, Session Manager, and Secrets Manager.
