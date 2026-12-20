# Top 15 Cybersecurity Threats

> A practical, defense-focused guide to major cyber threats, real-world examples, business impacts, and mitigation strategies.

## Overview

This repository helps IT help desk teams, SOC analysts, administrators, developers, and cybersecurity learners recognize common attack patterns and strengthen defensive controls. The numbering follows the accompanying *Top 15 Cybersecurity Threats* infographic; it is **not** a measured risk ranking.

**Each topic includes:** an overview, real-world context, a practical example, prevention guidance, and relevant security tools.

## Table of Contents

1. [Ransomware Attacks](#1-ransomware-attacks)
2. [Internet of Things (IoT) Vulnerabilities](#2-internet-of-things-iot-vulnerabilities)
3. [Social Engineering and Phishing Attacks](#3-social-engineering-and-phishing-attacks)
4. [Supply Chain Attacks](#4-supply-chain-attacks)
5. [AI-Powered Cyber Threats](#5-aipowered-cyber-threats)
6. [Advanced Persistent Threats (APTs)](#6-advanced-persistent-threats-apts)
7. [Zero-Day Exploits](#7-zeroday-exploits)
8. [Cloud Security Risks](#8-cloud-security-risks)
9. [Mobile Malware and Vulnerabilities](#9-mobile-malware-and-vulnerabilities)
10. [Insider Threats](#10-insider-threats)
11. [Artificial Intelligence (AI) Misuse](#11-artificial-intelligence-ai-misuse)
12. [Data Breaches and Privacy Violations](#12-data-breaches-and-privacy-violations)
13. [Advanced Phishing Techniques](#13-advanced-phishing-techniques)
14. [Nation-State Cyber Attacks](#14-nationstate-cyber-attacks)
15. [Cryptocurrency-Related Threats](#15-cryptocurrencyrelated-threats)
16. [Security Best Practices](#security-best-practices)
17. [Reference Resources](#reference-resources)
18. [Contributing](#contributing)
19. [Disclaimer](#disclaimer)

---

## 1. Ransomware Attacks

### Overview
Malware that encrypts systems or steals data to extort victims.

### Real-World Context
WannaCry (2017) exploited vulnerable Windows SMB systems and disrupted organizations worldwide.

### Practical Example
> An employee opens a malicious invoice attachment, and shared business files become encrypted.

### Prevention and Mitigation
- Keep offline or immutable backups.
- patch systems.
- use MFA and EDR.
- segment networks.

### Relevant Tools
Microsoft Defender for Endpoint, Veeam.

---

## 2. Internet of Things (IoT) Vulnerabilities

### Overview
Weak credentials, outdated firmware, and exposed services can make connected devices entry points.

### Real-World Context
The Mirai botnet (2016) compromised IoT devices with weak or default credentials to launch DDoS attacks.

### Practical Example
> An IP camera with its default password is taken over and enrolled in a botnet.

### Prevention and Mitigation
- Change default credentials.
- update firmware.
- isolate IoT VLANs.
- restrict management access.

### Relevant Tools
Microsoft Defender for IoT, Armis.

---

## 3. Social Engineering and Phishing Attacks

### Overview
Attackers manipulate people into revealing information or taking unsafe actions.

### Real-World Context
Business email compromise campaigns frequently impersonate trusted colleagues or vendors to redirect payments.

### Practical Example
> A fake Microsoft 365 password-expiration email links to a credential-harvesting page.

### Prevention and Mitigation
- Train staff.
- verify requests independently.
- use phishing-resistant MFA.
- configure SPF, DKIM and DMARC.

### Relevant Tools
Microsoft Defender for Office 365, Proofpoint.

---

## 4. Supply Chain Attacks

### Overview
A trusted supplier, dependency, or software distribution channel becomes a route into customer environments.

### Real-World Context
The SolarWinds Orion compromise (2020) distributed malicious code through trusted software updates.

### Practical Example
> A compromised vendor update introduces malicious code into a customer network.

### Prevention and Mitigation
- Review vendor access.
- verify software integrity.
- track dependencies and SBOMs.
- monitor third-party activity.

### Relevant Tools
GitHub Dependabot, Snyk.

---

## 5. AI-Powered Cyber Threats

### Overview
Attackers use AI to scale impersonation, phishing, reconnaissance, or deception.

### Real-World Context
A 2024 Hong Kong deepfake video-conference fraud was reported to have led to transfers of approximately HK$200 million.

### Practical Example
> A synthetic voice mimicking a finance executive requests an urgent bank transfer.

### Prevention and Mitigation
- Use out-of-band verification.
- require dual approvals for payments.
- monitor suspicious sign-ins.

### Relevant Tools
Microsoft Defender XDR, Microsoft Entra ID Protection.

---

## 6. Advanced Persistent Threats (APTs)

### Overview
Targeted intrusions seek sustained access for espionage or strategic objectives.

### Real-World Context
APT29 has been publicly associated with cyber espionage campaigns targeting government and other organizations.

### Practical Example
> A targeted phishing compromise is followed by quiet credential theft and long-term data collection.

### Prevention and Mitigation
- Apply Zero Trust.
- monitor privileged access.
- deploy EDR/XDR.
- hunt for lateral movement.

### Relevant Tools
Microsoft Sentinel, MITRE ATT&CK.

---

## 7. Zero-Day Exploits

### Overview
Attackers exploit vulnerabilities before effective fixes are available or widely deployed.

### Real-World Context
The 2023 MOVEit Transfer exploitation campaign involved a previously unknown vulnerability and widespread data theft.

### Practical Example
> An internet-facing file transfer application is exploited before its administrator can patch it.

### Prevention and Mitigation
- Reduce exposed services.
- monitor vendor advisories.
- use compensating controls.
- prioritize urgent patches.

### Relevant Tools
Tenable Nessus, CISA KEV Catalog.

---

## 8. Cloud Security Risks

### Overview
Misconfigurations, excessive permissions, leaked secrets, and insecure APIs expose cloud workloads.

### Real-World Context
Publicly accessible cloud storage is a recurring cause of accidental information exposure.

### Practical Example
> A misconfigured Amazon S3 bucket exposes confidential customer documents.

### Prevention and Mitigation
- Enforce least privilege.
- audit IAM and storage.
- encrypt data.
- centralize cloud logs.

### Relevant Tools
Microsoft Defender for Cloud, AWS Security Hub.

---

## 9. Mobile Malware and Vulnerabilities

### Overview
Malicious apps, spyware, and unpatched mobile operating systems threaten device and enterprise data.

### Real-World Context
Pegasus spyware has been associated with targeted surveillance of mobile devices.

### Practical Example
> An employee installs an untrusted app that requests access to messages and sensitive files.

### Prevention and Mitigation
- Use MDM.
- update devices.
- restrict app sources and permissions.
- enable device encryption.

### Relevant Tools
Microsoft Intune, Lookout.

---

## 10. Insider Threats

### Overview
Authorized users may intentionally or accidentally expose sensitive information; accounts can also be hijacked.

### Real-World Context
Insider incidents can involve unauthorized copying of customer data or negligent sharing.

### Practical Example
> A departing employee copies confidential customer records to personal storage.

### Prevention and Mitigation
- Apply RBAC.
- use DLP.
- review access.
- monitor sensitive actions.
- promptly offboard users.

### Relevant Tools
Microsoft Purview Insider Risk Management, Varonis.

---

## 11. Artificial Intelligence (AI) Misuse

### Overview
Unsafe use of AI tools can disclose confidential data, amplify misinformation, or trigger unauthorized actions.

### Real-World Context
Prompt injection and sensitive-data disclosure are recognized risks in AI-enabled workflows.

### Practical Example
> An employee pastes private customer records into an unapproved public AI chatbot.

### Prevention and Mitigation
- Create an AI usage policy.
- classify data.
- restrict unapproved AI tools.
- review agent permissions.

### Relevant Tools
Microsoft Purview, Microsoft Defender for Cloud Apps.

---

## 12. Data Breaches and Privacy Violations

### Overview
Unauthorized access or disclosure exposes personal, financial, or business information.

### Real-World Context
The Equifax breach (2017) involved exploitation of an unpatched Apache Struts vulnerability and affected approximately 147 million people.

### Practical Example
> An insecure web application exposes a customer database.

### Prevention and Mitigation
- Encrypt data.
- patch applications.
- enforce access controls.
- monitor databases.
- use DLP.

### Relevant Tools
Microsoft Purview, IBM Guardium.

---

## 13. Advanced Phishing Techniques

### Overview
Sophisticated phishing may target authentication sessions, OAuth consent, QR codes, or MFA workflows.

### Real-World Context
Adversary-in-the-middle phishing can steal session tokens even when some forms of MFA are enabled.

### Practical Example
> An employee scans a QR code from a fake policy notice and enters credentials on a fraudulent site.

### Prevention and Mitigation
- Use FIDO2/passkeys.
- enforce Conditional Access.
- review OAuth grants.
- investigate unexpected MFA prompts.

### Relevant Tools
Microsoft Entra ID Protection, YubiKey.

---

## 14. Nation-State Cyber Attacks

### Overview
Government-linked operations may seek espionage, disruption, sabotage, or strategic advantage.

### Real-World Context
NotPetya (2017) caused destructive disruption globally and was publicly attributed by governments to the Russian military.

### Practical Example
> A threat actor targets an energy provider to gain intelligence or disrupt operations.

### Prevention and Mitigation
- Segment IT/OT.
- use threat intelligence.
- rehearse incident response.
- secure privileged accounts.

### Relevant Tools
Microsoft Sentinel, Mandiant Threat Intelligence.

---

## 15. Cryptocurrency-Related Threats

### Overview
Wallet theft, cryptojacking, exchange compromise, scams, and smart-contract flaws threaten digital assets.

### Real-World Context
The Ronin Network attack (2022) involved compromised validator keys and theft of digital assets valued at roughly $600 million at the time.

### Practical Example
> A malicious browser extension attempts to steal a wallet recovery phrase.

### Prevention and Mitigation
- Protect private keys.
- use hardware wallets.
- review smart contracts.
- monitor abnormal resource usage.

### Relevant Tools
Trezor, Chainalysis, Slither.

---

## Security Best Practices

| Area | Recommended Controls |
| --- | --- |
| Identity | Phishing-resistant MFA, least privilege, access reviews |
| Endpoints | EDR, timely patching, secure configurations |
| Network | Segmentation, traffic monitoring, restricted remote access |
| Cloud | IAM reviews, configuration auditing, centralized logs |
| Data | Encryption, DLP, tested offline or immutable backups |
| People | Phishing awareness, payment verification, incident reporting |
| Response | Documented playbooks, tabletop exercises, recovery testing |

## Reference Resources

- [MITRE ATT&CK](https://attack.mitre.org/) — adversary tactics and techniques.
- [CISA](https://www.cisa.gov/) — advisories and defensive guidance.
- [CISA Known Exploited Vulnerabilities](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — vulnerabilities observed in exploitation.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — cybersecurity risk management.
- [National Vulnerability Database](https://nvd.nist.gov/) — vulnerability records.
- [OWASP](https://owasp.org/) — application security guidance.
- [Microsoft Security Response Center](https://msrc.microsoft.com/) — Microsoft vulnerability disclosures.

## Contributing

Contributions that improve accuracy, examples, defensive guidance, or references are welcome.

1. Fork this repository.
2. Create a descriptive branch.
3. Make your changes and cite authoritative sources for incident-specific claims.
4. Open a pull request describing the changes.

## Disclaimer

This repository is for cybersecurity education and authorized defensive activities only. Examples are simplified for learning and should not be treated as complete incident reports. Security testing must be performed only with explicit authorization.

## Author

**Xitiz Basnet**  
Assistant Manager | IT Help Desk  
Kathmandu, Nepal

---

If this resource is useful, consider starring the repository and sharing it with your IT or security team.
