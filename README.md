<div align="center">

<img src="https://capsule-render.vercel.app/api?type=soft&color=0:1A0B2E,45:2A1030,75:6A1B4D,100:D46A9F&height=190&section=header&text=Maissa%20Hamdi&fontSize=48&fontColor=ffffff&fontAlignY=38&desc=Cybersecurity%20Engineering%20Student&descSize=17&descAlignY=62&animation=fadeIn" width="100%" alt="Maissa Hamdi — Cybersecurity Engineering Student" />

### Cybersecurity Engineering | DevSecOps | SOC / Blue Team | Network & Cloud Security

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&pause=1600&color=D46A9F&center=true&vCenter=true&width=620&height=34&lines=Building+security+into+the+delivery+pipeline;Turning+security+signals+into+actionable+detections;Designing+resilient%2C+segmented+networks;Exploring+cloud+security+with+Terraform" alt="Areas of interest: DevSecOps, detection engineering, network and cloud security" />

<a href="mailto:maissahamdi047@gmail.com"><img src="https://img.shields.io/badge/Email-Contact%20me-C2185B?style=flat-square&logo=gmail&logoColor=white" alt="Email Maissa" /></a>
<a href="https://www.linkedin.com/in/maissa-hamdi-04a75a390"><img src="https://img.shields.io/badge/LinkedIn-Connect-6A1B4D?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn profile" /></a>
<img src="https://img.shields.io/badge/PFE%202026%E2%80%932027-Open%20to%20opportunities-D46A9F?style=flat-square&logo=checkmarx&logoColor=white" alt="Available for a PFE internship in 2026–2027" />
<img src="https://img.shields.io/badge/Tunisia-TEK--UP%20University-2A1030?style=flat-square" alt="TEK-UP University, Tunisia" />

