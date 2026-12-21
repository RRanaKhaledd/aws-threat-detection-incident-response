# Architecture overview

The diagram below summarises the services and workflows evidenced or described in the team's materials. It is a conceptual portfolio diagram, not a claim that every optional service was deployed in one live architecture.

```mermaid
flowchart TB
  subgraph AWS[ AWS environment ]
    EC2[Amazon EC2]
    IAM[IAM activity]
    S3[Amazon S3]
    CT[CloudTrail]
    CW[CloudWatch Logs]
    GD[GuardDuty]
    SH[Security Hub]
    CFG[AWS Config]
    ATH[Athena]
    EB[EventBridge]
    SNS[Amazon SNS email]
    SSM[Systems Manager Automation]
  end
  EC2 --> CT
  IAM --> CT
  S3 --> CT
  CT --> CW
  CT --> S3
  S3 --> ATH
  CW --> ATH
  EC2 --> GD
  GD --> SH
  CFG --> SH
  GD --> EB
  EB --> SNS
  CFG --> SSM
  SSM --> S3
```

## Workflow notes

- CloudTrail records account activity; CloudWatch Logs and S3 provide destinations for log storage and review.
- Athena was included for querying centralised log data.
- GuardDuty findings and AWS Config evaluations supported threat triage and security posture review.
- EventBridge and SNS were configured for alert notification.
- A separate S3 remediation exercise used AWS Config and Systems Manager Automation to restore bucket public-access protections.

The diagram deliberately omits unverified implementation details and code-level automation. Refer to [service scope and evidence](service-scope-and-evidence.md).
