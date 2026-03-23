# Security Responsibility Matrix

| Control | Service | AWS Responsibility | Customer Responsibility | Status |
| :--- | :--- | :--- | :--- | :--- |
| Physical Security | All | ✅ Data center access | ❌ None | ✅ Managed |
| Hypervisor Security | EC2 | ✅ Hardware isolation | ❌ None | ✅ Managed |
| Guest OS Patching | EC2 | ❌ None | ✅ Update Linux kernel | ⚠️ TODO |
| Database Engine Updates| EC2-DB | ❌ None | ✅ Patching Postgres | ⚠️ TODO |
| S3 Encryption | S3 | ✅ Provide AES-256 | ✅ Enable on bucket | ✅ Enabled |
| Network Isolation | VPC | ✅ Infrastructure | ✅ Subnet/Route config | ✅ Configured |
| Firewall Rules | SG | ✅ Infrastructure | ✅ Inbound/Outbound rules | ⚠️ Review |
| IAM MFA | IAM | ✅ Support for MFA | ✅ Enabling for 'ahmet' | ✅ Enabled |
| S3 Public Access | S3 | ✅ Block All feature | ✅ Disabling public access| ✅ Secured |
| API Logging | CloudTrail| ✅ Service availability | ✅ Storage in S3 | ✅ Enabled |
