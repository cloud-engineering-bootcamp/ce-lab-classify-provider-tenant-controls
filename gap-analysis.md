# Security Gap Analysis

## Critical Gaps
1. **Unpatched EC2 Instances**: `app-server-0` and `app-server-1` have pending security updates.
2. **Self-Managed DB Risk**: Since the database is on EC2 (IaaS), AWS does NOT patch the OS or DB. This is a high-maintenance risk.

## High Priority
3. **S3 Versioning**: The bucket `gitops-lab-ahmeterdogan-prod-data-store` has versioning disabled. Accidental deletes are permanent.
4. **Security Group Audit**: Need to ensure `database-1a` only accepts traffic from the App Tier, not the whole internet.
