# Incident scenario summary

## EC2 compromise
A GuardDuty sample finding was used to simulate suspicious DNS / command-and-control activity. The response playbook covered instance isolation, snapshot preservation and log review. No real malware was used.

## IAM access-key exposure
A test IAM identity with read-only permissions was used to examine CloudTrail activity and credential containment. The playbook covered deactivation, deny controls, verification and cleanup. Never include the secret key or raw key material in a portfolio.

## Public S3 bucket
A test bucket was deliberately made public. The team documented manual restoration of Block Public Access and an automated remediation exercise using AWS Config and Systems Manager Automation. The documented verification was an unauthenticated request returning `AccessDenied`.
