# xirgabby — Cybersecurity Portfolio

**Security Researcher · Penetration Tester** — Ughelli, Nigeria, working remote.

I test systems, then explain what I found in plain words: what is broken, why it matters, and how to fix it.

| Proof | |
|---|---|
| Diploma | Cyber Security, AltSchool Africa (2026) |
| Internship | CyBlack — 6 sprints completed, September Internship credential |
| Team pentest | Vuln Bank: 53 findings — 5 Critical, 17 High |
| Certification | Aviatrix ACE Associate (2025, expires 2028) |
| My surface | Web frontend: stored XSS, JWT/session, transaction-logic and clickjacking findings |

**[Cyber Monarch — portfolio site](https://cybermonarch.vercel.app)** · **[Hire me on LinkedIn](https://www.linkedin.com/in/xirgabby)**

## Best 3 — start here

1. **[Vuln Bank penetration test](CyBlack/sprint-5-ethical-hacking/)** — team test, 53 findings (5 Critical, 17 High); my web-frontend surface: stored XSS, JWT/session, transaction logic, clickjacking. Report evidence inside.
2. **[Security Operations (SOC) sprint + email-threat investigation](CyBlack/sprint-6-security-operations/)** — alert triage, suspicious sign-ins, phishing analysis, with an incident write-up in SOC-ticket format.
3. **[email-analysis-bot](https://github.com/XirGabby/email-analysis-bot)** — Python CLI that flags a suspicious `.eml` (spoofing, auth failures, lying links, risky attachments) before anyone clicks.

Detection rules from these findings: **[detections/](detections/)** — Sigma YAML.

## Map

Programs get a folder. Every other project gets its own top-level folder, named for what it is.

```
cybersecurity-portfolio/
├── AltSchool/    7 projects, Oct 2025 – Jun 2026
├── CyBlack/      6 internship sprints
├── detections/   Sigma rules from my findings
└── <project>/    each standalone project, added as it is documented
```

- [AltSchool](AltSchool/) — diploma projects: first-semester lab, Aviatrix ACE, Sophos, AWS honeytoken, EC2 bot, Paylink architecture, capstone investigation
- [CyBlack](CyBlack/) — internship sprints: threat intelligence, cloud security, human factor, GRC, ethical hacking, security operations (SOC)
- [detections](detections/) — Sigma detection rules

Each folder is a case study: what it was, what I did, evidence, findings, remediation.
