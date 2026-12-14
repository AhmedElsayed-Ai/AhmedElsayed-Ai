<p align="center">
  <img src="./assets/portfolio-banner.svg" alt="Ahmed Elsayed — IT Infrastructure, Cybersecurity and Application Support" width="100%">
</p>

<p align="center">
  <strong>Technical Troubleshooting · Application Support · IT Infrastructure &amp; Cybersecurity</strong><br>
  Theatre Manager at Cineplex Entertainment · IT Infrastructure, Cloud & Cybersecurity student at triOS College
</p>

<p align="center">
  <a href="#technical-troubleshooting--problem-solving">Troubleshooting</a> &nbsp;·&nbsp;
  <a href="#featured-technical-projects">Projects</a> &nbsp;·&nbsp;
  <a href="#technical-toolkit">Technical Skills</a> &nbsp;·&nbsp;
  <a href="#professional-experience">Experience</a> &nbsp;·&nbsp;
  <a href="#education--professional-development">Education</a>
</p>

---

## Portfolio at a glance

![Portfolio evidence: 9 published case studies, 5 cybersecurity lab virtual machines, 11 distinct PDF reports and 21 configured SQL Server alerts](./assets/portfolio-evidence.svg)

These figures describe documented academic and personal lab work. The autumn Wazuh case study overlaps with the enterprise cybersecurity lab; overlapping reports and virtual machines are not counted twice.

**[Portfolio evidence guide — languages, original artifacts and validation status](docs/portfolio-evidence-guide.md)**

## Technical troubleshooting & problem solving

**My core focus: diagnose the cause, restore the required service, verify the outcome and document the evidence.**

The following cases demonstrate troubleshooting in academic lab environments. My professional experience complements these cases through first-level operational support and escalation in a business-critical cinema environment.

| Problem encountered | Investigation and action | Verified or reported outcome |
| --- | --- | --- |
| Wazuh dashboard unavailable; indexer startup failure | Investigated service dependencies, startup logs and index corruption; preserved previous index data; recovered indexer startup and security initialization | Dashboard access reported restored; two Windows agents observed Active. Historical event-data recovery was not verified. |
| Zeek command unavailable on Fedora | Investigated the installed monitoring environment and used the systemd-managed Zeek service | Service documented active/enabled; full log analysis not independently verified. |
| Apache HTTP TRACE exposure | Reviewed web-server configuration, disabled TRACE, checked configuration and repeated HTTP and scanner validation | HTTP 405 observed; original TRACE finding absent in retest. |
| Wazuh enrollment exposure | Distinguished enrollment from agent transport, disabled unnecessary enrollment and checked service reachability and agent state | Enrollment port closed; agent transport remained reachable; original finding absent in retest. |
| Conflicting OpenVAS report summaries | Examined report filters, severity and detection confidence instead of treating a filtered summary as proof of security | Identified remaining findings and documented validation limits. |

