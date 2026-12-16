
# Multi-Tier Web Architecture on AWS

This folder is the documentation starting point for the tenth AWS Solutions Architect project. The parent portfolio describes a three-tier web application using a VPC, Application Load Balancer, EC2, Auto Scaling, and Amazon RDS.

**This repository folder currently contains no implementation files, architecture diagram, deployment scripts, or screenshots beyond this README.** The architecture below is a project design outline, not a record of deployed resources.

## Intended architecture

```text
Internet users
     |
     v
Application Load Balancer (public subnets)
     |
     v
EC2 application tier / Auto Scaling Group (private subnets)
     |
     v
Amazon RDS database (private database subnets)
```

### Tiers

- **Presentation / entry tier:** an internet-facing ALB in public subnets terminates incoming web traffic and forwards it to healthy application targets.
- **Application tier:** EC2 instances in private subnets run the web application. An Auto Scaling Group can replace unhealthy instances and adjust capacity.
- **Data tier:** RDS runs in private database subnets and accepts connections only from the application tier's security group.

## Design and implementation checklist

1. Plan a VPC spanning at least two Availability Zones, with public subnets for the ALB and private subnets for the application and database tiers.
2. Create security groups with narrowly scoped flows: internet to ALB on required web ports, ALB to application targets, and application tier to the database port.
3. Deploy the application instances in an Auto Scaling Group and attach them to an ALB target group with a meaningful health check.
4. Configure RDS in private subnets, enable backups, and avoid public accessibility.
5. Validate application reachability through the ALB, target health, scaling behavior, and application-to-database connectivity.
6. Document resource choices, screenshots, cleanup steps, and estimated costs once the deployment is implemented.

## Prerequisites

- AWS account and a non-production environment
- Understanding of VPCs, subnets, routing, security groups, EC2, load balancers, Auto Scaling, and RDS
- AWS Console or CLI access with permissions appropriate for the resources created

No commands or infrastructure templates are included yet, so this README does not claim that cloning the folder is sufficient to deploy the architecture.

## Security and cost

Keep application instances and RDS private; do not expose the database to the internet. Prefer IAM roles over long-lived credentials, use secrets management for database credentials, and restrict administrative access. ALBs, NAT Gateways, EC2, and RDS can accrue significant charges; delete project resources after testing.
