# Ahmed Elsayed — IT Support, Infrastructure & Cybersecurity

<p align="center">
  <img src="./assets/portfolio-banner.svg" alt="Ahmed Elsayed — Application Support, IT Infrastructure and Cybersecurity" width="100%">
</p>

<p align="center">
  <a href="#technical-troubleshooting">Troubleshooting</a> · <a href="#featured-projects">Featured projects</a> · <a href="#technical-skills">Technical skills</a> · <a href="#professional-experience">Experience</a> · <a href="docs/technical-roadmap.md">Roadmap</a>
</p>

<p align="center"><a href="https://ahmedelsayed.ca/"><strong>Ahmed Elsayed — Personal Website &amp; Technical Portfolio</strong></a></p>

<p align="center"><a href="https://ca.linkedin.com/in/ahmed-elsayed-54b54214b">LinkedIn</a> · <a href="docs/project-catalog.md">Technical portfolio</a> · <a href="mailto:ahmed@ahmedelsayed.ca">ahmed@ahmedelsayed.ca</a></p>
<p align="center"><img src="https://komarev.com/ghpvc/?username=AhmedElsayed-Ai&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views"></p>


## About me

I am a Theatre Manager at Cineplex Entertainment and an Information Technology Professional diploma student at triOS College, specializing in infrastructure, cloud and cybersecurity. I combine first-level technical support and incident coordination in a business-critical environment with hands-on Windows, Linux, SQL Server and network administration labs.

I am a fast learner who adapts to unfamiliar platforms, investigates issues systematically, communicates clearly and follows through on verification and documentation.

**Career focus:** Application Support · IT Support · Systems Administration · IT Infrastructure · Cybersecurity Support

![Portfolio evidence: 9 published case studies, 5 cybersecurity lab VMs, 11 distinct PDF reports and 21 configured SQL Server alerts](./assets/portfolio-evidence.svg)

[**Evidence guide — 113 project files, 19 distinct screenshots/crops and 11 distinct PDFs**](docs/portfolio-evidence-guide.md) · [Full project catalog](docs/project-catalog.md)

## Technical troubleshooting

My approach is to identify the symptom and impact, collect evidence, isolate dependencies, apply a controlled change, validate the outcome and document or escalate remaining issues.

