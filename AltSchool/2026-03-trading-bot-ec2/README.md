# Trading Bot on EC2 — 24/7 Deployment

**2 Mar 2026 · Personal project, documented during AltSchool**

Moved a trading bot onto an AWS EC2 instance (Ubuntu, eu-west-1) for
round-the-clock uptime. Honest framing: built mostly through the CLI,
learning as I went — the documentation is the cheat sheet I wrote so I
could repeat it.

Covered: instance sizing, SSH keypair with IP-restricted access, region
choice (latency to exchange servers), root-login hardening, and
key-based Git deployment with no stored credentials.

## Evidence
- [Bot integration documentation](evidence/Bot_integration.docx)
