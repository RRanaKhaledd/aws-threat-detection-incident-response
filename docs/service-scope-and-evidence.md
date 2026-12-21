# Service scope and evidence register

This register distinguishes evidence found in the uploaded project archive from broader service mentions in the project materials.

| Service / component | Evidence in the archive | Public-repository treatment |
|---|---|---|
| CloudTrail | Configuration screenshots, CloudTrail event screenshots and playbook references | Describe as used in audit and incident investigation; do not publish raw event exports |
| CloudWatch Logs | Retention-policy document and retention screenshot | Describe retention work; CloudWatch screenshot omitted |
| S3 | Lifecycle policy, bucket configuration and remediation screenshots | Describe storage, retention and public-access exercise; one redacted lifecycle screenshot |
| Athena | Query PDF and incident playbook query examples | Describe log-analysis work; no account-specific query output |
| GuardDuty | Sample-finding document and finding screenshots | Clearly label findings as samples/simulations |
| Security Hub | Security score, findings and posture screenshots | Describe review in project context; omit raw console captures |
| AWS Config | Rules/settings screenshots and successful remediation evidence | Describe Config checks and the S3 remediation exercise |
| EventBridge | User-confirmed configuration; evidence deck shows a GuardDuty event rule | Include as a personal hands-on contribution; redacted screenshot |
| SNS | User-confirmed email notification configuration; evidence deck shows notification delivery | Include as a personal hands-on contribution; redacted screenshots with account ID and subscriber hidden |
| Systems Manager Automation | Manual and automatic S3 remediation evidence | Describe as a team-tested workflow; don't claim individual authorship |
| EC2 / EBS / IAM | Incident playbooks and screenshots | Describe controlled incident scenarios; redact identifiers |
| Inspector / Macie / Trusted Advisor / VPC Flow Logs / ELB / Lambda | Mentioned in project plan, playbooks or presentation materials; implementation evidence varies | Say “covered or discussed in project materials” unless a specific deployment is independently verified |

## Source archive reviewed

The uploaded ZIP contained 54 entries, including:

- Three folders of personal/team work (Rana, Youssef Yasser, Muhammad Ihab, Ziad Sayd).
- Three incident-response playbooks.
- A GuardDuty sample-finding document.
- A log-retention policy and screenshots.
- Week 3 response and evidence material.
- Week 4 S3 remediation screenshots and a timestamped test note.
- Two project presentation decks (talk and evidence). The talk deck describes the four-week project structure and role split; the evidence deck contains a full-project architecture, console evidence for logging/retention, GuardDuty, EventBridge/SNS, Security Hub, AWS Config, IAM and incident scenarios, plus the SOAR design and CloudTrail/Athena analysis.
- An architecture diagram and Athena query material.

## Why most original screenshots are not included

The source archive contains AWS account IDs, resource names and IDs, IP addresses, IAM identifiers, bucket names, event details and credential-related evidence. At least one CloudTrail screenshot contains an access-key identifier, and the project documentation explicitly warns not to store secret access keys in evidence. Even where an item appears to show only a test environment, raw console captures can reveal unnecessary infrastructure information.

Apart from four redacted screenshots, the original screenshots, raw PDFs and presentation decks are intentionally excluded. Add only manually reviewed, redacted screenshots after checking every visible field. Never publish access keys, secret keys, session tokens, passwords, personal email addresses or unredacted customer data.
