# Threat detection and triage

## GuardDuty sample findings

The team's triage material included ten GuardDuty sample findings. They covered:

| Finding category | Severity in the team's sample list | Triage focus |
|---|---|---|
| EC2 command-and-control DNS activity | High | Investigate instance, network activity and possible compromise |
| EC2 cryptocurrency-related DNS activity | High | Review instance activity and workload legitimacy |
| IAM instance-credential use outside AWS | High | Review credential exposure and identity activity |
| IAM console sign-in from unusual locations | Medium | Validate sign-in context and identity legitimacy |
| EC2 blackhole traffic | Medium | Investigate outbound communication |
| EC2 SSH brute-force activity | Low | Review exposure and authentication controls |
| Root credential use | Low | Investigate root activity and strengthen controls |
| CloudTrail logging disabled | Low | Restore and protect audit logging |
| EC2 port-probe activity | Low | Review exposed ports and security-group rules |
| S3 Block Public Access disabled | Low | Validate bucket exposure and restore public-access protections |

These are sample findings, not confirmed incidents. The sample material used generated placeholder entities and a fictional instance identifier.

## Triage approach

1. Confirm the finding source, timestamp, affected resource and severity.
2. Validate whether the finding relates to a real resource or a sample/test entity.
3. Review relevant CloudTrail, network and service-specific evidence.
4. Identify likely impact and permissions available to the affected identity or resource.
5. Record the finding, investigation notes and recommended containment.

## Individual contribution

I reviewed and documented GuardDuty sample findings as part of the project's security-monitoring and triage work. The wider team also reviewed Security Hub, AWS Config and other service outputs.
