# Lessons learned and limitations

## Security lessons

- Prefer IAM roles and temporary credentials over long-lived access keys.
- Apply least-privilege IAM permissions; broad administrative permissions used in a lab should not be carried into production.
- Keep CloudTrail logging enabled and protect audit-log storage.
- Use GuardDuty findings as investigation signals and validate their context before declaring an incident.
- Enable S3 Block Public Access at the appropriate account and bucket scope.
- Test remediation workflows and verify the resulting resource state, not merely the automation execution status.
- Preserve evidence and record timestamps, hashes and custody transfers consistently.

## Project limitations

- The GuardDuty findings included sample findings and generated placeholder resources.
- Incident scenarios were controlled exercises, not real attacks or customer incidents.
- Some services were discussed in architecture or playbook material without conclusive proof of deployment in the archive.
- The chain-of-custody records had incomplete or inconsistent entries.
- Broad IAM permissions appeared in the lab context; a production design should use scoped, least-privilege roles.
- The public repository excludes raw evidence until it can be safely redacted and approved for sharing.

## Future improvements

- Rebuild the lab with least-privilege roles and documented trust policies.
- Add repeatable tests for EventBridge event patterns and SNS delivery.
- Validate retention and lifecycle settings against explicit organisational requirements.
- Improve evidence integrity, timestamp consistency and custody documentation.
- Add a safe, redacted evidence set and reproducible deployment documentation if team approval and source artefacts are available.
