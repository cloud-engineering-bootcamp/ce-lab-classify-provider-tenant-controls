# AWS Shared Responsibility Assessment Report

## Executive Summary
This assessment covers the three-tier architecture for the Ahmet-Erdogan environment. While core infrastructure is secured by AWS, the use of EC2 for the database tier increases customer responsibility significantly.

## Service Model Classification
- **EC2 (Web/App/DB)**: IaaS. We are responsible for the OS, Security Patches, and the Database Engine.
- **S3**: PaaS. AWS manages the hardware; we manage data access and encryption.

## Recommendations
1. **Migrate DB to RDS**: Moving the EC2 database to RDS would shift OS/DB patching responsibility to AWS.
2. **Automate Patching**: Use AWS Systems Manager for the Web/App tiers.
3. **Enable S3 Versioning**: Protect production data from accidental deletion.