[About](#-profile) &nbsp;·&nbsp; [Featured work](#-featured-work) &nbsp;·&nbsp; [Toolkit](#-technology-toolkit) &nbsp;·&nbsp; [Contact](#-lets-connect)

</div>

---

## ◈ Profile

I’m a **Cybersecurity Engineering student at TEK-UP University** focused on building practical security across software delivery, security operations, networks, and cloud infrastructure. I enjoy turning designs into working labs and documenting how they behave—from a hardened CI pipeline to a detection workflow or segmented network.

**Currently looking for:** a **PFE internship for 2026–2027** in **DevSecOps, SOC / Blue Team, Network Security, or Cloud Security**.

<table>
<tr>
<td width="25%" align="center"><b>01 · BUILD</b><br/>Secure delivery<br/><sub>DevSecOps & CI/CD</sub></td>
<td width="25%" align="center"><b>02 · DETECT</b><br/>Operational visibility<br/><sub>SOC & Blue Team</sub></td>
<td width="25%" align="center"><b>03 · DEFEND</b><br/>Resilient connectivity<br/><sub>Network security</sub></td>
<td width="25%" align="center"><b>04 · AUTOMATE</b><br/>Repeatable infrastructure<br/><sub>Cloud & IaC</sub></td>
</tr>
</table>

---

## ✦ Featured work

A selection of hands-on engineering projects, labs, and team work. Status labels describe each project's state; tools are listed only where documented.

### 01 / King Shopping — Security built into delivery

<table>
<tr>
<td width="72%">
<b>Full-stack commerce · DevSecOps CI/CD</b><br/><br/>
A full-stack e-commerce platform with security checks integrated into its delivery pipeline. The documented workflow runs backend tests and Semgrep, Gitleaks, OWASP Dependency-Check, and Trivy alongside Docker build and GitHub Actions on a self-hosted runner.<br/><br/>
<b>Contribution</b> · Designed and hardened the CI/CD pipeline.<br/>
<b>Technology</b> · Spring Boot · Next.js · FastAPI · MySQL · Docker · GitHub Actions · Semgrep · Gitleaks · Trivy
</td>
<td width="28%" align="center">
<img src="https://img.shields.io/badge/STATUS-In%20progress-D46A9F?style=flat-square" alt="In progress" /><br/><br/>
<a href="https://github.com/maissahamdi047-sys/king-shopping"><img src="https://img.shields.io/badge/Repository-View%20project-2A1030?style=for-the-badge&logo=github&logoColor=white" alt="King Shopping repository (private)" /></a><br/><sub>Repository access may be restricted.</sub>
</td>
</tr>
</table>

<details>
<summary><b>Pipeline view</b></summary>

```mermaid
flowchart LR
    A[Push] --> B[Backend tests] --> C[Semgrep SAST] --> D[Gitleaks]
    D --> E[OWASP Dependency-Check] --> F[Docker build] --> G[Trivy scan]
    G --> H[GitHub Actions runner]
```

</details>

### 02 / Open SOC — From network signal to case

<table>
<tr>
<td width="72%">
<b>Segmented WAN / LAN / DMZ · Team project</b><br/><br/>
An open-source SOC lab combining Suricata on pfSense, Wazuh SIEM/EDR and file-integrity monitoring, and Shuffle workflows that open cases in TheHive. The stack was deployed and validated end to end in a VMware lab.<br/><br/>
<b>Contribution</b> · Deployed and validated the complete SOC workflow.<br/>
<b>Technology</b> · pfSense · Suricata · Wazuh · Shuffle · TheHive · VMware
</td>
<td width="28%" align="center">
<img src="https://img.shields.io/badge/STATUS-Validated-6A1B4D?style=flat-square" alt="Validated" /><br/><br/>
<a href="https://github.com/maissahamdi047-sys/SOC"><img src="https://img.shields.io/badge/Repository-Explore-2A1030?style=for-the-badge&logo=github&logoColor=white" alt="Open SOC repository" /></a><br/><br/>
<a href="https://github.com/maissahamdi047-sys/SOC/releases/download/v1.1.1/soc.mp4">▶ Demo</a> · <a href="https://github.com/maissahamdi047-sys/SOC">Project files</a>
</td>
</tr>
</table>

```mermaid
flowchart LR
    A[Lab traffic] --> B[pfSense + Suricata]
    B --> C[Wazuh alerts]
    C --> D[Shuffle workflow]
    D --> E[TheHive case]
```

### 03 / PyHunter — Explainable security analysis

<table>
<tr>
<td width="72%">
<b>Python CLI · Detection & incident reporting</b><br/><br/>
Analyzes PCAP/PCAPNG captures, Unix authentication logs, and Windows EVTX/XML events. YAML rules detect configured patterns such as port scans, SSH/RDP brute force, and high-entropy DNS; output includes HTML/JSON reports and SOAR-oriented artifacts. VirusTotal enrichment is optional, with caching and offline support.<br/><br/>
<b>Contribution</b> · Built a file-based analysis workflow with configurable detections and report generation.<br/>
<b>Technology</b> · Python · Scapy · YAML · pytest
</td>
<td width="28%" align="center">
<img src="https://img.shields.io/badge/STATUS-Complete-6A1B4D?style=flat-square" alt="Complete" /><br/><br/>
<a href="https://github.com/maissahamdi047-sys/PyHunter"><img src="https://img.shields.io/badge/Repository-Explore-2A1030?style=for-the-badge&logo=github&logoColor=white" alt="PyHunter repository" /></a>
</td>
</tr>
</table>

```mermaid
flowchart LR
    A[PCAP · auth logs · EVTX/XML] --> B[Parse & normalize]
    B --> C[YAML rules + detectors]
    C --> D[Optional enrichment]
    D --> E[HTML · JSON · SOAR artifacts]
```

### 04 / Backbone — Multi-site network architecture

<table>
<tr>
<td width="72%">
<b>Network architecture & security · Team project</b><br/><br/>
A GNS3 multi-site design with an IP/MPLS backbone (LDP, VRF, MP-BGP), a redundant headquarters LAN, and two branches. The documented design includes VLAN trunking, EtherChannel, HSRP, OSPF, DHCP, AAA, Syslog, NTP, and Zabbix monitoring.<br/><br/>
<b>Contribution</b> · Team design and implementation of the network lab.<br/>
<b>Technology</b> · GNS3 · Cisco IOS · MPLS · OSPF · Zabbix · VMware
</td>
<td width="28%" align="center">
<img src="https://img.shields.io/badge/STATUS-Complete-6A1B4D?style=flat-square" alt="Complete" /><br/><br/>
<a href="https://github.com/maissahamdi047-sys/Network-Architecture-and-Security"><img src="https://img.shields.io/badge/Repository-Explore-2A1030?style=for-the-badge&logo=github&logoColor=white" alt="Backbone repository" /></a><br/><br/>
<a href="https://github.com/maissahamdi047-sys/Network-Architecture-and-Security/blob/main/mpls_1.pdf">Project report (PDF)</a>
</td>
</tr>
</table>

### 05 / MediCare Tunis — AWS infrastructure as code

<table>
<tr>
<td width="72%">
<b>Cloud security · Terraform</b><br/><br/>
Terraform project for a small healthcare-business environment. The code defines a VPC with public and private subnets, web and internal-application EC2 instances, S3 storage, encryption, IAM controls, CloudTrail, and CloudWatch monitoring. The edge configuration includes an Application Load Balancer and AWS WAF; CloudFront, GuardDuty, AWS Config, Security Hub, Inspector, and AWS Backup are configurable options in the code, not assumed to be enabled in every deployment.<br/><br/>
<b>Contribution</b> · Infrastructure design and security controls expressed as Terraform.<br/>
<b>Technology</b> · Terraform · AWS
</td>
<td width="28%" align="center">
<img src="https://img.shields.io/badge/STATUS-Complete-6A1B4D?style=flat-square" alt="Complete" /><br/><br/>
<a href="https://github.com/maissahamdi047-sys/Terraform_AWS_MediCare_Tunis"><img src="https://img.shields.io/badge/Repository-Explore-2A1030?style=for-the-badge&logo=github&logoColor=white" alt="MediCare Tunis Terraform repository" /></a>
</td>
</tr>
</table>

### 06 / Always-On — Highly available hosting platform

<table>
<tr>
<td width="72%">
<b>High availability · Infrastructure & application services</b><br/><br/>
A help desk and shop hosted across two VMs behind a Keepalived virtual IP and HAProxy. The project README documents PostgreSQL 16 streaming replication with automatic failover, Redis Sentinel, and Prometheus/Grafana monitoring.<br/><br/>
<b>Contribution</b> · Built and integrated the high-availability platform components.<br/>
<b>Technology</b> · Docker Compose · Flask · HAProxy · Keepalived · PostgreSQL · Redis Sentinel · Prometheus · Grafana · GitHub Actions
</td>
<td width="28%" align="center">
<img src="https://img.shields.io/badge/STATUS-Complete-6A1B4D?style=flat-square" alt="Complete" /><br/><br/>
<a href="https://github.com/maissahamdi047-sys/Plateforme-hebergement-HA"><img src="https://img.shields.io/badge/Repository-Explore-2A1030?style=for-the-badge&logo=github&logoColor=white" alt="Always-On repository" /></a>
</td>
</tr>
</table>

### 07 / Domain Control — Active Directory security lab

<table>
<tr>
<td width="72%">
<b>Authorized lab assessment · GOAD environment</b><br/><br/>
Assessment of the deliberately vulnerable GOAD multi-domain lab, documenting ten findings and reaching full compromise of the `north` child domain. The project focuses on attack-path analysis and security observations in an isolated learning environment.<br/><br/>
<b>Contribution</b> · Performed and documented the lab assessment and findings.<br/>
<b>Technology</b> · Nmap · NetExec · BloodHound · Impacket · Responder · Kali Linux
</td>
<td width="28%" align="center">
<img src="https://img.shields.io/badge/STATUS-Complete-6A1B4D?style=flat-square" alt="Complete" /><br/><br/>
<a href="https://github.com/maissahamdi047-sys/GOAD_Lab"><img src="https://img.shields.io/badge/Repository-Explore-2A1030?style=for-the-badge&logo=github&logoColor=white" alt="Domain Control lab repository" /></a>
</td>
</tr>
</table>

> Offensive-security work is limited to authorized, isolated labs and educational environments.

---

## ⬡ Technology toolkit

<div align="center">

**Programming**<br/>
<img src="https://skillicons.dev/icons?i=python,java,php,js&theme=dark" alt="Python, Java, PHP, JavaScript" />

**DevSecOps**<br/>
<img src="https://skillicons.dev/icons?i=docker,githubactions,git,linux&theme=dark" alt="Docker, GitHub Actions, Git, Linux" /><br/>
<sub>Semgrep · Gitleaks · Trivy · OWASP Dependency-Check</sub>

**SOC & Blue Team**<br/>
<img src="https://img.shields.io/badge/Wazuh-6A1B4D?style=flat-square" alt="Wazuh" />
<img src="https://img.shields.io/badge/Suricata-C2185B?style=flat-square" alt="Suricata" />
<img src="https://img.shields.io/badge/TheHive-2A1030?style=flat-square" alt="TheHive" />
<img src="https://img.shields.io/badge/Shuffle-6A1B4D?style=flat-square" alt="Shuffle" />
<img src="https://img.shields.io/badge/pfSense-2A1030?style=flat-square" alt="pfSense" />

**Networking**<br/>
<img src="https://img.shields.io/badge/Cisco%20IOS-6A1B4D?style=flat-square&logo=cisco&logoColor=white" alt="Cisco IOS" />
<img src="https://img.shields.io/badge/GNS3-C2185B?style=flat-square" alt="GNS3" />
<img src="https://img.shields.io/badge/OSPF%20%2F%20BGP-2A1030?style=flat-square" alt="OSPF and BGP" />
<img src="https://img.shields.io/badge/MPLS%20%2F%20VLAN-D46A9F?style=flat-square" alt="MPLS and VLAN" />

**Cloud & Infrastructure**<br/>
<img src="https://skillicons.dev/icons?i=aws,terraform,linux&theme=dark" alt="AWS, Terraform, Linux" />

**Monitoring**<br/>
<img src="https://img.shields.io/badge/Prometheus-6A1B4D?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus" />
<img src="https://img.shields.io/badge/Grafana-C2185B?style=flat-square&logo=grafana&logoColor=white" alt="Grafana" />
<img src="https://img.shields.io/badge/Zabbix-2A1030?style=flat-square" alt="Zabbix" />
<img src="https://img.shields.io/badge/CloudWatch-D46A9F?style=flat-square&logo=amazoncloudwatch&logoColor=white" alt="Amazon CloudWatch" />

**Databases**<br/>
<img src="https://skillicons.dev/icons?i=mysql,postgres,redis&theme=dark" alt="MySQL, PostgreSQL, Redis" />

</div>

---

## ◌ Learning & practice

- **MITRE ATT&CK** — detection and malware-behavior analysis in project work.
- **OWASP Top 10 (2021)** — hands-on assessment using OWASP Juice Shop.
- **Active Directory security** — attack paths and layered remediation in an isolated lab.
- **Business continuity** — ISO 22301 documentation and project practice.

<sub>Certifications are intentionally not listed here until confirmed as obtained.</sub>

---

## ◇ GitHub activity

<div align="center">

<img src="https://ghchart.rshah.org/C2185B/maissahamdi047-sys" alt="Maissa Hamdi's GitHub contribution graph" width="92%" />

</div>

---

## ✉ Let's connect

<div align="center">

**PFE internship · 2026–2027**  &nbsp;|&nbsp; DevSecOps · SOC / Blue Team · Network Security · Cloud Security

<a href="mailto:maissahamdi047@gmail.com"><img src="https://img.shields.io/badge/Email-maissahamdi047%40gmail.com-C2185B?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Maissa" /></a>
<a href="https://www.linkedin.com/in/maissa-hamdi-04a75a390"><img src="https://img.shields.io/badge/LinkedIn-Maissa%20Hamdi-6A1B4D?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn profile" /></a>

<img src="https://capsule-render.vercel.app/api?type=soft&color=0:D46A9F,45:6A1B4D,100:1A0B2E&height=90&section=footer" width="100%" alt="Purple and rose gradient footer" />

</div>
