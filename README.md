<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1A0B2E,50:6A1B4D,100:D46A9F&height=220&section=header&text=Maissa%20Hamdi&fontSize=52&fontColor=ffffff&fontAlignY=36&desc=Cybersecurity%20Engineering%20Student%20%C2%B7%20TEK-UP&descSize=18&descAlignY=58&animation=fadeIn" width="100%" alt="Maissa Hamdi — Cybersecurity Engineering Student" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&pause=1500&color=D46A9F&center=true&vCenter=true&width=700&height=40&lines=Building+security+into+the+delivery+pipeline;Turning+security+signals+into+actionable+detections;Designing+resilient%2C+segmented+networks;Automating+cloud+security+with+Terraform" alt="DevSecOps, detection engineering, network and cloud security" />

<br/>

<a href="mailto:maissahamdi047@gmail.com"><img src="https://img.shields.io/badge/Email-Contact%20me-C2185B?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/maissa-hamdi-04a75a390"><img src="https://img.shields.io/badge/LinkedIn-Connect-6A1B4D?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<img src="https://img.shields.io/badge/PFE%202026%E2%80%932027-Open%20to%20opportunities-D46A9F?style=for-the-badge&logo=checkmarx&logoColor=white" alt="Open to a PFE internship 2026–2027" />

<br/><br/>

