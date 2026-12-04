# VAPTOR AI Pentest GPT

AI-powered vulnerability assessment, penetration testing and on-premise SIEM/SOC platform by Cyber Watchdogs.

https://vaptgpt.com

---

## Overview

VAPTOR automates the full penetration testing lifecycle in one desktop application. An assessment runs from host discovery through exploit verification and traffic analysis to an AI-assisted report.

VAPTOR runs a structured, phase-based assessment across the whole attack surface of a target network: network topology, open services, web applications, authentication mechanisms, database endpoints, firewall posture and live traffic. Each phase adds its findings to a shared evidence store, and the evidence is compiled into a comprehensive, tamper-evident report. A report can be regenerated at any time to include observations made after the scan, so it stays current instead of capturing a single moment.

Alongside testing, VAPTOR includes a built-in SIEM and SOC workflow. It collects logs from endpoints, servers and network devices, detects attacks, and manages alerts and incident cases, all on the appliance inside the customer's network. Exposure (what could happen) and attack activity (what is happening) are seen, prioritised and handled in one console, and no logs are sent to the cloud.

VAPTOR is lightweight. It runs on standard workstations and on ARM-based embedded hardware, so it suits field deployments as well as dedicated security operations environments.

---

## Capabilities

### Network
- TCP/UDP port scanning across all 65,535 ports
- Service and version fingerprinting
- OS detection and banner grabbing
- Live host discovery
- Firewall rule enumeration and bypass probing

### Web applications
- OWASP Top 10 coverage through active and passive scanning
- Passive analysis during crawling, for logic flaws and information leakage
- SQL injection detection and exploitation verification
- Authentication weakness testing (default credentials, auth bypass)
- API endpoint enumeration and abuse testing

### Exploit verification
- Safe, controlled confirmation of discovered vulnerabilities
- Mapping of CVEs to known exploits
- Verification of credential-based exploits

### Intelligence and enrichment
- CVE lookup and severity scoring
- Threat intelligence from IP and file-hash reputation
- WAF fingerprinting and virtual-host discovery
- WHOIS and passive OSINT correlation
- MITRE ATT&CK technique mapping

### Network traffic analysis
- Live packet capture scoped to each assessment
- Interception and inspection of SSL/TLS traffic
- Detection of exposed credentials and session tokens
- A packet capture archive for each assessment

### AI-assisted triage
- Severity placed in context against the discovered assets
- Remediation guidance in plain language
- Risk narratives for executive and technical readers
- Multi-provider AI with automatic fallback, so analysis is always available

### Reporting
- Executive security posture report
- Detailed technical findings report
- Assessment certificate
- Risk scoring and grading for each organisation and device
- Reports regenerate on demand to include new findings
- Observed attack activity per asset (last 30 days) when SIEM data is available

### SIEM: log management and threat detection
- On-premise collection, storage and search: logs never leave the appliance unless an export is configured
- Windows and Linux endpoint agents (Security log, Sysmon, Microsoft Defender, PowerShell, journald, auditd, auth.log), deployed from the web UI with single-use activation
- Syslog and CEF from firewalls, switches and servers over UDP, TCP or TLS, plus Suricata IDS alerts
- Log Explorer with search, filters and a timeline, linked to assets and findings
- Sigma-format detection rules tagged with MITRE ATT&CK, tunable per organisation, with custom rules and exceptions
- Correlation with vulnerability findings: alerts on assets with a matching open vulnerability are raised in priority
- ATT&CK coverage view comparing exposed techniques with detected techniques
- Retention and disk quotas per organisation

### SOC: alerts, cases and reporting
- Priority-ordered alert queue with deduplication, suppression, acknowledgement, assignment and escalation
- Notifications by email, Slack, Microsoft Teams and webhook
- Incident cases with response and resolution SLAs, tasks, timeline, evidence uploads (SHA-256 verified) and a POPIA section 22 breach flag
- Cases linked to remediation, showing related attack activity before and after a fix
- Monthly SOC report per organisation (HTML and PDF): alerts, cases, SLA performance, ATT&CK exposure versus coverage, compliance evidence (ISO 27001 A.8.15/A.8.16, PCI DSS 10, POPIA)
- Multi-tenant SOC Overview for MSPs and MSSPs; the MSP portal receives counts only, never log content
- Export to existing SIEMs: Splunk (HEC), Microsoft Sentinel, Elastic/OpenSearch and syslog/CEF over TLS, with per-destination filters and resume after outages

---

## Security

- Role-based access control for operators, administrators and SOC roles (SOC lead, SOC analyst, MSSP administrator, customer viewer)
- Multi-factor authentication and an audit trail of every sign-in and change
- Strict tenant isolation: users see only the organisations assigned to them
- Endpoint agents connect over TLS pinned to the appliance's own certificate authority, and can be suspended or revoked
- No plaintext credentials are stored
- Sensitive data is redacted from logs
- Each assessment is isolated from every other assessment
- Results are written reliably and recover from failures

---

## Standards

VAPTOR's AI features are developed in alignment with ETSI EN 304 223, the European standard for AI cybersecurity. The alignment covers transparency, evidence provenance and auditability.

---

## License

VAPTOR is proprietary software by Cyber Watchdogs. All rights reserved.
