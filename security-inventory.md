
# AWS Resource Inventory

## Architecture Overview

The application follows a three-tier architecture:

- Web Tier: Application Load Balancer + EC2 instances
- Application Tier: EC2 instances running Node.js
- Data Tier: Amazon RDS PostgreSQL database

# Compute Resources

## Web Tier

Service:
Amazon EC2

Instance:
web-server-01

Example Instance ID:
i-0abc123456789web

Purpose:
Hosts frontend web application

## Application Tier

Service:
Amazon EC2

Instance:
app-server-01

Example Instance ID:
i-0def456789012app

Purpose:
Runs Node.js backend application

# Database Resources

Service:
Amazon RDS PostgreSQL

Database:
production-database

Example Identifier:

startup-prod-db

Purpose:

Stores application transactional data

# Storage Resources

Service:

Amazon S3

Bucket:

startup-app-assets

Purpose:

Stores static website assets, documents, and backups

# Networking Resources

## VPC

VPC ID:

vpc-0123456789

CIDR:

10.0.0.0/16

## Subnets

Public Subnet:

10.0.1.0/24

Private Application Subnet:

10.0.2.0/24

Private Database Subnet:

10.0.3.0/24

## Security Groups

Web Security Group:

sg-web-tier

Allows:

- HTTP 80
- HTTPS 443

Application Security Group:

sg-app-tier

Allows:

- Internal application traffic

Database Security Group:

sg-db-tier

Allows:

- PostgreSQL 5432 from application tier only

# Identity Resources

IAM Role:

ec2-app-role

Permissions:

- Access S3 bucket
- Write application logs
- Retrieve secrets
