# SOLUTION.md

# Lab M8.01 - Classify Controls into Provider vs Tenant Responsibility

## Executive Summary

This document provides a security responsibility assessment for a
three-tier AWS web application using the AWS Shared Responsibility
Model.

The architecture consists of:

-   Web Tier: Application Load Balancer and EC2 instances
-   Application Tier: EC2 instances running Node.js
-   Data Tier: Amazon RDS PostgreSQL database
-   Storage: Amazon S3

The assessment identifies which security controls are managed by AWS and
which are the responsibility of the customer.

------------------------------------------------------------------------

# 1. AWS Resource Inventory

## Compute Resources

### Web Tier

Service: Amazon EC2

Instance: web-server-01

Purpose: Hosts the frontend web application.

### Application Tier

Service: Amazon EC2

Instance: app-server-01

Purpose: Runs Node.js backend services.

------------------------------------------------------------------------

## Database Resources

Service: Amazon RDS PostgreSQL

Database: startup-production-db

Purpose: Stores application transactional data.

------------------------------------------------------------------------

## Storage Resources

Service: Amazon S3

Bucket: startup-app-assets

Purpose: Stores static files, application assets, and backups.

------------------------------------------------------------------------

## Networking Resources

VPC:

vpc-0123456789

CIDR:

10.0.0.0/16

Subnets:

-   Public subnet for web tier
-   Private subnet for application tier
-   Private subnet for database tier

Security Groups:

-   sg-web-tier
-   sg-app-tier
-   sg-db-tier

------------------------------------------------------------------------

## Identity Resources

IAM Role:

ec2-app-role

Purpose:

-   Allows EC2 instances to access required AWS resources
-   Provides application permissions

------------------------------------------------------------------------

# 2. AWS Service Model Classification

  -----------------------------------------------------------------------
  Service                 Model                   Responsibility
                                                  Explanation
  ----------------------- ----------------------- -----------------------
  EC2                     IaaS                    Customer manages
                                                  operating system,
                                                  applications, patches
                                                  and data

  RDS PostgreSQL          PaaS                    AWS manages
                                                  infrastructure and OS;
                                                  customer manages
                                                  database configuration
                                                  and data

  S3                      PaaS                    AWS manages storage
                                                  infrastructure;
                                                  customer manages data
                                                  and access controls

  Application Load        PaaS                    AWS manages load
  Balancer                                        balancer
                                                  infrastructure;
                                                  customer manages
                                                  listeners and routing

  IAM                     SaaS                    AWS provides identity
                                                  service; customer
                                                  manages users, roles
                                                  and policies

  Lambda                  FaaS/PaaS               AWS manages runtime
                                                  while customer manages
                                                  application code
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 3. Security Responsibility Matrix

  ----------------------------------------------------------------------------------
  Control          Service        AWS              Customer           Status
                                  Responsibility   Responsibility     
  ---------------- -------------- ---------------- ------------------ --------------
  Physical data    All            Buildings,       None               AWS Managed
  center security                 guards, physical                    
                                  access                              

  Hardware         All            Maintain AWS     None               AWS Managed
  security                        hardware                            

  Hypervisor       EC2            Hypervisor       None               AWS Managed
  security                        patching and                        
                                  isolation                           

  VPC              VPC            Network          Configure VPC and  Completed
  infrastructure                  infrastructure   subnets            

  VPC isolation    VPC            Infrastructure   Network design and Completed
                                  isolation        subnet             
                                                   configuration      

  Security Groups  EC2/VPC        Firewall         Configure          Review
                                  capability       inbound/outbound   Required
                                                   rules              

  Network ACLs     VPC            ACL              Configure ACL      Completed
                                  functionality    rules              

  DDoS Protection  AWS Shield     Shield Standard  Configure Shield   Not Enabled
                                  protection       Advanced if        
                                                   required           

  EC2 host         EC2            Physical host    None               AWS Managed
  security                        protection                          

  Guest OS         EC2            None             Install patches    TODO
  patching                                         and security       
                                                   updates            

  OS hardening     EC2            None             Secure operating   TODO
                                                   system             
                                                   configuration      

  Application      EC2            None             Secure Node.js     TODO
  security                                         code and           
                                                   dependencies       

  IAM service      IAM            Maintain IAM     Create secure      Review
  availability                    platform         policies and roles Required

  Monitoring       CloudWatch     Provide          Configure alerts   TODO
                                  monitoring tools and dashboards     

  RDS              RDS            Hardware and     None               AWS Managed
  infrastructure                  infrastructure                      

  RDS OS patching  RDS            Operating system None               AWS Managed
                                  maintenance                         

  Database         RDS            Database service Manage users and   Review
  permissions                                      privileges         Required

  RDS encryption   RDS/KMS        Encryption       Enable encryption  TODO
                                  technology       and manage keys    

  Database backups RDS            Backup           Configure          Review
                                  capability       retention and test Required
                                                   restore            

  S3 storage       S3             Storage          None               AWS Managed
  infrastructure                  durability and                      
                                  availability                        

  S3 encryption    S3/KMS         Encryption       Enable encryption  TODO
                                  infrastructure                      

  S3 bucket        S3             Service          Configure access   Review
  policies                        availability     policies           Required

  S3 public access S3             Security         Enable Block       TODO
                                  features         Public Access      

  S3 versioning    S3             Feature          Enable versioning  TODO
                                  availability                        

  Data             All            None             Classify and       TODO
  classification                                   protect            
                                                   information        

  CloudTrail       CloudTrail     Logging platform Enable trails and  TODO
  logging                                          review logs        
  ----------------------------------------------------------------------------------

