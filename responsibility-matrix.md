# AWS Service Model Classification

| Service                   | Model     | Explanation                                                                                                     |
| ------------------------- | --------- | --------------------------------------------------------------------------------------------------------------- |
| EC2                       | IaaS      | Customer manages operating system, applications, patches, and data                                              |
| RDS PostgreSQL            | PaaS      | AWS manages infrastructure and OS; customer manages database configuration and data                             |
| S3                        | PaaS      | AWS manages storage infrastructure; customer manages data, permissions, and encryption settings                 |
| Application Load Balancer | PaaS      | AWS manages load balancer infrastructure; customer manages listeners, routing rules, and security configuration |
| IAM                       | SaaS      | AWS provides identity service; customer manages users, roles, and policies                                      |
| Lambda                    | FaaS/PaaS | AWS manages runtime; customer manages application code                                                          |



# AWS Shared Responsibility Matrix

| Control                       | Service          | AWS Responsibility                              | Customer Responsibility                 | Status        |
| ----------------------------- | ---------------- | ----------------------------------------------- | --------------------------------------- | ------------- |
| Physical data center security | All AWS Services | Security guards, buildings, hardware protection | None                                    | AWS Managed   |
| Hardware security             | All AWS Services | Maintain servers and networking equipment       | None                                    | AWS Managed   |
| Hypervisor security           | EC2              | Hypervisor patching and isolation               | None                                    | AWS Managed   |
| Network infrastructure        | VPC              | Maintain AWS backbone network                   | Configure VPC and routing               | Completed     |
| VPC isolation                 | VPC              | Infrastructure isolation                        | Configure CIDR, subnets                 | Completed     |
| Security Groups               | EC2/VPC          | Provide firewall capability                     | Create and manage rules                 | Review Needed |
| Network ACLs                  | VPC              | Provide ACL feature                             | Configure inbound/outbound rules        | Completed     |
| DDoS Protection               | AWS Shield       | Shield Standard protection                      | Configure Shield Advanced if required   | Not Enabled   |
| EC2 Host OS                   | EC2              | Host infrastructure security                    | None                                    | AWS Managed   |
| EC2 Guest OS patching         | EC2              | None                                            | Apply OS patches and updates            | TODO          |
| EC2 Hardening                 | EC2              | None                                            | Disable unnecessary services, secure OS | TODO          |
| Application Security          | EC2              | None                                            | Secure Node.js application              | TODO          |
| IAM Roles                     | IAM/EC2          | IAM service availability                        | Create least privilege policies         | Review Needed |
| Instance Monitoring           | CloudWatch       | Monitoring platform                             | Enable metrics and alarms               | TODO          |
| RDS Infrastructure            | RDS              | Hardware and infrastructure                     | None                                    | AWS Managed   |
| RDS OS Patching               | RDS              | Operating system maintenance                    | None                                    | AWS Managed   |
| Database Configuration        | RDS              | Database service availability                   | Configure users and permissions         | Review Needed |
| RDS Encryption                | RDS/KMS          | Encryption technology                           | Enable encryption and manage keys       | TODO          |
| Database Backup               | RDS              | Backup capability                               | Configure retention and restore testing | Review Needed |
| S3 Infrastructure             | S3               | Storage durability and availability             | None                                    | AWS Managed   |
| S3 Encryption                 | S3/KMS           | Encryption mechanisms                           | Enable encryption settings              | TODO          |
| S3 Bucket Policy              | S3               | Service availability                            | Configure access policies               | Review Needed |
| S3 Public Access Control      | S3               | Provide security settings                       | Enable Block Public Access              | TODO          |
| S3 Versioning                 | S3               | Feature availability                            | Enable versioning                       | TODO          |
| Data Classification           | All              | None                                            | Classify and protect data               | TODO          |
| Logging                       | CloudTrail       | Provide logging service                         | Enable trails and analyze logs          | TODO          |
| Vulnerability Management      | EC2              | Infrastructure security                         | Scan and remediate workloads            | TODO          |



# Network Security Controls

## VPC Security

AWS Responsibility:

- Secure AWS global network
- Maintain networking hardware

Customer Responsibility:

- Configure VPC
- Configure subnets
- Configure route tables

Status:

Completed

---

## Security Groups

AWS provides:

- Stateful firewall capability

Customer manages:

- Allowed ports
- Source IP ranges
- Application access

Finding:

Security groups should be reviewed regularly.

Status:

Needs Review

---

## DDoS Protection

AWS provides:

- AWS Shield Standard

Customer:

- Enable Shield Advanced for critical applications

Status:

Not Enabled



# EC2 Security Assessment

## Operating System Security

AWS:

- Secures physical hosts
- Maintains hypervisor

Customer:

- Install patches
- Harden operating system
- Remove unused services

Status:

TODO

---

## Application Security

AWS:

No responsibility for customer code.

Customer:

- Secure Node.js dependencies
- Perform code reviews
- Fix vulnerabilities

Status:

TODO

---

## IAM Role Security

AWS:

Provides IAM service.

Customer:

- Apply least privilege
- Rotate credentials
- Review permissions

Status:

Review Needed



# RDS PostgreSQL Security

## OS Management

AWS:

- OS patching
- Infrastructure security

Status:

AWS Managed

---

## Encryption

AWS:

Provides KMS encryption technology.

Customer:

- Enable encryption
- Manage encryption keys

Status:

TODO

---

## Backup

AWS:

Provides automated backup capability.

Customer:

- Configure retention
- Test restoration

Status:

Needs Testing



# S3 Security Assessment

## Encryption

Risk:

Data exposure if encryption is disabled.

Action:

Enable default encryption using SSE-KMS.

Priority:

High

---

## Bucket Policies

Risk:

Incorrect permissions may expose data.

Action:

Review bucket policies and remove unnecessary access.

Priority:

High

---

## Public Access

Risk:

Accidental public data exposure.

Action:

Enable Block Public Access.

Priority:

Critical

---

## Versioning

Risk:

Data loss due to accidental deletion.

Action:

Enable versioning.

Priority:

Medium
