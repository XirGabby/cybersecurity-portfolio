# Gabby — Cyber Security Portfolio

Cyber security diploma, AltSchool Africa. Internship sprints at Cyblack:
threat intelligence, cloud network security, security policy, web
penetration testing, phishing analysis.

[LinkedIn](https://www.linkedin.com/in/xirgabby) · [@xirgabby](https://github.com/XirGabby)

## Cyblack sprints

All sprint reports live in [`cyblack-sprints/`](cyblack-sprints/), one folder per sprint.

### Sprint index

| Sprint | Area | Reports |
| --- | --- | --- |
| 01 | Threat intelligence | [Report](cyblack-sprints/sprint-01-threat-intelligence/threat-intelligence-report.docx) · [Individual report](cyblack-sprints/sprint-01-threat-intelligence/individual-report.pdf) |
| 02 | Cloud security — Azure Firewall | [Lab report](cyblack-sprints/sprint-02-cloud-security/azure-firewall-lab-report.pdf) · [Individual report](cyblack-sprints/sprint-02-cloud-security/individual-report.docx) |
| — | Completed under NDA | Details withheld |
| 04 | GRC — cryptography & key management policy | [SF-POL-010 policy](cyblack-sprints/sprint-04-grc-cryptography-policy/SF-POL-010-cryptography-and-key-management-policy.docx) · [Individual report](cyblack-sprints/sprint-04-grc-cryptography-policy/individual-report.pdf) |
| 05 | Vuln Bank penetration test (frontend) | [Test report](cyblack-sprints/sprint-05-vuln-bank-pentest/vuln-bank-frontend-penetration-test-report.pdf) · [Individual report](cyblack-sprints/sprint-05-vuln-bank-pentest/individual-report.pdf) |
| 06 | Email / phishing analysis *(in progress)* | [Analysis report](cyblack-sprints/sprint-06-email-analysis/email-analysis-report.pdf) |

## What I did

**Sprint 01 — Threat intelligence.** Deployed OpenCTI in Docker on an
Ubuntu VM, connected AlienVault OTX feeds, and investigated threats
relevant to a Nigerian fintech — following a lead from BOATBEAM malware
to the BREEZE COMET actor and mapping behaviour to MITRE ATT&CK
(T1110.003, T1566.004, T1219.002, T1078).

**Sprint 02 — Cloud security.** Deployed Azure Firewall from an ARM
template after removing a hard-coded password and fixing VM size,
firewall SKU and public IP errors. Routed workload subnet traffic
through the firewall with a custom route table, an application rule for
bing.com and a network rule for DNS. Verified from the workload VM via
jump host: bing.com reachable, microsoft.com blocked. Deployed is not
the same as correct — test the actual traffic.

**Sprint 04 — Security policy.** Authored SF-POL-010, a cryptography
and key management policy for a fictional fintech: AES-256 at rest,
TLS 1.2+ in transit, prohibited weak algorithms, KMS/HSM key lifecycle,
dual control, rotation and revocation, certificate expiry checks.
ISO/IEC 27002:2022, NDPA 2023, PCI DSS v4.0.1 and CBN requirements as
alignment targets — alignment, not claimed compliance.

**Sprint 05 — Penetration testing.** Frontend tester, Team 2, on Vuln
Bank in an authorised lab with my own test accounts, following OWASP
WSTG, NIST SP 800-115 and PTES. Five findings confirmed personally:
stored XSS via the transfer description (High), a login JWT in
localStorage still valid after logout (High), negative transfer amounts
accepted, a transfer to a nonexistent account debited and marked
successful, and missing framing protection. Suspected backend issues
were handed to the backend testers unexploited. Team total: 53 findings;
co-presented the results to management.

**Sprint 06 — Email analysis (current).** Five reported emails reviewed
through raw headers, SPF/DKIM/DMARC, URL and redirect inspection,
VirusTotal and URLScan. One assessed likely legitimate, four suspicious
— including an Adobe impersonation attempt and a URL linked to NJRAT
detections. Individual report in progress.

## Skills

- **Security testing** — manual web/frontend penetration testing, OWASP WSTG
- **Threat intelligence** — OpenCTI, AlienVault OTX, MITRE ATT&CK,
  phishing and email header analysis, SPF/DKIM/DMARC, VirusTotal, URLScan
- **Cloud & policy** — Azure Firewall and network controls, security
  policy writing, cryptography and key management, ISO/IEC 27002
- **Programming** — TypeScript, JavaScript, Python
- **Tools** — Docker, Git and GitHub, browser developer tools

---

*New milestones are added here as they land.*