------------------------------------------------------------------------

# 4. Network Security Assessment

## VPC Security

AWS Responsibility:

-   Secure AWS global networking infrastructure
-   Maintain networking hardware

Customer Responsibility:

-   Configure VPC
-   Configure subnets
-   Configure routing

Status:

Completed

------------------------------------------------------------------------

## Security Groups

AWS provides firewall capability.

Customer responsibilities:

-   Define allowed ports
-   Restrict unnecessary access
-   Follow least privilege

Status:

Review Required

------------------------------------------------------------------------

## DDoS Protection

AWS provides AWS Shield Standard.

Customer should evaluate Shield Advanced for critical workloads.

Status:

Not Enabled

------------------------------------------------------------------------

# 5. Compute Security Assessment

## EC2 Operating System Security

AWS manages:

-   Physical infrastructure
-   Hypervisor security

Customer manages:

-   OS patching
-   Antivirus
-   Hardening
-   Vulnerability remediation

Status:

TODO

------------------------------------------------------------------------

## Application Security

Customer responsibilities:

-   Secure Node.js dependencies
-   Perform code reviews
-   Fix application vulnerabilities

Status:

TODO

------------------------------------------------------------------------

# 6. Database Security Assessment

## RDS Security

AWS manages:

-   Database infrastructure
-   Operating system patching
-   Hardware maintenance

Customer manages:

-   Database users
-   Permissions
-   Encryption settings
-   Backup testing

------------------------------------------------------------------------

## Encryption

Finding:

RDS encryption should be enabled.

Action:

Enable encryption using AWS KMS.

Priority:

High

------------------------------------------------------------------------

# 7. S3 Security Assessment

## Encryption

Risk:

Unencrypted data may be exposed.

Action:

Enable default encryption using SSE-KMS.

Priority:

High

------------------------------------------------------------------------

## Bucket Policies

Risk:

Incorrect permissions may expose data.

Action:

Review bucket policies.

Priority:

High

------------------------------------------------------------------------

## Public Access

Risk:

Sensitive information may become publicly accessible.

Action:

Enable S3 Block Public Access.

Priority:

Critical

------------------------------------------------------------------------

## Versioning

Risk:

Deleted files cannot be recovered.

Action:

Enable S3 versioning.

Priority:

Medium

------------------------------------------------------------------------

# 8. Security Gap Analysis

## Critical Gaps

## 1. S3 Public Access Control

Risk:

Accidental exposure of sensitive data.

Remediation:

Enable Block Public Access.

Timeline:

1 day

------------------------------------------------------------------------

## 2. EC2 Operating System Patching

Risk:

Known vulnerabilities can be exploited.

Remediation:

Implement AWS Systems Manager Patch Manager.

Timeline:

3 days

------------------------------------------------------------------------

# High Priority Gaps

## 3. RDS Encryption

Risk:

Database snapshots may expose sensitive information.

Remediation:

Enable RDS encryption using KMS.

Timeline:

1 week

------------------------------------------------------------------------

## 4. Security Group Review

Risk:

Overly permissive firewall rules.

Remediation:

Remove unnecessary inbound access.

Timeline:

2 days

------------------------------------------------------------------------

# Medium Priority Gap

## 5. S3 Versioning

Risk:

Accidental deletion without recovery.

Remediation:

Enable versioning.

Timeline:

1 day

------------------------------------------------------------------------

# 9. Recommendations

  Recommendation                  Timeline
  ------------------------------- ----------
  Enable S3 encryption            1 day
  Enable S3 Block Public Access   1 day
  Configure EC2 Patch Manager     3 days
  Review security groups          2 days
  Enable RDS encryption           1 week
  Test backup restoration         1 week

------------------------------------------------------------------------

# Conclusion

AWS follows a Shared Responsibility Model where AWS secures the cloud
infrastructure while customers secure their workloads running in the
cloud.

AWS manages physical security, hardware, and foundational services.
Customers remain responsible for identity management, application
security, operating system configuration, encryption settings, and data
protection.

Implementing the identified controls will establish a stronger security
baseline for the three-tier application.
