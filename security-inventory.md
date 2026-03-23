# AWS Resource Inventory

## Compute (Three-Tier App)
- EC2 Web Tier: i-0fd4fa8f862f000c1 (app-server-0)
- EC2 App Tier: i-0c4abb182262b89e1 (app-server-1)
- EC2 Data Tier: i-02572caa2260204ad (database-1a)

## Database (Self-Managed on EC2)
- Engine: PostgreSQL running on EC2 (IaaS Model)

## Storage (S3 Buckets)
- S3 Assets: gitops-lab-ahmeterdogan-prod-data-store
- S3 Backups: deploy-lab-blue

## Networking
- VPC ID: vpc-0a1b2c3d (Standard Lab VPC)
- Security Groups: sg-web-access, sg-database-only
