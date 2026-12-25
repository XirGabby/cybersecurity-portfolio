# AWS Cloud Security — Honeytoken Trap

**15 Feb 2026 · AltSchool Africa**

A secret nobody should touch, wired to fight back.

- Multi-region CloudTrail, KMS-encrypted logs, log-file validation,
  CloudWatch Logs + SNS delivery.
- `Production_Database_Credentials` in Secrets Manager as the honeytoken.
- CloudWatch metric filter + alarm on `GetSecretValue`.
- EventBridge rule triggers Lambda that strips the accessing user's
  permissions within seconds; SNS email fires alongside.
- Forensic report walks the CloudTrail evidence: time, identity, source IP.

Lesson recorded in the report: EventBridge's real-time event bus beat
CloudWatch metric filters for active defence.

## Evidence
- [Main forensic report (PDF)](evidence/CloudSecurity_MAIN_COMPLETE.pdf)
- [Build documentation](evidence/AWS_Cloud_Security_Document_5.docx)
