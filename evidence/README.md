# Evidence directory

This directory contains safe summaries and four redacted screenshots. Other console screenshots, PDF exports and presentation decks are not included because they contain account-specific identifiers and credential-related details.

| File in `screenshots/` | Shows |
|---|---|
| `01-eventbridge-guardduty-rule.png` | Enabled EventBridge rule and its GuardDuty event pattern |
| `02-sns-topic-email-subscription.png` | SNS topic with a confirmed email subscription |
| `03-sns-email-delivery.png` | GuardDuty sample findings delivered by email |
| `04-s3-log-lifecycle-rule.png` | Enabled S3 lifecycle rule for log retention |

Before adding an image, inspect the full image at readable resolution and redact:

- AWS account IDs, ARNs, resource IDs and access-key identifiers.
- Email addresses, usernames and personal details.
- Public/private IP addresses and infrastructure naming that should remain private.
- Bucket names, object names and customer-like data.
- Request IDs, session details and any credentials or tokens.

A black rectangle or blur must fully cover sensitive text; cropping is not enough if the original remains in the repository history. If a secret was exposed, revoke/rotate it rather than relying on visual redaction.
