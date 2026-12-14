<p align="center">
  <img src="./assets/portfolio-banner.svg" alt="Ahmed Elsayed — IT Infrastructure, Cybersecurity and Application Support" width="100%">
</p>

<p align="center">
  <strong>Operations leadership meets hands-on IT infrastructure.</strong><br>
  Theatre Manager at Cineplex Entertainment · IT Infrastructure, Cloud & Cybersecurity student at triOS College
</p>

<p align="center">
  <a href="#featured-technical-projects">Projects</a> &nbsp;·&nbsp;
  <a href="#technical-toolkit">Technical Skills</a> &nbsp;·&nbsp;
  <a href="#professional-experience">Experience</a> &nbsp;·&nbsp;
  <a href="#education--professional-development">Education</a>
</p>

---

## Portfolio at a glance

![Portfolio evidence: 3 published case studies, 5 cybersecurity lab virtual machines, 11 distinct PDF reports and 21 configured SQL Server alerts](./assets/portfolio-evidence.svg)

These figures describe documented academic lab work. The Wazuh case study is part of the enterprise cybersecurity lab; overlapping reports and virtual machines are not counted twice.

## Featured technical projects

Three documented academic case studies. Select a project cover to explore the full architecture, implementation, troubleshooting, evidence and results.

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

The project includes original execution screenshots, SQL scripts, an architecture diagram and technical documentation. Backup/recovery script outcomes and scheduled job execution are qualified in the project evidence.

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

**Execution evidence:** [Fedora retest report (PDF)](https://github.com/AhmedElsayed-Ai/Enterprise-Cybersecurity-Assessment-Lab/blob/main/reports/Fedora_44_AFTER_OpenVAS.pdf)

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

Historical event-data recovery, continuous alert ingestion and production SOC incident response are not claimed. This case study demonstrates evidence-based service troubleshooting and endpoint connectivity verification.

**[Explore full project →](https://github.com/AhmedElsayed-Ai/Wazuh-SIEM-Security-Monitoring-Lab)** · [Recovery and hardening case study](https://github.com/AhmedElsayed-Ai/Wazuh-SIEM-Security-Monitoring-Lab/blob/main/docs/technical-case-study.md)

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
| Scripting | PowerShell, Bash, T-SQL, Linux configuration and systemd |
| IT service support | First-level troubleshooting, incident documentation, escalation, prioritization and communication |

## How I approach technical problems

```mermaid
flowchart LR
    A["Inventory & baseline"] --> B["Diagnose"]
    B --> C["Implement controlled change"]
    C --> D["Verify & retest"]
    D --> E["Document results"]
    E --> F["Track remaining work"]
```

This approach connects my operational management experience with my technical project work: understand the impact, investigate dependencies, protect existing data, communicate progress and validate the outcome before calling a problem resolved.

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
| Windows Server / Active Directory | Further academic project documentation planned |
| IT Help Desk & Network Infrastructure | Further academic project documentation planned |
| Genetec Security Center | Planned independent learning; no hands-on experience claimed |
| PowerShell automation, cloud and endpoint administration | Ongoing professional development |

## Portfolio standards

My public projects use student-controlled lab environments and simulated training data where applicable. Each case study distinguishes documented execution, reconstructed verification aids and recommendations. Reports, screenshots, configuration excerpts and scripts are provided with evidence limitations rather than inflated claims of production experience.

**Execution evidence:** [Original agent connectivity screenshot](https://github.com/AhmedElsayed-Ai/Wazuh-SIEM-Security-Monitoring-Lab/blob/main/screenshots/wazuh_enrollment_closed_and_agents_active.png)

---

<p align="center">
  <strong>Build with purpose. Troubleshoot with evidence. Document with clarity.</strong><br><br>
  <a href="https://github.com/AhmedElsayed-Ai?tab=repositories">Browse all repositories</a>
</p>
