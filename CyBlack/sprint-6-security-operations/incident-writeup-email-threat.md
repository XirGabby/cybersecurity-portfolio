# Incident write-up — Active email threat investigation (lab)

SOC-ticket format, from CyBlack Sprint 6 (Security Operations / SOC), Task 7: *Investigate
Active Email Threats*. This was a training/lab investigation, not a
production incident. Fields the condensed sprint material does not
record are marked **unknown** rather than filled in.

| Field | |
|---|---|
| Type | Phishing / malicious email investigation |
| Source | Sprint task brief + [email analysis report (PDF)](email-analysis-report.pdf) |
| Severity | Unknown (lab) |
| Status | Investigated and documented in sprint report |

## Timeline

| When | What |
|---|---|
| Unknown | Suspicious email received / assigned for investigation |
| Sprint 6 | Headers examined: sender, Reply-To, routing |
| Sprint 6 | SPF / DKIM / DMARC results checked |
| Sprint 6 | URLs and attachments inspected without clicking/executing |
| Sprint 6 | Recipients and delivery scope identified |
| Sprint 6 | Indicators blocked; remediation documented in report |

## Evidence

- Full analysis: [email-analysis-report.pdf](email-analysis-report.pdf)
- Task brief and checklist: [tasks.md](tasks.md) (Task 7, 6-item email-triage checklist)

## Verdict

Treat as a phishing/malicious-email exercise: the investigation path was
header authentication first, then link/attachment inspection, then
recipient scoping and indicator blocking. Specific sender, subject and
payload details live in the report PDF; they are not reproduced here
because the condensed sprint notes do not carry them.

## IOCs

| Indicator | Value |
|---|---|
| Sender address/domain | Unknown — see report PDF |
| Malicious URL(s) | Unknown — see report PDF |
| Attachment hash | Unknown — see report PDF |
| Sending IP | Unknown — see report PDF |

No indicators are invented for this write-up. When the verbatim sprint
documents land, this table gets the real values.

## Next steps / remediation pattern

1. Block sender domain and URL indicators at the mail gateway.
2. Search mailboxes for the same message; purge delivered copies.
3. Force password reset + session revocation for anyone who clicked or
   entered credentials.
4. Brief recipients in plain words: what the email looked like, why it
   was dangerous, what to do next time.
5. Add a detection rule for the pattern — see
   [../../detections/](../../detections/) and the
   [email-analysis-bot](https://github.com/XirGabby/email-analysis-bot)
   built from this workflow.