[Profile](#-profile) &nbsp;·&nbsp; [Projects](#-featured-projects) &nbsp;·&nbsp; [Toolkit](#-technology-toolkit) &nbsp;·&nbsp; [Contact](#-lets-connect)

</div>

<br/>

## ◈ Profile

I'm a **Cybersecurity Engineering student at TEK-UP University** (Tunisia). I build practical security across software delivery, security operations, networks and cloud infrastructure, and I like turning designs into working labs and documenting how they behave: from a hardened CI pipeline to a detection workflow or a segmented network.

> 🔎 **Currently looking for a PFE internship (2026–2027)** in **DevSecOps · SOC / Blue Team · Network Security · Cloud Security**

<div align="center">

| 🛠️ **BUILD** | 🔍 **DETECT** | 🛡️ **DEFEND** | ⚙️ **AUTOMATE** |
|:---:|:---:|:---:|:---:|
| Secure delivery | Operational visibility | Resilient connectivity | Repeatable infrastructure |
| <sub>DevSecOps & CI/CD</sub> | <sub>SOC & Blue Team</sub> | <sub>Network security</sub> | <sub>Cloud & IaC</sub> |

<img src="https://img.shields.io/badge/7-Featured%20projects-6A1B4D?style=flat-square" alt="7 featured projects" />
<img src="https://img.shields.io/badge/4-Security%20domains-C2185B?style=flat-square" alt="4 security domains" />
<img src="https://img.shields.io/badge/Team%20%2B%20solo-Project%20experience-2A1030?style=flat-square" alt="Team and solo project experience" />

</div>

---

## ✦ Featured projects

*Hands-on engineering projects, labs and team work. Tools are listed only where documented.*

<table>
<tr>
<td width="50%" valign="top">

### 🛒 King Shopping
**Security built into delivery** · `In progress`

Full-stack e-commerce platform with security checks in its CI/CD pipeline: backend tests, Semgrep, Gitleaks, OWASP Dependency-Check, Trivy, Docker build, GitHub Actions on a self-hosted runner.

**My part:** designed and hardened the pipeline.

`Spring Boot` `Next.js` `FastAPI` `MySQL` `Docker` `GitHub Actions` `Semgrep` `Gitleaks` `Trivy`

[Repository](https://github.com/maissahamdi047-sys/king-shopping) · <sub>access may be restricted</sub>

</td>
<td width="50%" valign="top">

### 🚨 Open SOC
**From network signal to case** · `Validated` · Team project

Open-source SOC lab on a segmented WAN / LAN / DMZ: Suricata on pfSense, Wazuh SIEM/EDR with file-integrity monitoring, and Shuffle workflows opening cases in TheHive.

**My part:** deployed and validated the complete workflow in a VMware lab.

`pfSense` `Suricata` `Wazuh` `Shuffle` `TheHive` `VMware`

[Repository](https://github.com/maissahamdi047-sys/SOC) · [▶ Demo](https://github.com/maissahamdi047-sys/SOC/releases/download/v1.1.1/soc.mp4)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🐍 PyHunter
**Explainable security analysis** · `Complete`

Python CLI that analyzes PCAP/PCAPNG captures, Unix auth logs and Windows EVTX/XML events. YAML rules detect port scans, SSH/RDP brute force and high-entropy DNS. Outputs HTML/JSON reports and SOAR-oriented artifacts; VirusTotal enrichment is optional, with caching and offline support.

**My part:** built the file-based analysis workflow with configurable detections and reporting.

`Python` `Scapy` `YAML` `pytest`

[Repository](https://github.com/maissahamdi047-sys/PyHunter)

</td>
<td width="50%" valign="top">

### 🌐 Backbone
**Multi-site network architecture** · `Complete` · Team project

GNS3 design with an IP/MPLS backbone (LDP, VRF, MP-BGP), a redundant HQ LAN and two branches: VLAN trunking, EtherChannel, HSRP, OSPF, DHCP, AAA, Syslog, NTP and Zabbix monitoring.

**My part:** team design and implementation of the lab.

`GNS3` `Cisco IOS` `MPLS` `OSPF` `Zabbix` `VMware`

[Repository](https://github.com/maissahamdi047-sys/Network-Architecture-and-Security) · [Report (PDF)](https://github.com/maissahamdi047-sys/Network-Architecture-and-Security/blob/main/mpls_1.pdf)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ☁️ MediCare Tunis
**AWS infrastructure as code** · `Complete`

Terraform project for a small healthcare-business environment: VPC with public/private subnets, EC2, S3, encryption, IAM, CloudTrail, CloudWatch, Application Load Balancer and AWS WAF. CloudFront, GuardDuty, Config, Security Hub, Inspector and Backup are configurable options, not enabled in every deployment.

**My part:** infrastructure design and security controls in Terraform.

`Terraform` `AWS`

[Repository](https://github.com/maissahamdi047-sys/Terraform_AWS_MediCare_Tunis)

</td>
<td width="50%" valign="top">

### 🔁 Always-On
**Highly available hosting platform** · `Complete`

Help desk and shop on two VMs behind a Keepalived virtual IP and HAProxy, with PostgreSQL 16 streaming replication and automatic failover, Redis Sentinel and Prometheus/Grafana monitoring.

**My part:** built and integrated the high-availability components.

`Docker Compose` `Flask` `HAProxy` `Keepalived` `PostgreSQL` `Redis Sentinel` `Prometheus` `Grafana`

[Repository](https://github.com/maissahamdi047-sys/Plateforme-hebergement-HA)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 🏰 Domain Control
**Active Directory security lab** · `Complete`

Authorized assessment of the deliberately vulnerable **GOAD** multi-domain lab: ten documented findings and full compromise of the `north` child domain, focused on attack-path analysis in an isolated learning environment.

`Nmap` `NetExec` `BloodHound` `Impacket` `Responder` `Kali Linux` · [Repository](https://github.com/maissahamdi047-sys/GOAD_Lab)

</td>
</tr>
</table>

> Offensive-security work is limited to authorized, isolated labs and educational environments.

---

## ⬡ Technology toolkit

<div align="center">

**Programming**<br/>
<img src="https://skillicons.dev/icons?i=python&theme=dark" width="48" height="48" alt="Python" title="Python" />&nbsp;<img src="https://skillicons.dev/icons?i=java&theme=dark" width="48" height="48" alt="Java" title="Java" />&nbsp;<img src="https://skillicons.dev/icons?i=php&theme=dark" width="48" height="48" alt="PHP" title="PHP" />&nbsp;<img src="https://skillicons.dev/icons?i=js&theme=dark" width="48" height="48" alt="JavaScript" title="JavaScript" />

**Frameworks**<br/>
<img src="https://skillicons.dev/icons?i=spring&theme=dark" width="48" height="48" alt="Spring Boot" title="Spring Boot" />&nbsp;<img src="https://skillicons.dev/icons?i=nextjs&theme=dark" width="48" height="48" alt="Next.js" title="Next.js" />&nbsp;<img src="https://skillicons.dev/icons?i=fastapi&theme=dark" width="48" height="48" alt="FastAPI" title="FastAPI" />&nbsp;<img src="https://skillicons.dev/icons?i=flask&theme=dark" width="48" height="48" alt="Flask" title="Flask" />

**DevSecOps**<br/>
<img src="https://skillicons.dev/icons?i=docker&theme=dark" width="48" height="48" alt="Docker" title="Docker" />&nbsp;<img src="https://skillicons.dev/icons?i=githubactions&theme=dark" width="48" height="48" alt="GitHub Actions" title="GitHub Actions" />&nbsp;<img src="https://skillicons.dev/icons?i=git&theme=dark" width="48" height="48" alt="Git" title="Git" />&nbsp;<img src="./assets/icons/semgrep.png" width="48" height="48" alt="Semgrep" title="Semgrep" />&nbsp;<img src="./assets/icons/trivy.png" width="48" height="48" alt="Trivy" title="Trivy" />&nbsp;<img src="./assets/icons/owasp.png" width="48" height="48" alt="OWASP Dependency-Check" title="OWASP Dependency-Check" /><br/>
<sub>Semgrep · Gitleaks · Trivy · OWASP Dependency-Check</sub>

**SOC & Blue Team**<br/>
<img src="./assets/icons/wazuh.png" width="48" height="48" alt="Wazuh" title="Wazuh" />&nbsp;<img src="./assets/icons/thehive.png" width="48" height="48" alt="TheHive" title="TheHive" />&nbsp;<img src="./assets/icons/shuffle.png" width="48" height="48" alt="Shuffle" title="Shuffle" />&nbsp;<img src="./assets/icons/pfsense.png" width="48" height="48" alt="pfSense" title="pfSense" /><br/>
<sub>Wazuh · Suricata · TheHive · Shuffle · pfSense</sub>

**Networking**<br/>
<img src="./assets/icons/cisco.png" width="48" height="48" alt="Cisco IOS" title="Cisco IOS" />&nbsp;<img src="./assets/icons/gns3.png" width="48" height="48" alt="GNS3" title="GNS3" /><br/>
<sub>Cisco IOS · GNS3 · MPLS · OSPF / BGP · VLAN</sub>

**Cloud & Infrastructure**<br/>
<img src="https://skillicons.dev/icons?i=aws&theme=dark" width="48" height="48" alt="AWS" title="AWS" />&nbsp;<img src="https://skillicons.dev/icons?i=terraform&theme=dark" width="48" height="48" alt="Terraform" title="Terraform" />&nbsp;<img src="https://skillicons.dev/icons?i=linux&theme=dark" width="48" height="48" alt="Linux" title="Linux" />&nbsp;<img src="./assets/icons/vmware.png" width="48" height="48" alt="VMware" title="VMware" />&nbsp;<img src="./assets/icons/haproxy.png" width="48" height="48" alt="HAProxy" title="HAProxy" />&nbsp;<img src="./assets/icons/keepalived.png" width="48" height="48" alt="Keepalived" title="Keepalived" /><br/>
<sub>AWS · Terraform · Linux · VMware · HAProxy · Keepalived</sub>

**Monitoring**<br/>
<img src="https://skillicons.dev/icons?i=prometheus&theme=dark" width="48" height="48" alt="Prometheus" title="Prometheus" />&nbsp;<img src="https://skillicons.dev/icons?i=grafana&theme=dark" width="48" height="48" alt="Grafana" title="Grafana" />&nbsp;<img src="./assets/icons/zabbix.png" width="48" height="48" alt="Zabbix" title="Zabbix" />&nbsp;<img src="./assets/icons/cloudwatch.png" width="48" height="48" alt="Amazon CloudWatch" title="Amazon CloudWatch" /><br/>
<sub>Prometheus · Grafana · Zabbix · CloudWatch</sub>

**Databases**<br/>
<img src="https://skillicons.dev/icons?i=mysql&theme=dark" width="48" height="48" alt="MySQL" title="MySQL" />&nbsp;<img src="https://skillicons.dev/icons?i=postgresql&theme=dark" width="48" height="48" alt="PostgreSQL" title="PostgreSQL" />&nbsp;<img src="https://skillicons.dev/icons?i=redis&theme=dark" width="48" height="48" alt="Redis" title="Redis" />

**Offensive lab tools**<br/>
<img src="https://skillicons.dev/icons?i=kali&theme=dark" width="48" height="48" alt="Kali Linux" title="Kali Linux" />&nbsp;<img src="./assets/icons/nmap.png" width="48" height="48" alt="Nmap" title="Nmap" />&nbsp;<img src="./assets/icons/bloodhound.png" width="48" height="48" alt="BloodHound" title="BloodHound" />&nbsp;<img src="./assets/icons/netexec.png" width="48" height="48" alt="NetExec" title="NetExec" /><br/>
<sub>Kali Linux · Nmap · BloodHound · Impacket · NetExec · Responder</sub>

<sub>Offensive tools are used only in authorized, isolated lab environments.</sub>

</div>
## ◌ Learning & practice

| Topic | Where I practice it |
|---|---|
| **MITRE ATT&CK** | Detection and malware-behavior analysis in project work |
| **OWASP Top 10 (2021)** | Hands-on assessment with OWASP Juice Shop |
| **Active Directory security** | Attack paths and layered remediation in an isolated lab |
| **Business continuity** | ISO 22301 documentation and project practice |

---

## ◇ GitHub activity

<div align="center">

<img src="https://ghchart.rshah.org/C2185B/maissahamdi047-sys" alt="Maissa Hamdi's GitHub contribution graph" width="92%" />

</div>

---

## ✉ Let's connect

<div align="center">

**PFE internship · 2026–2027** &nbsp;|&nbsp; DevSecOps · SOC / Blue Team · Network Security · Cloud Security

<a href="mailto:maissahamdi047@gmail.com"><img src="https://img.shields.io/badge/Email-maissahamdi047%40gmail.com-C2185B?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/maissa-hamdi-04a75a390"><img src="https://img.shields.io/badge/LinkedIn-Maissa%20Hamdi-6A1B4D?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:D46A9F,50:6A1B4D,100:1A0B2E&height=110&section=footer" width="100%" alt="Gradient footer" />

</div>