| Case | Investigation and outcome |
| --- | --- |
| **Application availability — Wazuh** | Investigated indexer corruption and dependency failures, preserved previous data and recovered service initialization. Dashboard access was reported restored; historical event recovery remains unverified. [Case study](https://github.com/AhmedElsayed-Ai/Wazuh-SIEM-Security-Monitoring-Lab#phase-2--dashboard-and-indexer-failure-investigation) |
| **Windows endpoint policy** | Traced the Marketing Lockdown GPO through configuration, OU link and resultant policy to the workstation Restrictions dialog. [Original screenshots](https://github.com/AhmedElsayed-Ai/Windows-Endpoint-Administration-IT-Support/blob/main/docs/group-policy-validation.md) |
| **Web service hardening — Apache** | Disabled HTTP TRACE and retested: HTTP 405 observed and the original scanner finding absent. [Retest report](https://github.com/AhmedElsayed-Ai/Enterprise-Cybersecurity-Assessment-Lab/blob/main/reports/Fedora_44_AFTER_OpenVAS.pdf) |
| **Monitoring connectivity — Wazuh** | Distinguished enrollment from agent transport; enrollment closed while transport remained reachable and two Windows agents were observed active. [Acceptance evidence](https://github.com/AhmedElsayed-Ai/Wazuh-SIEM-Security-Monitoring-Lab/blob/main/docs/service-acceptance.md) |
| **Vulnerability triage** | Compared report filters and detection confidence; documented remaining findings instead of treating a filtered summary as proof of security. [Validation matrix](https://github.com/AhmedElsayed-Ai/Enterprise-Cybersecurity-Assessment-Lab/blob/main/docs/independent-validation.md) |

These are documented academic lab cases, not production incident-resolution claims.

## Practical IT support resources

- [DNS and TCP connectivity troubleshooting — PowerShell utility and guide](https://github.com/AhmedElsayed-Ai/Windows-Endpoint-Administration-IT-Support/blob/main/docs/dns-tcp-troubleshooting.md): AI-assisted diagnostic reference, with Windows runtime validation pending.

[Read-only PowerShell IT support toolkit](https://github.com/AhmedElsayed-Ai/Windows-Endpoint-Administration-IT-Support/blob/main/docs/it-support-toolkit.md) — connectivity, disk space and service-status diagnostics, with usage and proposed validation checks.

[Daily IT Troubleshooting Tips — Week 1](https://github.com/AhmedElsayed-Ai/Windows-Endpoint-Administration-IT-Support/blob/main/docs/daily-it-troubleshooting-tips.md) — DNS, Active Directory, networking, PowerShell and SIEM diagnostic lessons.

## Featured projects

Six selected case studies most relevant to application support, systems administration and troubleshooting. Each links directly to the repository and its technical evidence.

| Project | Documented work | Evidence |
| --- | --- | --- |
| **[SQL Server Administration](https://github.com/AhmedElsayed-Ai/SQL-Server-Administration-Lab)**<br><sub>SQL Server 2025 · SSMS · T-SQL</sub> | 2 configured instances, 21 configured Agent alerts, recovery scripts and performance monitoring. | [Original reports & screenshots](https://github.com/AhmedElsayed-Ai/SQL-Server-Administration-Lab/blob/main/docs/published-evidence-index.md) |
| **[Windows Server Infrastructure](https://github.com/AhmedElsayed-Ai/Enterprise-Windows-Server-Infrastructure-Lab)**<br><sub>AD DS · DNS · DHCP · GPO · DFS · PKI</sub> | Two-server infrastructure, 50/50 DHCP failover configuration and deployment/storage services. | [Infrastructure runbook](https://github.com/AhmedElsayed-Ai/Enterprise-Windows-Server-Infrastructure-Lab/blob/main/docs/troubleshooting-runbook.md) |
| **[Windows Endpoint & IT Support](https://github.com/AhmedElsayed-Ai/Windows-Endpoint-Administration-IT-Support)**<br><sub>Active Directory · Group Policy · PowerShell · NTFS</sub> | 18 report exports and original GPO screenshots show policy configuration and the workstation restriction. | [GPO validation evidence](https://github.com/AhmedElsayed-Ai/Windows-Endpoint-Administration-IT-Support/blob/main/docs/group-policy-validation.md) |
| **[Cisco Network Infrastructure](https://github.com/AhmedElsayed-Ai/Cisco-Network-Infrastructure-Lab)**<br><sub>Cisco IOS · OSPF · VLANs · ACLs</sub> | Three saved simulations; reviewed routing, ACL direction and traffic paths. | [Network diagnostics](https://github.com/AhmedElsayed-Ai/Cisco-Network-Infrastructure-Lab/blob/main/docs/troubleshooting-runbook.md) |
| **[Wazuh SIEM & Service Recovery](https://github.com/AhmedElsayed-Ai/Wazuh-SIEM-Security-Monitoring-Lab)**<br><sub>Ubuntu · Wazuh · Linux · Bash</sub> | Indexer/dashboard recovery investigated; two Windows agents observed active. | [Service acceptance](https://github.com/AhmedElsayed-Ai/Wazuh-SIEM-Security-Monitoring-Lab/blob/main/docs/service-acceptance.md) |
| **[Enterprise Cybersecurity](https://github.com/AhmedElsayed-Ai/Enterprise-Cybersecurity-Assessment-Lab)**<br><sub>OpenVAS · Nmap · Zeek · Linux · Windows</sub> | 23 → 13 non-log scanner findings across four targets; eight PDF reports and scoped validation. | [Validation matrix](https://github.com/AhmedElsayed-Ai/Enterprise-Cybersecurity-Assessment-Lab/blob/main/docs/independent-validation.md) |

The reduction from 23 to 13 scanner findings is 43.5% fewer observed non-log findings, not measured business-risk reduction. The Wazuh autumn case overlaps with the enterprise cybersecurity lab; shared evidence is not counted twice. Database recovery and infrastructure failover acceptance tests are not claimed as completed.

### Additional projects

| Project | Focus |
| --- | --- |
| [Enterprise wireless infrastructure](https://github.com/AhmedElsayed-Ai/Enterprise-Wireless-Infrastructure-Design) | Wi-Fi 6E, 802.1X/RADIUS, five VLANs, design proposal and CAD 8,362 historical budget. |
| [Cybersecurity risk assessment](https://github.com/AhmedElsayed-Ai/Cybersecurity-Risk-Assessment) | Four-system risk register, Python scoring utility and proposed risk treatment. |
| [Self-hosted AI infrastructure](https://github.com/AhmedElsayed-Ai/Self-Hosted-AI-Infrastructure-Lab) | Ollama and Open WebUI, Linux service diagnostics and local inference; further runtime verification outstanding. |

**[Explore the complete illustrated project catalog](docs/project-catalog.md)**

## Technical skills

| Domain | Tools and practical training |
| --- | --- |
| IT & application support | First-level hardware/software troubleshooting, incident documentation, prioritization, escalation, user communication |
| Systems & identity | Windows 10/11, Windows Server 2022/2025, Active Directory, Group Policy, DNS, DHCP, SMB, NTFS, WinRM |
| Databases | SQL Server, SSMS, T-SQL, SQL Agent, maintenance, backup and recovery concepts, performance monitoring |
| Networking | TCP/IP, subnetting, Cisco IOS, routing, OSPF, VLANs, ACLs, Wi-Fi design |
| Linux & virtualization | Ubuntu, Fedora, Kali Linux, systemd, VMware, Hyper-V, VirtualBox |
| Security & monitoring | Wazuh, Zeek, Greenbone/OpenVAS, Nmap, Nikto, Lynis, testssl.sh, vulnerability assessment and hardening |
| Scripting | PowerShell, Bash, T-SQL; Python and JavaScript portfolio review utilities |
| Endpoint learning | Microsoft 365, Intune and Defender fundamentals |

## Professional experience

**Theatre Manager — Cineplex Entertainment · Greater Toronto Area · June 2024–Present**

- Provide first-level technical support for workplace systems, Vista POS, ticketing, payment devices, printers and digital cinema equipment.
- Document symptoms and troubleshooting steps, coordinate escalation with IT support and service vendors, and prioritize operational continuity.
- Communicate with employees and customers, train staff on systems and procedures, and support operational CCTV use and incident documentation.

## Education and development

**triOS College** — Information Technology Professional Diploma, Infrastructure, Cloud & Cybersecurity (in progress).

**Bachelor's degree** — Business Administration, Marketing.

Microsoft learning: Security Essentials, Enterprise Mobility + Security, Defender for Endpoint and Intune. CompTIA A+ exam preparation.

**Currently planning:** Genetec Security Center learning, PowerShell automation and further infrastructure acceptance testing. No hands-on Genetec experience or certification is claimed.

[View technical roadmap and planned acceptance criteria](docs/technical-roadmap.md)

## Portfolio standards

Academic and personal lab work is clearly distinguished from professional experience. Original evidence, curated excerpts, reconstructed diagrams, newly written utilities and proposed tests are labeled accordingly. Sensitive source material is withheld or redacted. See the [evidence and validation guide](docs/portfolio-evidence-guide.md) for scope and outstanding checks.

---

<p align="center"><strong>Build with purpose · Troubleshoot with evidence · Document with clarity</strong><br><a href="https://github.com/AhmedElsayed-Ai?tab=repositories">Browse all repositories</a></p>
