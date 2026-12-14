# Technical project catalog

[Back to profile](../README.md) · [Evidence guide](portfolio-evidence-guide.md)

## All nine case studies

Nine documented academic and personal lab case studies. Select a project cover to explore the full architecture, implementation, troubleshooting, evidence and results.

### 01 — SQL Server 2025 | Database Infrastructure & Monitoring

[![SQL Server 2025 — two SQL instances, 21 configured SQL Agent alerts](../assets/project-sql.svg)](https://github.com/AhmedElsayed-Ai/SQL-Server-Administration-Lab)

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

[![Enterprise Cybersecurity — 23 to 13 non-informational scanner findings, eight PDF reports](../assets/project-cyber.svg)](https://github.com/AhmedElsayed-Ai/Enterprise-Cybersecurity-Assessment-Lab)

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

[![Wazuh SIEM — two Windows agents observed active, 13 to 9 scanner findings](../assets/project-wazuh.svg)](https://github.com/AhmedElsayed-Ai/Wazuh-SIEM-Security-Monitoring-Lab)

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

[![Windows Server 2022 — two servers, 50/50 DHCP load balance](../assets/project-windows-server.svg)](https://github.com/AhmedElsayed-Ai/Enterprise-Windows-Server-Infrastructure-Lab)

**Windows Server 2022 · AD DS · GPO · DNS · DHCP · DFS · AD CS · VPN · WDS · iSCSI · WSUS**

An integrated two-server academic infrastructure lab covering identity, network services, deployment and storage. Original reports document 14 OU entries, two active DHCP scopes, one 50/50 failover relationship in Normal state, four WDS install images, three issued certificates and a connected iSCSI volume.

**Troubleshooting focus:** WINS communication failures, incomplete WSUS synchronization evidence, DHCP failover validation, DFS replication, storage optimization and deployment acceptance. The runbook distinguishes observed issues and proposed checks from completed fixes.

**[Explore full project →](https://github.com/AhmedElsayed-Ai/Enterprise-Windows-Server-Infrastructure-Lab)** · [Troubleshooting runbook](https://github.com/AhmedElsayed-Ai/Enterprise-Windows-Server-Infrastructure-Lab/blob/main/docs/troubleshooting-runbook.md) · [Evidence inventory](https://github.com/AhmedElsayed-Ai/Enterprise-Windows-Server-Infrastructure-Lab/blob/main/docs/evidence-inventory.md)

---

### 05 — Windows Endpoint Administration | IT Support

[![Windows Endpoint and IT Support — 18 reports and seven proposed diagnostic scenarios](../assets/project-windows-endpoint.svg)](https://github.com/AhmedElsayed-Ai/Windows-Endpoint-Administration-IT-Support)

**Active Directory · Group Policy · DNS · DHCP · WDS · SMB · NTFS · EFS · Firewall · WinRM**

A May 2026 domain controller and workstation lab. Original reports document applied user/computer policies, Marketing Lockdown, share and NTFS permissions, an EFS-encrypted file, one restore point, 625 firewall rule records and a WS-Management identity response.

**Troubleshooting focus:** DNS and domain policy, effective permissions, disabled DC firewall profiles, remote management, recovery readiness and PXE deployment. Seven diagnostic scenarios are proposed from observed evidence, not resolved ticket claims.

**Execution evidence:** [GPO configuration, linkage and workstation restriction](https://github.com/AhmedElsayed-Ai/Windows-Endpoint-Administration-IT-Support/blob/main/docs/group-policy-validation.md)

**[Explore full project →](https://github.com/AhmedElsayed-Ai/Windows-Endpoint-Administration-IT-Support)** · [Troubleshooting runbook](https://github.com/AhmedElsayed-Ai/Windows-Endpoint-Administration-IT-Support/blob/main/docs/troubleshooting-runbook.md) · [Evidence inventory](https://github.com/AhmedElsayed-Ai/Windows-Endpoint-Administration-IT-Support/blob/main/docs/evidence-inventory.md)

---

### 06 — Cisco Network Infrastructure | Routing, Switching & Security

[![Cisco Network Infrastructure — three simulations and six router instances](../assets/project-cisco-network.svg)](https://github.com/AhmedElsayed-Ai/Cisco-Network-Infrastructure-Lab)

**Cisco IOS · Packet Tracer · IPv4 · Static Routing · OSPF · 802.1Q · VLANs · Extended ACLs**

Three academic simulations covering six router instances, six switch instances, ten endpoints and nineteen data links across separate topologies. Original saved configurations document static routes, OSPF area 0, VLAN trunks, router subinterfaces and three extended ACLs.

**Troubleshooting focus:** route and neighbor verification, VLAN and trunk diagnostics, ACL direction and destination analysis. Two ACL placement concerns are documented as configuration-path inferences requiring packet tests, not completed fixes.

**[Explore full project →](https://github.com/AhmedElsayed-Ai/Cisco-Network-Infrastructure-Lab)** · [Troubleshooting runbook](https://github.com/AhmedElsayed-Ai/Cisco-Network-Infrastructure-Lab/blob/main/docs/troubleshooting-runbook.md) · [Source inventory](https://github.com/AhmedElsayed-Ai/Cisco-Network-Infrastructure-Lab/blob/main/docs/source-inventory.md)

---

### 07 — Enterprise Wireless Infrastructure | Wi-Fi 6E Design

[![Enterprise wireless design — 13 active APs and one spare; CAD 8,362 estimated budget](../assets/project-wireless-design.svg)](https://github.com/AhmedElsayed-Ai/Enterprise-Wireless-Infrastructure-Design)

**Wi-Fi 6E · WPA3-Enterprise · 802.1X · RADIUS/NPS · VLANs · PoE · RF Planning · VoWi-Fi**

An academic campus network change proposal based on requirements for 500 PCs, 75 voice handsets and additional BYOD and guest connectivity. The design compares three vendors, proposes 13 active APs plus one spare, defines five VLANs and estimates a CAD 8,362 budget including HST using September 2026 planning figures.

**Troubleshooting focus:** enterprise authentication, client addressing, wireless interference, roaming and voice quality, guest isolation, AP power and availability. The runbook is a proposed validation plan; no installation, survey results or realized savings are claimed.

**[Explore full project →](https://github.com/AhmedElsayed-Ai/Enterprise-Wireless-Infrastructure-Design)** · [Troubleshooting and acceptance plan](https://github.com/AhmedElsayed-Ai/Enterprise-Wireless-Infrastructure-Design/blob/main/docs/troubleshooting-and-acceptance.md) · [Budget estimate](https://github.com/AhmedElsayed-Ai/Enterprise-Wireless-Infrastructure-Design/blob/main/evidence/budget-estimate-cad.csv)

---

### 08 — Cybersecurity Risk Assessment | Business Impact & Prioritization

[![Cybersecurity risk assessment — four systems and two scoring factors](../assets/project-risk-assessment.svg)](https://github.com/AhmedElsayed-Ai/Cybersecurity-Risk-Assessment)

**Risk Assessment · Business Impact · Likelihood · Risk Register · Python**

An academic case study based on a March 12, 2026 memo. It applies a simplified cost × likelihood model to four systems, ranking the DMZ web server (63), internal file server (45), spam filter firewall (32) and internal print server (6). These are subjective scores, not measured breach probabilities.

**Portfolio extension:** a visual risk matrix, structured CSV, Python scoring utility and proposed treatment and validation plan. No control implementation or actual risk reduction is claimed.

**[Explore full project →](https://github.com/AhmedElsayed-Ai/Cybersecurity-Risk-Assessment)** · [Risk matrix](https://github.com/AhmedElsayed-Ai/Cybersecurity-Risk-Assessment/blob/main/assets/risk-matrix.svg) · [Risk treatment plan](https://github.com/AhmedElsayed-Ai/Cybersecurity-Risk-Assessment/blob/main/docs/risk-treatment-and-validation.md)

---

### 09 — Self-Hosted AI Infrastructure | Linux Application Support

[![Self-hosted AI infrastructure — Ollama and Open WebUI](../assets/project-local-ai.svg)](https://github.com/AhmedElsayed-Ai/Self-Hosted-AI-Infrastructure-Lab)

**Kali Linux · systemd · Ollama · Open WebUI · Local LLMs · HTTP API · Bash**

Personal lab documenting historically reported Ollama installation and Qwen2.5-Coder 7B execution, with user-confirmed Open WebUI installation and connection. The UI runtime and end-to-end response evidence are outstanding.

**Troubleshooting focus:** CPU-only inference warning, GPU detection, Linux service state, model availability, API connectivity and resource monitoring. GPU remediation is not claimed; the upstream source is not republished or attributed to Ahmed.

**[Explore full project →](https://github.com/AhmedElsayed-Ai/Self-Hosted-AI-Infrastructure-Lab)** · [Troubleshooting runbook](https://github.com/AhmedElsayed-Ai/Self-Hosted-AI-Infrastructure-Lab/blob/main/docs/troubleshooting-runbook.md) · [Evidence and scope](https://github.com/AhmedElsayed-Ai/Self-Hosted-AI-Infrastructure-Lab/blob/main/docs/evidence-and-scope.md)


[Back to profile](../README.md)
