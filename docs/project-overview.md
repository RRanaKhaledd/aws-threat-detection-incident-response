# Project overview

## Objective

Explore a cloud-security workflow that connects AWS audit logging, threat detection, incident triage, evidence preservation and selected response automation.

## Four project stages

1. **Logging and auditing:** CloudTrail, CloudWatch Logs, S3 log storage, retention planning and Athena analysis.
2. **Threat detection:** GuardDuty findings, Security Hub posture information and AWS Config compliance checks.
3. **Incident response:** controlled EC2, IAM credential and S3 exposure scenarios, with containment and evidence procedures.
4. **Automation:** EventBridge/SNS notifications and a team-tested AWS Config to Systems Manager remediation workflow.

## Scenario summary

| Scenario | Detection / trigger | Response themes |
|---|---|---|
| EC2 compromise | GuardDuty sample finding for suspicious DNS / C2 activity | Isolate instance, preserve snapshot, review CloudTrail and network logs |
| IAM access-key exposure | CloudTrail activity from a test IAM identity | Deactivate key, deny access, verify failure, review activity and clean up test identity |
| Public S3 bucket | AWS Config public-read control and related security findings | Enable Block Public Access, remove public policy, verify `AccessDenied`, test remediation |

All scenarios were educational simulations. The EC2 scenario used an AWS GuardDuty test domain to generate a finding without deploying real malware. The IAM scenario used a test identity with read-only permissions. The S3 scenario used a test bucket and test object.

## Team context

The original work plan divided tasks among team members. One assigned role became vacant, so the remaining team members shared and redistributed its tasks. The project should therefore be presented as collaborative work rather than a set of isolated individual deliverables.