**Windows infrastructure troubleshooting:** [Windows Server case study](https://github.com/AhmedElsayed-Ai/Enterprise-Windows-Server-Infrastructure-Lab) documents WINS communication failures and gaps in WSUS synchronization evidence, with a proposed diagnostic runbook; resolution is not claimed.

**Endpoint support:** [Windows endpoint case study](https://github.com/AhmedElsayed-Ai/Windows-Endpoint-Administration-IT-Support) documents applied user/computer policies, access controls and disabled DC firewall profiles. [Original GPO validation evidence](https://github.com/AhmedElsayed-Ai/Windows-Endpoint-Administration-IT-Support/blob/main/docs/group-policy-validation.md) traces configuration, OU linkage, RSoP and the workstation restriction dialog; seven additional diagnostic scenarios are proposed.

**Network troubleshooting:** [Cisco case study](https://github.com/AhmedElsayed-Ai/Cisco-Network-Infrastructure-Lab) reviews original configurations and analyzes ACL direction, OSPF and VLAN forwarding paths with explicit validation limits.

**Wireless troubleshooting:** [Enterprise wireless design](https://github.com/AhmedElsayed-Ai/Enterprise-Wireless-Infrastructure-Design) includes proposed diagnostic and acceptance procedures for RADIUS, DHCP, RF coverage, roaming, QoS and guest access. These are design-stage scenarios, not executed support incidents.

**Database troubleshooting and recovery practice:** the SQL Server lab includes service and performance monitoring, backup/restore test scripts, integrity checks and alert configuration. The available evidence establishes the configuration and scripts, not successful execution of every recovery or alert scenario.

### Troubleshooting workflow

```mermaid
flowchart TD
    A["Identify symptom and business impact"] --> B["Collect logs, configuration and service status"]
    B --> C["Isolate the affected component or dependency"]
    C --> D["Protect data and plan a controlled change"]
    D --> E["Implement correction"]
    E --> F["Verify functionality and retest"]
    F --> G["Document outcome, limitations and escalation"]
```

**Read the evidence:** [Wazuh service recovery](https://github.com/AhmedElsayed-Ai/Wazuh-SIEM-Security-Monitoring-Lab#phase-2--dashboard-and-indexer-failure-investigation) · [Windows and Linux remediation](https://github.com/AhmedElsayed-Ai/Enterprise-Cybersecurity-Assessment-Lab/blob/main/docs/technical-implementation.md) · [SQL Server recovery and monitoring evidence](https://github.com/AhmedElsayed-Ai/SQL-Server-Administration-Lab/blob/main/docs/evidence-overview.md)

## Featured technical projects

Nine documented academic and personal lab case studies. Select a project cover to explore the full architecture, implementation, troubleshooting, evidence and results.

### 01 — SQL Server 2025 | Database Infrastructure & Monitoring

[![SQL Server 2025 — two SQL instances, 21 configured SQL Agent alerts](./assets/project-sql.svg)](https://github.com/AhmedElsayed-Ai/SQL-Server-Administration-Lab)

**Windows Server 2025 · SQL Server 2025 · SSMS · T-SQL · SQL Server Agent**

An academic database administration lab covering multiple instances, database availability, security, maintenance and performance monitoring.

| Objective | Documented work |
| --- | --- |
| Infrastructure | Two configured SQL Server instances; separate database and log storage |
| Database security | Logins, permissions, indexes and database-level DDL controls |
| Recovery & availability | Backup and restore workflows, replication and synchronized mirroring observations |
| Monitoring | 21 configured SQL Agent alerts and three performance report exports |

The project includes original execution screenshots, SQL scripts, an architecture diagram and technical documentation, with an indexed PDF/PNG evidence library. Backup/recovery script outcomes and scheduled job execution are qualified in the project evidence.

**[Explore full project →](https://github.com/AhmedElsayed-Ai/SQL-Server-Administration-Lab)** · [View recovery script](https://github.com/AhmedElsayed-Ai/SQL-Server-Administration-Lab/blob/main/scripts/database-restore-test.sql)

**Execution evidence:** [Original maintenance-plan screenshot](https://github.com/AhmedElsayed-Ai/SQL-Server-Administration-Lab/blob/main/screenshots/01-index-maintenance.png)

---

### 02 — Enterprise Cybersecurity | Vulnerability Assessment & Remediation

[![Enterprise Cybersecurity — 23 to 13 non-informational scanner findings, eight PDF reports](./assets/project-cyber.svg)](https://github.com/AhmedElsayed-Ai/Enterprise-Cybersecurity-Assessment-Lab)

**VMware · Windows Server · Fedora · Ubuntu · Kali Linux · OpenVAS · Nmap · Zeek**

An authorized five-VM academic lab investigating four target systems, applying defensive changes and independently validating selected results.

| Objective | Documented work |
| --- | --- |
| Environment | Four target VMs and a Kali assessment workstation |
| Assessment | Eight before/after OpenVAS report exports; web, host and TLS audits |
| Hardening | Windows endpoint controls, Apache, SSH, firewall and Wazuh enrollment |
| Results | 23 → 13 non-informational scanner findings; 262 Lynis checks |

The approximately 43.5% decrease refers to scanner finding counts, not measured risk reduction. The project documents unresolved findings and distinguishes vulnerability observations from successful exploitation.

**[Explore full project →](https://github.com/AhmedElsayed-Ai/Enterprise-Cybersecurity-Assessment-Lab)** · [Technical implementation](https://github.com/AhmedElsayed-Ai/Enterprise-Cybersecurity-Assessment-Lab/blob/main/docs/technical-implementation.md)

**Execution evidence:** [Fedora retest report (PDF)](https://github.com/AhmedElsayed-Ai/Enterprise-Cybersecurity-Assessment-Lab/blob/main/reports/Fedora_44_AFTER_OpenVAS.pdf) · [Independent validation matrix](https://github.com/AhmedElsayed-Ai/Enterprise-Cybersecurity-Assessment-Lab/blob/main/docs/independent-validation.md)

---

### 03 — Wazuh SIEM | Endpoint Monitoring & Service Recovery

[![Wazuh SIEM — two Windows agents observed active, 13 to 9 scanner findings](./assets/project-wazuh.svg)](https://github.com/AhmedElsayed-Ai/Wazuh-SIEM-Security-Monitoring-Lab)

**Wazuh · Ubuntu · Windows Endpoint Agents · Linux Administration · OpenVAS**

A focused case study from the enterprise cybersecurity project, covering monitoring infrastructure, service dependencies, recovery and security hardening.

| Objective | Documented work |
| --- | --- |
| Infrastructure | Manager, indexer, dashboard and Filebeat |
| Troubleshooting | Investigated index corruption and dashboard availability; preserved previous index data |
| Endpoint health | Two Windows agents observed Active |
| Security validation | Enrollment port closed while agent transport remained available; 13 → 9 non-log findings |

An earlier March 2026 Wazuh exercise is documented separately with 482 CIS checks and FIM inventory. Historical event-data recovery, continuous alert ingestion and production SOC incident response are not claimed. This case study demonstrates evidence-based service troubleshooting and endpoint connectivity verification.

**[Explore full project →](https://github.com/AhmedElsayed-Ai/Wazuh-SIEM-Security-Monitoring-Lab)** · [Recovery and hardening case study](https://github.com/AhmedElsayed-Ai/Wazuh-SIEM-Security-Monitoring-Lab/blob/main/docs/technical-case-study.md)

**Execution evidence:** [Original agent connectivity screenshot](https://github.com/AhmedElsayed-Ai/Wazuh-SIEM-Security-Monitoring-Lab/blob/main/screenshots/wazuh_enrollment_closed_and_agents_active.png) · [Layered service acceptance](https://github.com/AhmedElsayed-Ai/Wazuh-SIEM-Security-Monitoring-Lab/blob/main/docs/service-acceptance.md)

### 04 — Enterprise Windows Server | Active Directory & IT Operations

[![Windows Server 2022 — two servers, 50/50 DHCP load balance](./assets/project-windows-server.svg)](https://github.com/AhmedElsayed-Ai/Enterprise-Windows-Server-Infrastructure-Lab)

**Windows Server 2022 · AD DS · GPO · DNS · DHCP · DFS · AD CS · VPN · WDS · iSCSI · WSUS**

An integrated two-server academic infrastructure lab covering identity, network services, deployment and storage. Original reports document 14 OU entries, two active DHCP scopes, one 50/50 failover relationship in Normal state, four WDS install images, three issued certificates and a connected iSCSI volume.

**Troubleshooting focus:** WINS communication failures, incomplete WSUS synchronization evidence, DHCP failover validation, DFS replication, storage optimization and deployment acceptance. The runbook distinguishes observed issues and proposed checks from completed fixes.

**[Explore full project →](https://github.com/AhmedElsayed-Ai/Enterprise-Windows-Server-Infrastructure-Lab)** · [Troubleshooting runbook](https://github.com/AhmedElsayed-Ai/Enterprise-Windows-Server-Infrastructure-Lab/blob/main/docs/troubleshooting-runbook.md) · [Evidence inventory](https://github.com/AhmedElsayed-Ai/Enterprise-Windows-Server-Infrastructure-Lab/blob/main/docs/evidence-inventory.md)

---

### 05 — Windows Endpoint Administration | IT Support

[![Windows Endpoint and IT Support — 18 reports and seven proposed diagnostic scenarios](./assets/project-windows-endpoint.svg)](https://github.com/AhmedElsayed-Ai/Windows-Endpoint-Administration-IT-Support)

**Active Directory · Group Policy · DNS · DHCP · WDS · SMB · NTFS · EFS · Firewall · WinRM**

A May 2026 domain controller and workstation lab. Original reports document applied user/computer policies, Marketing Lockdown, share and NTFS permissions, an EFS-encrypted file, one restore point, 625 firewall rule records and a WS-Management identity response.

**Troubleshooting focus:** DNS and domain policy, effective permissions, disabled DC firewall profiles, remote management, recovery readiness and PXE deployment. Seven diagnostic scenarios are proposed from observed evidence, not resolved ticket claims.

**Execution evidence:** [GPO configuration, linkage and workstation restriction](https://github.com/AhmedElsayed-Ai/Windows-Endpoint-Administration-IT-Support/blob/main/docs/group-policy-validation.md)

**[Explore full project →](https://github.com/AhmedElsayed-Ai/Windows-Endpoint-Administration-IT-Support)** · [Troubleshooting runbook](https://github.com/AhmedElsayed-Ai/Windows-Endpoint-Administration-IT-Support/blob/main/docs/troubleshooting-runbook.md) · [Evidence inventory](https://github.com/AhmedElsayed-Ai/Windows-Endpoint-Administration-IT-Support/blob/main/docs/evidence-inventory.md)

---

### 06 — Cisco Network Infrastructure | Routing, Switching & Security

[![Cisco Network Infrastructure — three simulations and six router instances](./assets/project-cisco-network.svg)](https://github.com/AhmedElsayed-Ai/Cisco-Network-Infrastructure-Lab)

**Cisco IOS · Packet Tracer · IPv4 · Static Routing · OSPF · 802.1Q · VLANs · Extended ACLs**

Three academic simulations covering six router instances, six switch instances, ten endpoints and nineteen data links across separate topologies. Original saved configurations document static routes, OSPF area 0, VLAN trunks, router subinterfaces and three extended ACLs.

**Troubleshooting focus:** route and neighbor verification, VLAN and trunk diagnostics, ACL direction and destination analysis. Two ACL placement concerns are documented as configuration-path inferences requiring packet tests, not completed fixes.

**[Explore full project →](https://github.com/AhmedElsayed-Ai/Cisco-Network-Infrastructure-Lab)** · [Troubleshooting runbook](https://github.com/AhmedElsayed-Ai/Cisco-Network-Infrastructure-Lab/blob/main/docs/troubleshooting-runbook.md) · [Source inventory](https://github.com/AhmedElsayed-Ai/Cisco-Network-Infrastructure-Lab/blob/main/docs/source-inventory.md)

---

### 07 — Enterprise Wireless Infrastructure | Wi-Fi 6E Design

[![Enterprise wireless design — 13 active APs and one spare; CAD 8,362 estimated budget](./assets/project-wireless-design.svg)](https://github.com/AhmedElsayed-Ai/Enterprise-Wireless-Infrastructure-Design)

**Wi-Fi 6E · WPA3-Enterprise · 802.1X · RADIUS/NPS · VLANs · PoE · RF Planning · VoWi-Fi**

An academic campus network change proposal based on requirements for 500 PCs, 75 voice handsets and additional BYOD and guest connectivity. The design compares three vendors, proposes 13 active APs plus one spare, defines five VLANs and estimates a CAD 8,362 budget including HST using September 2026 planning figures.

**Troubleshooting focus:** enterprise authentication, client addressing, wireless interference, roaming and voice quality, guest isolation, AP power and availability. The runbook is a proposed validation plan; no installation, survey results or realized savings are claimed.

**[Explore full project →](https://github.com/AhmedElsayed-Ai/Enterprise-Wireless-Infrastructure-Design)** · [Troubleshooting and acceptance plan](https://github.com/AhmedElsayed-Ai/Enterprise-Wireless-Infrastructure-Design/blob/main/docs/troubleshooting-and-acceptance.md) · [Budget estimate](https://github.com/AhmedElsayed-Ai/Enterprise-Wireless-Infrastructure-Design/blob/main/evidence/budget-estimate-cad.csv)

---

### 08 — Cybersecurity Risk Assessment | Business Impact & Prioritization

[![Cybersecurity risk assessment — four systems and two scoring factors](./assets/project-risk-assessment.svg)](https://github.com/AhmedElsayed-Ai/Cybersecurity-Risk-Assessment)

**Risk Assessment · Business Impact · Likelihood · Risk Register · Python**

An academic case study based on a March 12, 2026 memo. It applies a simplified cost × likelihood model to four systems, ranking the DMZ web server (63), internal file server (45), spam filter firewall (32) and internal print server (6). These are subjective scores, not measured breach probabilities.

**Portfolio extension:** a visual risk matrix, structured CSV, Python scoring utility and proposed treatment and validation plan. No control implementation or actual risk reduction is claimed.

**[Explore full project →](https://github.com/AhmedElsayed-Ai/Cybersecurity-Risk-Assessment)** · [Risk matrix](https://github.com/AhmedElsayed-Ai/Cybersecurity-Risk-Assessment/blob/main/assets/risk-matrix.svg) · [Risk treatment plan](https://github.com/AhmedElsayed-Ai/Cybersecurity-Risk-Assessment/blob/main/docs/risk-treatment-and-validation.md)

---

### 09 — Self-Hosted AI Infrastructure | Linux Application Support

[![Self-hosted AI infrastructure — Ollama and Open WebUI](./assets/project-local-ai.svg)](https://github.com/AhmedElsayed-Ai/Self-Hosted-AI-Infrastructure-Lab)

**Kali Linux · systemd · Ollama · Open WebUI · Local LLMs · HTTP API · Bash**

Personal lab documenting historically reported Ollama installation and Qwen2.5-Coder 7B execution, with user-confirmed Open WebUI installation and connection. The UI runtime and end-to-end response evidence are outstanding.

**Troubleshooting focus:** CPU-only inference warning, GPU detection, Linux service state, model availability, API connectivity and resource monitoring. GPU remediation is not claimed; the upstream source is not republished or attributed to Ahmed.

**[Explore full project →](https://github.com/AhmedElsayed-Ai/Self-Hosted-AI-Infrastructure-Lab)** · [Troubleshooting runbook](https://github.com/AhmedElsayed-Ai/Self-Hosted-AI-Infrastructure-Lab/blob/main/docs/troubleshooting-runbook.md) · [Evidence and scope](https://github.com/AhmedElsayed-Ai/Self-Hosted-AI-Infrastructure-Lab/blob/main/docs/evidence-and-scope.md)

## About me

I am a Theatre Manager at Cineplex Entertainment and an Information Technology Professional diploma student at triOS College, specializing in infrastructure, cloud and cybersecurity.

My background in cinema operations, customer service and team leadership has taught me to prioritize business-critical incidents, communicate clearly under pressure and coordinate technical escalations. My academic projects build on that experience through hands-on Windows and Linux administration, database infrastructure, networking and security.

I approach technical work as a lifecycle: understand the system, establish a baseline, diagnose the issue, implement a controlled change, verify the outcome and document the remaining risks.

**Career focus:** IT Support · Application Support · IT Infrastructure · Junior Systems Administration · Cybersecurity Support.

## Technical toolkit

![Technical toolkit: Windows Server, Linux, SQL Server, Active Directory, PowerShell, Bash, VMware, Wazuh, Zeek, OpenVAS, Nmap and Microsoft 365](./assets/technology-stack.svg)

| Domain | Technologies & practical learning |
| --- | --- |
| Systems administration | Windows 10/11, Windows Server 2022/2025, Ubuntu, Fedora, Kali Linux |
| Database administration | SQL Server, SSMS, T-SQL, SQL Server Agent, backup and recovery, performance monitoring |
| Identity & endpoints | Active Directory, Group Policy, Microsoft 365, Intune and Defender fundamentals |
| Networking | TCP/IP, IPv4 subnetting, DNS, DHCP, SSH, HTTP/S, SMB, WinRM, network troubleshooting |
| Virtualization | VMware, Hyper-V, VirtualBox |
| Security assessment | Greenbone/OpenVAS, Nmap, Nikto, Lynis, testssl.sh, vulnerability triage and retesting |
| Monitoring | Wazuh, Zeek, endpoint agent administration and service health checks |
| Scripting and technical formats | PowerShell, Bash, T-SQL, Cisco IOS CLI, Linux configuration and systemd; Python and JavaScript review utilities |
| IT service support | First-level troubleshooting, incident documentation, escalation, prioritization and communication |

## Professional experience

**Theatre Manager — Cineplex Entertainment | Ontario, Canada | 2024–Present**

- First-level operational troubleshooting of digital cinema, ticketing, POS and workplace technology.
- Coordination with IT support and service vendors to restore business operations.
- Operational CCTV use, incident reporting, safety procedures and team leadership.

**Previous experience:** cinema operations and hospitality management, including VOX Cinemas, with a background in customer service, team supervision and operational problem-solving.

## Education & professional development

- **triOS College** — Information Technology Professional Diploma (Infrastructure, Cloud & Cybersecurity), in progress.
- **Bachelor's degree** — Business Administration, Marketing.
- **Microsoft learning:** Security Essentials, Enterprise Mobility + Security, Defender for Endpoint and Intune.
- **Certification preparation:** CompTIA A+.

## Learning roadmap

| Focus | Status |
| --- | --- |
| Windows Server / Active Directory | Published academic infrastructure case study; live validation remains outstanding |
| IT Help Desk | Published endpoint administration case study; live acceptance tests outstanding |
| Network Infrastructure | Published Cisco simulation case study; live packet verification outstanding |
| Genetec Security Center | Planned independent learning; no hands-on experience claimed |
| PowerShell automation, cloud and endpoint administration | Ongoing professional development |

## Portfolio standards

My public projects use student-controlled lab environments and simulated training data where applicable. Each case study distinguishes documented execution, reconstructed verification aids and recommendations. Reports, screenshots, configuration excerpts and scripts are provided with evidence limitations rather than inflated claims of production experience.

---

<p align="center">
  <strong>Build with purpose. Troubleshoot with evidence. Document with clarity.</strong><br><br>
  <a href="https://github.com/AhmedElsayed-Ai?tab=repositories">Browse all repositories</a>
</p>
