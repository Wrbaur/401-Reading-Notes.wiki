# Cloud Detective Controls

## Reading & Resources 
- [What is Amazon GuardDuty?](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)

- Chatgpt, Bard, Google
## Videos
- [AWS re:Inforce 2019: Threat Detection on AWS: An Introduction to Amazon GuardDuty (FND216)](https://www.youtube.com/watch?v=czsuZXQvD8E&ab_channel=AmazonWebServices)

## Why this is important.
- Guard duty is an AWS offering that proactively monitors network traffic utilizing threat intelligence and machine learning. It detects potential malicious or unauthorized activities. 

## What are some of the IoCs that GuardDuty can detect?
- Escalation of privilege, exposed credentials, communication with malicious IPs, malware, compromised instances, login patterns 

## What are some of the data sources which GuardDuty can use?
- AWS cloud Trail, VPC flows logs, DNS logs, Kubernetes audit logs, S3 logs

## How does GuardDuty use access behavior to spot potential malicious activity?
- It establishes a baseline of normal behavior, it monitors for deviations like unauthorized infrastructure or expected API calls. This allows for quick detection and response to threats. 