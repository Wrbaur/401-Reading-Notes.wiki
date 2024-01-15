# Cloud Identity and Access Management (IAM) with AWS

## Reading & Resources 
- [Lessons Learned from the Capital One Data Breach (PDF)](https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)
- ChatGPT and Bard

## Why this is important 
- Learning from past breaches can help future understanding 

## What were the three commands used for the attack?
1. Get Credentials - Obtained security credentials (****-WAF-Role) for elevated role access to AWS Web Application Firewall (WAF).
2. List Buckets - Used security credentials to list files and folders (S3 buckets).
3. Download Files - Used security credentials to download files from accessible folders.

## What misconfiguration of AWS components allowed the attacker to access sensitive data?
- The AWS web app Firewall and the permissions. Permissions were too Broad. 

## What are two of the AWS Governance practices that could have prevented such attack?
1. Review Access paths - review access paths and permissions 
2. Scope Permissions - Lease privilege would have helped

