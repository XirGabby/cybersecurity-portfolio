# Detection rules (Sigma)

Sigma rules written from my own findings — Vuln Bank frontend pentest
(CyBlack Sprint 2) and SOC alert work (Sprint 1). SigmaHQ format, so
they convert to Splunk, Wazuh and other SIEMs with `sigma-cli`.

| Rule | From | Level |
|---|---|---|
| [web_xss_attempt.yml](web_xss_attempt.yml) | Stored XSS finding, Vuln Bank frontend | high |
| [web_jwt_in_url.yml](web_jwt_in_url.yml) | JWT/session handling finding | medium |
| [web_negative_amount_transaction.yml](web_negative_amount_transaction.yml) | Transaction-logic finding (negative amounts) | high |
| [web_login_failure_burst.yml](web_login_failure_burst.yml) | Suspicious sign-ins / password-spray triage, SOC sprint | medium |

Honest scope: these detect *attempts in web-server logs*. They are a
starting point to tune against your own traffic — field names
(`cs-uri-query`, `cs-method`, `sc-status`) follow common web-log
schemas and may need mapping in your SIEM. The login rule needs a
count threshold in your correlation layer; Sigma matches single events.

Clickjacking (also a Vuln Bank finding) is not a log-detection problem —
it is fixed with `X-Frame-Options` / CSP `frame-ancestors`, so no rule
is faked for it here.
