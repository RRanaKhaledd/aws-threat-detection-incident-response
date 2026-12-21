# AWS Threat Detection & Incident Response

**DEPI team graduation project | Amazon Web Services (AWS)**

A practical team project exploring how AWS services can support security logging, threat detection, incident investigation, evidence handling, and selected automated remediation workflows.

> **Project context:** This repository documents a team project and selected learning artefacts. The security incidents described here were controlled simulations or sample findings, not real-world attacks. Only a small set of redacted screenshots is included; other screenshots and account-specific exports are left out because the original materials contain identifiers and credential-related information.

## Project at a glance

The work was organised into four stages:

1. Logging and auditing
2. Threat detection and triage
3. Incident response and evidence handling
4. Security automation and notifications

Three incident scenarios were used in the team's response exercises:

- A simulated EC2 compromise involving a GuardDuty command-and-control DNS finding.
- A simulated exposed IAM access key with read-only permissions.
- A deliberately public S3 test bucket followed by manual and automated remediation exercises.

## Hands-on evidence: GuardDuty-to-email alerting

I configured this workflow: GuardDuty finding → EventBridge rule → SNS topic → email. The finding shown in the email is an AWS **sample finding**, not a real attack. Account ID, email address and other identifiers are blacked out.

**1. EventBridge rule** matching GuardDuty findings

![EventBridge rule guardduty-to-email, enabled, with an event pattern for GuardDuty findings](evidence/screenshots/01-eventbridge-guardduty-rule.png)

**2. SNS topic** with a confirmed email subscription

![SNS topic security-alerts with a confirmed email subscription](evidence/screenshots/02-sns-topic-email-subscription.png)

**3. Delivery:** the finding arriving by email

![AWS Notification emails containing GuardDuty sample findings](evidence/screenshots/03-sns-email-delivery.png)

## AWS services and components covered

| Area | Services / components |
|---|---|
| Logging and audit | AWS CloudTrail, Amazon CloudWatch Logs, Amazon S3 |
| Log analysis | Amazon Athena |
| Threat detection | Amazon GuardDuty |
| Security posture and configuration | AWS Security Hub, AWS Config |
| Compute and identity | Amazon EC2, AWS Identity and Access Management (IAM) |
| Incident evidence | Amazon EBS snapshots, S3 evidence storage, SHA-256 hashes, chain-of-custody records |
| Notifications | Amazon EventBridge, Amazon SNS |
| Remediation workflow | AWS Systems Manager Automation |
| Additional services discussed in project materials | Amazon Inspector, Amazon Macie, AWS Trusted Advisor, AWS Lambda, VPC Flow Logs, Elastic Load Balancing |

The presence of a service in the table means it was covered in the project materials; it does not imply that every service was deployed or configured by every team member. See [service scope and evidence](docs/service-scope-and-evidence.md).

## Project workflow

### 1. Logging and auditing

- Worked with CloudTrail and CloudWatch logging as part of the centralised audit and monitoring approach.
- Prepared a log-retention policy covering 90 days of operational/searchable retention, archival from day 90 through day 365, and expiration after one year.
- Considered S3 lifecycle configuration and Athena-based analysis of centralised logs.
- Configured EventBridge and SNS email notifications as part of the team's alerting workflow.

![Enabled S3 lifecycle rule named log-retention on the CloudTrail log bucket](evidence/screenshots/04-s3-log-lifecycle-rule.png)

### 2. Threat detection and triage

- Reviewed GuardDuty sample findings across EC2, IAM and S3-related categories.
- Considered finding severity, likely meaning, and corresponding investigation or containment actions.
- Reviewed the role of Security Hub and AWS Config in consolidating security posture and configuration findings.

**Important:** The ten GuardDuty findings in the team's triage material were sample findings. They are not evidence that ten real attacks occurred.

### 3. Incident response and evidence handling

The team documented and exercised response procedures for:

- **EC2 compromise:** review the GuardDuty finding, isolate the instance, preserve an EBS snapshot, and retain relevant CloudTrail and network logs.
- **IAM credential exposure:** review CloudTrail activity, deactivate the exposed test key, apply a deny control, verify access failure, and remove the test identity during cleanup.
- **Public S3 bucket:** restore Block Public Access, remove public access policy, and verify that an object request is denied.

The team also prepared a general containment checklist and evidence-handling records covering timestamps, log exports, hashes, and custody transfers.

### 4. Security automation and notifications

- Personally configured a GuardDuty-to-email alerting workflow using an Amazon EventBridge rule and an Amazon SNS email notification.
- The wider team also documented and tested an AWS Config remediation workflow using the `s3-bucket-public-read-prohibited` rule and the `AWS-DisableS3BucketPublicReadWrite` Systems Manager Automation runbook.
- The S3 automation test notes record a successful manual remediation and a subsequent automatic remediation test.

The repository does not include Lambda source code because I did not personally write the project's automation code. Automation components are documented at workflow level only.

## My contribution

I contributed across the shared team project and course labs. My documented and confirmed contributions include:

- Preparing the log-retention policy and working with CloudWatch Logs retention and S3 lifecycle configuration.
- Reviewing and documenting GuardDuty sample findings for security triage.
- Preparing incident-response containment and evidence-handling material.
- Personally configuring an EventBridge rule and an SNS email notification.
- Participating in shared work across the project's logging, detection, incident-response and automation stages.

The presentation materials place the logging, retention, evidence-bucket and GuardDuty-to-email foundation work under Member 1. The team redistributed tasks when one assigned team role became vacant, so responsibilities were shared across the remaining members rather than being confined strictly to the original role split.

**Coding disclosure:** I did not personally write the project's automation code. My contribution included AWS configuration, security-service exploration, analysis, documentation, evidence and shared implementation work.

## Repository contents

- [`docs/`](docs/) — project overview, architecture, stage descriptions, service scope, limitations and lessons learned.
- [`diagrams/`](diagrams/) — editable Mermaid architecture and workflow diagrams.
- [`evidence/`](evidence/) — evidence register, safe summaries and four redacted screenshots.
- [`reports/`](reports/) — concise project and incident scenario summaries.

## Limitations and lessons learned

- Broad lab permissions were used in parts of the learning environment. Production deployments should use least-privilege IAM policies and scoped roles.
- Sample findings must be distinguished from real detections.
- Evidence records should be complete, consistently timestamped, and independently verifiable.
- Account IDs, access-key identifiers, IP addresses, resource names and other environment-specific values must be removed from public artefacts.
- Service coverage and deployment status should be stated precisely; a design or playbook is not proof of a deployed control.

## Project information

- **Programme:** Digital Egypt Pioneers Initiative (DEPI)
- **Project:** AWS Threat Detection & Incident Response
- **Type:** Team graduation project
- **Platform:** Amazon Web Services
- **Region used in the project materials:** Europe (Stockholm), `eu-north-1`

This repository is a portfolio-oriented summary of the team project, not a production-ready security solution or a claim of independent implementation of every component.
