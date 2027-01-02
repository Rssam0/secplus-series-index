# Security+ SY0-701 study notes, day 1 to day 39

These are study notes I wrote while learning the material for CompTIA Security+ (SY0-701). They are not proof of proficiency and they are not an exam pass. Each repo stands on its own, so any one of them can be read without the others.

Day 1 was 25 November 2026 and day 39 was 2 January 2027, one repo per day. The series ends at day 39 and no further days are added.

| Day | Topic | Repo |
| --- | --- | --- |
| 1 | Linux file permissions, cheat sheet and troubleshooting checklist | [linux-permissions-cheatsheet](https://github.com/Rssam0/linux-permissions-cheatsheet) |
| 2 | Summarising Windows failed logons (event 4625) with PowerShell | [windows-4625-logon-parser](https://github.com/Rssam0/windows-4625-logon-parser) |
| 3 | Finding a DNS lookup and the TCP handshake in Wireshark | [wireshark-dns-tcp-handshake](https://github.com/Rssam0/wireshark-dns-tcp-handshake) |
| 4 | Scoring password strength and saying why | [password-strength-checker](https://github.com/Rssam0/password-strength-checker) |
| 5 | Phishing red flags checklist, with one made-up email | [phishing-red-flags](https://github.com/Rssam0/phishing-red-flags) |
| 6 | Planning a VirtualBox home lab | [home-lab-notes](https://github.com/Rssam0/home-lab-notes) |
| 7 | A tiny port scanner, localhost only | [localhost-port-scanner](https://github.com/Rssam0/localhost-port-scanner) |
| 8 | Flagging brute force, fail-then-success and slow guessing in auth.log | [failed-login-detector](https://github.com/Rssam0/failed-login-detector) |
| 9 | A tripwire-style file integrity checker | [file-integrity-checker](https://github.com/Rssam0/file-integrity-checker) |
| 10 | Auditing sshd_config for weak settings, with a why and a fix each | [sshd-config-auditor](https://github.com/Rssam0/sshd-config-auditor) |
| 11 | Spotting path traversal, SQLi probes and scanner traffic in web logs | [web-log-attack-scanner](https://github.com/Rssam0/web-log-attack-scanner) |
| 12 | Auditing risky iptables rules | [firewall-rules-auditor](https://github.com/Rssam0/firewall-rules-auditor) |
| 13 | Finding and decoding base64 blobs to catch hidden commands | [b64-command-decoder](https://github.com/Rssam0/b64-command-decoder) |
| 14 | Matching a threat intel list against logs | [ioc-matcher](https://github.com/Rssam0/ioc-matcher) |
| 15 | The CIA triad | [secplus-cia-triad](https://github.com/Rssam0/secplus-cia-triad) |
| 16 | Threat actor types | [secplus-threat-actors](https://github.com/Rssam0/secplus-threat-actors) |
| 17 | Social engineering techniques, pretexting, vishing, tailgating | [secplus-social-engineering](https://github.com/Rssam0/secplus-social-engineering) |
| 18 | Malware types, virus to rootkit | [secplus-malware-types](https://github.com/Rssam0/secplus-malware-types) |
| 19 | Vulnerability types, scanning, CVSS and prioritising what to fix | [secplus-vulnerabilities](https://github.com/Rssam0/secplus-vulnerabilities) |
| 20 | Symmetric vs asymmetric encryption, hashing, salting, signatures | [secplus-encryption-hashing](https://github.com/Rssam0/secplus-encryption-hashing) |
| 21 | Identity and access management notes | [secplus-iam](https://github.com/Rssam0/secplus-iam) |
| 22 | Network security: firewalls, segmentation, zero trust, ports | [secplus-network-security](https://github.com/Rssam0/secplus-network-security) |
| 23 | Network attacks and the defences that stop them | [secplus-network-attacks](https://github.com/Rssam0/secplus-network-attacks) |
| 24 | Cloud and virtualisation security, through three incidents | [secplus-cloud-security](https://github.com/Rssam0/secplus-cloud-security) |
| 25 | Incident response and digital forensics | [secplus-incident-response](https://github.com/Rssam0/secplus-incident-response) |
| 26 | Monitoring, logging and detection, following one alert | [secplus-monitoring-detection](https://github.com/Rssam0/secplus-monitoring-detection) |
| 27 | Risk management, filling in a risk register row | [secplus-risk-management](https://github.com/Rssam0/secplus-risk-management) |
| 28 | Governance, policy and data protection | [secplus-governance-data](https://github.com/Rssam0/secplus-governance-data) |
| 29 | Asset management and change control, from ticket to rollback | [secplus-asset-change-control](https://github.com/Rssam0/secplus-asset-change-control) |
| 30 | Applied cryptography, what happens in an HTTPS login | [secplus-crypto-in-practice](https://github.com/Rssam0/secplus-crypto-in-practice) |
| 31 | Physical security controls, layer by layer | [secplus-physical-security](https://github.com/Rssam0/secplus-physical-security) |
| 32 | Resilience and recovery: backups, DR sites, RTO and RPO | [secplus-resilience-recovery](https://github.com/Rssam0/secplus-resilience-recovery) |
| 33 | Application attacks: injection, XSS, CSRF, buffer overflow, traversal | [secplus-app-attacks](https://github.com/Rssam0/secplus-app-attacks) |
| 34 | Endpoint hardening and the vulnerability management loop | [secplus-endpoint-patching](https://github.com/Rssam0/secplus-endpoint-patching) |
| 35 | Third-party and supply chain risk, from due diligence to offboarding | [secplus-third-party-risk](https://github.com/Rssam0/secplus-third-party-risk) |
| 36 | ICS, SCADA, embedded and IoT security | [secplus-ot-iot-security](https://github.com/Rssam0/secplus-ot-iot-security) |
| 37 | Automation, orchestration and mobile device management | [secplus-automation-mobile](https://github.com/Rssam0/secplus-automation-mobile) |
| 38 | Audits, security awareness and privacy | [secplus-audit-awareness](https://github.com/Rssam0/secplus-audit-awareness) |
| 39 | Five-domain review, closing the series | [secplus-exam-review](https://github.com/Rssam0/secplus-exam-review) |

## Reading notes

- Most days have a README plus one supporting file, usually a checklist, a map or a set of notes.
- The first two weeks are small Python and PowerShell scripts rather than write-ups, because that is what I was learning at the time.
- Any log lines, IP addresses, users, companies or numbers in these repos are made up for the example, and each repo says so where it matters.
- Nothing here is a claim of certification, and none of it is a finished answer. Corrections are welcome.
