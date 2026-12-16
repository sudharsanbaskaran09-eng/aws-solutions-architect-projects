# AWS Solutions Architect — Hands-On Projects

A collection of hands-on AWS architecture projects built to practice cloud design, infrastructure, security, serverless computing, monitoring, automation, and DevOps concepts.

These projects cover core AWS Solutions Architect Associate (SAA-C03) domains: resilient architecture, high-performing architecture, secure applications and data, and cost optimization.

## Projects

| Project | Description | AWS Services | Project Files |
|---|---|---|---|
| [01 - Static E-Commerce with S3, CloudFront, and WAF](project-01-static-ecommerce-s3-cloudfront-waf/) | Deploy a secure static e-commerce frontend through a private S3 bucket and a global CloudFront distribution. | S3, CloudFront, AWS WAF | Architecture, implementation guide, screenshots |
| [02 - Highly Available Web App with EC2, ALB, and Auto Scaling](project-02-highly-available-webapp-ec2-alb-autoscaling/) | Host a web application across scalable EC2 capacity with load balancing and automatic instance management. | EC2, Application Load Balancer, Auto Scaling, IAM | Architecture, setup guide, Apache user data, screenshots |
| [03 - Serverless Image Processing](project-03-serverless-image-processing/) | Process image-upload events using an event-driven serverless workflow. | S3, Lambda | Lambda function, architecture, screenshots |
| [04 - Secure VPC Architecture](project-04-secure-vpc-architecture/) | Build isolated public and private networks with controlled inbound and outbound internet access. | VPC, Subnets, Internet Gateway, NAT Gateway, EC2, Route Tables | Architecture, implementation guide, screenshots |
| [05 - Serverless REST API](project-05-Serverless-REST-API/) | Create a REST API that receives task requests and persists records without managing servers. | API Gateway, Lambda, DynamoDB | Lambda function, architecture, implementation guide, screenshots |
| [06 - Secure File Sharing](project-06-Secure-File-Sharing-System/) | Use temporary S3 pre-signed URLs so clients can upload files directly and securely. | S3, API Gateway, Lambda, IAM | Lambda function, architecture, implementation guide, screenshots |
| [07 - Cloud Monitoring and Alerting](project-07-Monitoring%20&%20Alerting-System/) | Monitor EC2 CPU utilization and send email notifications when an alarm state changes. | EC2, CloudWatch, SNS, Systems Manager, IAM | Architecture, implementation guide, screenshots |
| [08 - Infrastructure as Code with Terraform](project-08-Infrastructure-as-Code-Deployment/) | Provision an EC2 web server, security group, IAM role, and NGINX configuration using Terraform. | Terraform, EC2, VPC, Security Groups, IAM, Systems Manager | Terraform configuration, architecture, implementation guide, screenshots |
| [09 - CI/CD Pipeline](project-09-CI-CD-Pipeline/) | Automatically deploy website updates from GitHub through AWS CodePipeline to an S3 static website. | CodePipeline, CodeBuild, S3, GitHub | Build specification, sample website, architecture, screenshots |
| [10 - Multi-Tier Web Architecture](project-10-Multi-Tier-Web-Architecture/) | Organize a web application into presentation, application, and data tiers with AWS-managed or EC2-hosted components. | VPC, ALB, EC2, Auto Scaling, RDS | Project documentation |

## Key Concepts Covered

- Public and private networking
- High availability and fault tolerance
- Load balancing and auto scaling
- Serverless application design
- Object storage and content delivery
- Infrastructure as Code
- IAM and least-privilege access
- Monitoring, alarms, and notifications
- CI/CD automation
- Secure service-to-service access

## Repository Structure

```text
.
├── project-01-static-ecommerce-s3-cloudfront-waf/
├── project-02-highly-available-webapp-ec2-alb-autoscaling/
├── project-03-serverless-image-processing/
├── project-04-secure-vpc-architecture/
├── project-05-Serverless-REST-API/
├── project-06-Secure-File-Sharing-System/
├── project-07-Monitoring & Alerting-System/
├── project-08-Infrastructure-as-Code-Deployment/
├── project-09-CI-CD-Pipeline/
└── project-10-Multi-Tier-Web-Architecture/
```

Most project folders include a `README.md`, architecture diagram, configuration or source code, and screenshots that document the implementation.

## Prerequisites

- An AWS account
- AWS Management Console access
- AWS CLI configured for your environment
- Appropriate permissions for the services used by the project
- Terraform installed for the Infrastructure as Code project

## Using This Repository

1. Review a project's README and architecture diagram.
2. Create resources in an AWS account only where permitted.
3. Use a non-production account for hands-on practice.
4. Follow the documented steps and capture outputs or screenshots.
5. Delete resources after testing to avoid ongoing AWS charges.

For example:

```bash
git clone https://github.com/sudharsanbaskaran09-eng/aws-solutions-architect-projects.git
cd aws-solutions-architect-projects
```

## Cost and Cleanup

AWS resources can generate charges even outside the Free Tier. NAT Gateways, load balancers, EC2 instances, RDS instances, and continuous pipeline or monitoring resources should be stopped or deleted after validation.

Each project should be cleaned up according to its resources and AWS region. Verify EC2, Load Balancers, NAT Gateways, S3 buckets, API Gateways, Lambda functions, DynamoDB tables, CloudWatch alarms, SNS topics, pipelines, and IAM roles before finishing.

## Author

**Sudharsan B**

Cloud & DevOps Enthusiast

B.E. Computer Science Engineering

