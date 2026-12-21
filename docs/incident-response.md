# Incident response scenarios

The team prepared response playbooks and exercised controlled scenarios. These notes summarise the workflow without reproducing account IDs, resource IDs, IP addresses, bucket names or other environment-specific values from the source material.

## Scenario 1 — simulated EC2 compromise

**Detection:** A GuardDuty finding indicated suspicious DNS activity associated with a command-and-control test domain. The exercise was designed to generate a GuardDuty finding without using real malware.

**Response themes:**

- Record the finding and affected instance context.
- Preserve evidence before terminating or rebuilding resources.
- Isolate the instance using a quarantine security group with no inbound or outbound rules.
- Capture an EBS snapshot and retain relevant GuardDuty, CloudTrail and VPC Flow Logs evidence.
- Investigate the root cause and plan recovery using a clean, patched instance.

## Scenario 2 — simulated IAM access-key exposure

**Detection:** The team reviewed CloudTrail events associated with a test IAM identity and its access key.

**Response themes:**

- Identify the identity, key status, actions, timestamps and source context.
- Deactivate the test access key and apply a deny control.
- Verify that subsequent use of the test key fails.
- Review activity for unexpected changes and remove the test identity during cleanup.
- Prefer IAM roles and temporary credentials over long-lived access keys.

The exercise documentation describes the test identity as having read-only access. Never publish an access key, secret key, session token or raw CloudTrail event containing credential identifiers.

## Scenario 3 — simulated public S3 bucket

**Detection:** The exercise deliberately disabled bucket-level Block Public Access and applied a public-read bucket policy to a test bucket.

**Manual containment:**

- Re-enable all Block Public Access settings.
- Remove the public bucket policy.
- Verify that the test object returns `AccessDenied` from an unauthenticated request.

**Automation exercise:** The team's Week 4 notes and screenshots document a successful Systems Manager Automation run and a later AWS Config-triggered remediation test using the `s3-bucket-public-read-prohibited` rule and `AWS-DisableS3BucketPublicReadWrite` runbook.

## Evidence handling

The project checklist covered recording timestamps and finding sources, preserving resources, exporting CloudTrail logs, calculating SHA-256 hashes and documenting evidence transfers. The original chain-of-custody artefact had incomplete or inconsistent fields, so this repository does not present it as a fully validated forensic record.
