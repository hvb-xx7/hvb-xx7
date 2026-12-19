# Hichem Belguendouz

**Cybersecurity Engineer | SOC Analyst L2 | DFIR · Incident Response · Threat Hunting · Detection Engineering**

Investigating intrusions, reconstructing adversary activity, developing effective detections, and translating security findings into stronger defensive controls.

## About

My work focuses on understanding security incidents beyond the initial alert. I correlate endpoint,
identity, network and cloud telemetry to reconstruct attack timelines, identify adversary techniques,
determine the scope of a compromise and establish its root cause. The goal is not just to close the
incident, but to leave the organisation better able to detect, investigate and prevent the next one.

I came to security operations through network security. Building and hardening firewalls, IPS, NAC
and web proxies taught me how traffic and access controls behave in real environments, and that
experience is what I lean on whenever an investigation crosses the network layer. Today most of my
work is in cloud environments, and I study attacker tradecraft, mainly Active Directory attack paths,
to understand the behaviour behind an alert rather than its signature.

Master's degree in Networks & Information Systems. IEEE-published research on IoT malware classification.

## Areas of focus

**Incident response and DFIR**
- Scoping a compromise: affected assets and accounts, first malicious event, whether the attacker is still active
- Timeline reconstruction from correlated sources, from initial access to impact
- Evidence validation: confirming each finding against a second source before it goes into the timeline
- Windows event log and Sysmon analysis, memory analysis (Volatility), disk analysis (FTK Imager, Autopsy)
- Evidence preservation, chain of custody, and reporting for technical and management audiences

**Cloud and network security monitoring**
- Monitoring and investigating incidents in cloud environments
- Analysing firewall, WAF and network security telemetry alongside endpoint and identity data
- SIEM correlation and use-case development
- Reviewing cloud and network security controls and recommending improvements
- Incident response playbooks and runbooks, and improving how the team handles recurring incident types

**Threat hunting**
- Hypothesis-driven, intelligence-led and behaviour-based hunting
- Investigating suspicious authentication, privilege escalation, persistence and lateral movement
- Correlating endpoint, identity, network and cloud telemetry
- Mapping observed adversary behaviour to MITRE ATT&CK
- Converting validated hunting findings into production detection opportunities

**Detection engineering**
- Detection lifecycle: requirements, development, testing, deployment, tuning and continuous improvement
- Translating attacker TTPs into SIEM correlation logic and behavioural detections (Sigma, SPL)
- Reducing false positives by understanding the legitimate activity that resembles each technique
- Evaluating detection coverage and identifying telemetry gaps

**Threat intelligence**
- IOC enrichment and pivoting with MISP, VirusTotal, AbuseIPDB, AlienVault OTX and OSINT
- Using ATT&CK-mapped intelligence to decide what to hunt and what to detect first

**Security architecture and hardening**
- Reviewing network security designs and identifying control gaps
- Segmentation, firewall and IPS policy, NAC, proxy controls and centralised log collection
- Feeding incident findings back into design: which control would have prevented or exposed the attack

## Selected work

| Project | What it is |
| --- | --- |
| [Automation](https://github.com/hvb-xx7/Automation) | Python tools to check, watch and investigate Cisco routers and switches: weak-setting audit, detection of risky config changes (mapped to MITRE ATT&CK), and compromise triage with a timeline |
| [Digital-Forensics](https://github.com/hvb-xx7/Digital-Forensics) | DFIR workbench: an ELF triage tool for Linux/IoT malware, a read-only Windows live-response collector, a write-up template, and my digital forensics talk |
| [IoT-Malware-Classification-using-CNN](https://github.com/hvb-xx7/IoT-Malware-Classification-using-CNN) | My published research: ~89,000 IoT malware samples turned into grayscale images and classified into 9 families with CNNs (95 % with the lightweight model in the paper) |
| [Healthcare-IoT-Security](https://github.com/hvb-xx7/Healthcare-IoT-Security) | Implanted medical device security: a 2021 report, revisited with a threat model, ATT&CK for ICS mapping and what a SOC can monitor |

## Research and speaking

- **Static Classification of IoT Malware Using Grayscale Image Representation and Lightweight Convolutional Neural Networks**,
  CommNet'22, IEEE, December 2022. Author and presenter. [IEEE Xplore](https://ieeexplore.ieee.org/document/9993956)
- Mentor, TID: TechVerse Intelligence Day 2024, Active Directory attacks and defences
- Talk: digital forensics investigations, tools and techniques
- 200+ hours of training and study support (ISC2 CC, CompTIA Security+, CCNA, FortiGate)

## Education

- **Master's degree, Networks & Information Systems**, University of Oran 1 Ahmed Ben Bella (2020 – 2022).
  Thesis: *Static Detection of IoT Malware Using Deep Learning*
- **Bachelor's degree, Computer Science**, University of Oran 1 Ahmed Ben Bella (2017 – 2020)

## Certifications

| Domain | Certifications |
| --- | --- |
| Defensive and intelligence | ISC2 Certified in Cybersecurity · Foundation Threat Intelligence Analyst (arcX) · Purple Teaming Fundamentals |
| Offensive | Certified Red Team Professional (CRTP) · eJPT |
| Network security | CNSP · CCNA Routing & Switching · Fortinet NSE 1–3 |
| Governance | ISO/IEC 27001:2022 Lead Auditor · ISO/IEC 27034 Lead Application Security Implementer |
| In progress | **CISSP · eCIR · eCTHP** |

## Tools

| Area | Tools |
| --- | --- |
| SIEM and EDR | Splunk (SPL), Wazuh, ELK, Microsoft Defender, ESET |
| DFIR | Sysmon, Volatility, FTK Imager, Autopsy, Wireshark |
| Threat intelligence | MISP, VirusTotal, AbuseIPDB, AlienVault OTX, Shodan |
| Detection | Sigma, MITRE ATT&CK |
| Network security | FortiGate, Cisco ASA/Firepower, Cisco ISE, F5 BIG-IP, web proxy |
| Scripting | Python, PowerShell, Bash |

## Community

- Chapter Lead and Technical Mentor, **OWASP Algiers** (2023 – 2026): webinars and workshops
- Active contributor, **Cloud Security Alliance Algiers** (2024 – 2026): cloud security awareness
- [OWASP Algiers on YouTube](https://youtube.com/@OWASP.Algiers) · [My YouTube channel](https://youtube.com/@hichem.belguendouz)

## Contact

[LinkedIn](https://www.linkedin.com/in/hvb-xx7)
