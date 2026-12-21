# Logging, auditing and retention

## Services covered

- AWS CloudTrail for account activity and audit events.
- Amazon CloudWatch Logs for operational log retention and review.
- Amazon S3 for centralised log storage and lifecycle management.
- Amazon Athena for querying stored log data.

## Documented retention policy

The team's retention document proposed the following schedule:

| Log location / stage | Retention | Storage / purpose |
|---|---:|---|
| CloudWatch Logs | 90 days | Operational monitoring and investigation |
| S3 Standard | 90 days | Searchable centralised log storage and Athena queries |
| S3 Glacier Flexible Retrieval | 275 days (days 90–365) | Longer-term archive |
| S3 expiration | At day 365 | Lifecycle deletion under the documented project policy |

The policy was documented for the project environment in `eu-north-1`. The original source document contained an AWS account-specific bucket name; it is intentionally omitted here.

This is the team's proposed lab policy, not a universal compliance rule or a recommendation for every production environment. Real retention requirements should be set from legal, regulatory, business and incident-response needs.

## Individual contribution

I prepared the log-retention policy and worked with CloudWatch Logs retention and S3 lifecycle configuration as part of the project. I also contributed to the shared logging and auditing work.
