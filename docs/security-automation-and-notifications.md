# Security automation and notifications

## EventBridge and SNS notification

I personally configured an Amazon EventBridge rule and an Amazon SNS email notification as part of the project's alerting work. The supplied Week 4 evidence includes an SNS topic and an EventBridge rule screenshot sequence showing the notification workflow.

At a high level:

1. A matching security event is received by EventBridge.
2. The configured rule matches the event pattern.
3. The rule routes the event to an SNS topic.
4. SNS delivers an email notification to the subscribed address.

Redacted screenshots of this workflow are in [the README](../README.md#hands-on-evidence-guardduty-to-email-alerting). Account identifiers and email addresses are blacked out.

## AWS Config and Systems Manager S3 remediation

The wider team documented and tested an automated response to a noncompliant public S3 bucket:

1. A test bucket was deliberately made public for the exercise.
2. The AWS Config rule `s3-bucket-public-read-prohibited` detected the noncompliant configuration.
3. The configured remediation invoked the `AWS-DisableS3BucketPublicReadWrite` Systems Manager Automation runbook.
4. The test notes record that Block Public Access was restored and an unauthenticated object request returned `AccessDenied`.
5. A later test recorded an AWS Config-triggered remediation execution with a successful status.

The project materials show a tested workflow, but this repository does not claim that I wrote the automation code. No Lambda source is included because I did not personally author the project's automation code.
