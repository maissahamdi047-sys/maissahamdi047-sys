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

| Domain | Tools |
|:---|:---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-6A1B4D?style=flat-square&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-6A1B4D?style=flat-square&logo=openjdk&logoColor=white) ![PHP](https://img.shields.io/badge/PHP-6A1B4D?style=flat-square&logo=php&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-6A1B4D?style=flat-square&logo=javascript&logoColor=white) |
| **Frameworks** | ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-C2185B?style=flat-square&logo=springboot&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-C2185B?style=flat-square&logo=nextdotjs&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-C2185B?style=flat-square&logo=fastapi&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-C2185B?style=flat-square&logo=flask&logoColor=white) |
| **DevSecOps** | ![Docker](https://img.shields.io/badge/Docker-D46A9F?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-D46A9F?style=flat-square&logo=githubactions&logoColor=white) ![Git](https://img.shields.io/badge/Git-D46A9F?style=flat-square&logo=git&logoColor=white) ![Semgrep](https://img.shields.io/badge/Semgrep-D46A9F?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0xMiAzbDggM3Y2YzAgNS0zLjUgOC04IDktNC41LTEtOC00LTgtOVY2eiIvPjxwYXRoIGQ9Ik04LjUgMTJsMi41IDIuNSA0LjUtNSIvPjwvc3ZnPg%3D%3D) ![Gitleaks](https://img.shields.io/badge/Gitleaks-D46A9F?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0xMiAzbDggM3Y2YzAgNS0zLjUgOC04IDktNC41LTEtOC00LTgtOVY2eiIvPjxwYXRoIGQ9Ik04LjUgMTJsMi41IDIuNSA0LjUtNSIvPjwvc3ZnPg%3D%3D) ![Trivy](https://img.shields.io/badge/Trivy-D46A9F?style=flat-square&logo=trivy&logoColor=white) ![OWASP Dependency-Check](https://img.shields.io/badge/OWASP%20Dependency--Check-D46A9F?style=flat-square&logo=owasp&logoColor=white) |
| **SOC & Blue Team** | ![Wazuh](https://img.shields.io/badge/Wazuh-2A1030?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0yIDEyczQtNyAxMC03IDEwIDcgMTAgNy00IDctMTAgN1MyIDEyIDIgMTJ6Ii8%2BPGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iMyIvPjwvc3ZnPg%3D%3D) ![Suricata](https://img.shields.io/badge/Suricata-2A1030?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0yIDEyczQtNyAxMC03IDEwIDcgMTAgNy00IDctMTAgN1MyIDEyIDIgMTJ6Ii8%2BPGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iMyIvPjwvc3ZnPg%3D%3D) ![TheHive](https://img.shields.io/badge/TheHive-2A1030?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0yIDEyczQtNyAxMC03IDEwIDcgMTAgNy00IDctMTAgN1MyIDEyIDIgMTJ6Ii8%2BPGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iMyIvPjwvc3ZnPg%3D%3D) ![Shuffle](https://img.shields.io/badge/Shuffle-2A1030?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0yIDEyczQtNyAxMC03IDEwIDcgMTAgNy00IDctMTAgN1MyIDEyIDIgMTJ6Ii8%2BPGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iMyIvPjwvc3ZnPg%3D%3D) ![pfSense](https://img.shields.io/badge/pfSense-2A1030?style=flat-square&logo=pfsense&logoColor=white) |
| **Networking** | ![Cisco IOS](https://img.shields.io/badge/Cisco%20IOS-6A1B4D?style=flat-square&logo=cisco&logoColor=white) ![GNS3](https://img.shields.io/badge/GNS3-6A1B4D?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxjaXJjbGUgY3g9IjYiIGN5PSI2IiByPSIyLjUiLz48Y2lyY2xlIGN4PSIxOCIgY3k9IjYiIHI9IjIuNSIvPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTgiIHI9IjIuNSIvPjxwYXRoIGQ9Ik04LjUgNmg3TTcuMiA4LjJsMy42IDcuNk0xNi44IDguMmwtMy42IDcuNiIvPjwvc3ZnPg%3D%3D) ![MPLS](https://img.shields.io/badge/MPLS-6A1B4D?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxjaXJjbGUgY3g9IjYiIGN5PSI2IiByPSIyLjUiLz48Y2lyY2xlIGN4PSIxOCIgY3k9IjYiIHI9IjIuNSIvPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTgiIHI9IjIuNSIvPjxwYXRoIGQ9Ik04LjUgNmg3TTcuMiA4LjJsMy42IDcuNk0xNi44IDguMmwtMy42IDcuNiIvPjwvc3ZnPg%3D%3D) ![OSPF / BGP](https://img.shields.io/badge/OSPF%20%2F%20BGP-6A1B4D?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxjaXJjbGUgY3g9IjYiIGN5PSI2IiByPSIyLjUiLz48Y2lyY2xlIGN4PSIxOCIgY3k9IjYiIHI9IjIuNSIvPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTgiIHI9IjIuNSIvPjxwYXRoIGQ9Ik04LjUgNmg3TTcuMiA4LjJsMy42IDcuNk0xNi44IDguMmwtMy42IDcuNiIvPjwvc3ZnPg%3D%3D) ![VLAN](https://img.shields.io/badge/VLAN-6A1B4D?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxjaXJjbGUgY3g9IjYiIGN5PSI2IiByPSIyLjUiLz48Y2lyY2xlIGN4PSIxOCIgY3k9IjYiIHI9IjIuNSIvPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTgiIHI9IjIuNSIvPjxwYXRoIGQ9Ik04LjUgNmg3TTcuMiA4LjJsMy42IDcuNk0xNi44IDguMmwtMy42IDcuNiIvPjwvc3ZnPg%3D%3D) |
| **Cloud & Infrastructure** | ![AWS](https://img.shields.io/badge/AWS-C2185B?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik03IDE4YTQgNCAwIDAgMS0uNS04QTYgNiAwIDAgMSAxOCA5LjUgNC41IDQuNSAwIDAgMSAxNy41IDE4eiIvPjwvc3ZnPg%3D%3D) ![Terraform](https://img.shields.io/badge/Terraform-C2185B?style=flat-square&logo=terraform&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-C2185B?style=flat-square&logo=linux&logoColor=white) ![VMware](https://img.shields.io/badge/VMware-C2185B?style=flat-square&logo=vmware&logoColor=white) ![HAProxy](https://img.shields.io/badge/HAProxy-C2185B?style=flat-square&logo=haproxy&logoColor=white) ![Keepalived](https://img.shields.io/badge/Keepalived-C2185B?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxjaXJjbGUgY3g9IjYiIGN5PSI2IiByPSIyLjUiLz48Y2lyY2xlIGN4PSIxOCIgY3k9IjYiIHI9IjIuNSIvPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTgiIHI9IjIuNSIvPjxwYXRoIGQ9Ik04LjUgNmg3TTcuMiA4LjJsMy42IDcuNk0xNi44IDguMmwtMy42IDcuNiIvPjwvc3ZnPg%3D%3D) |
| **Monitoring** | ![Prometheus](https://img.shields.io/badge/Prometheus-D46A9F?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-D46A9F?style=flat-square&logo=grafana&logoColor=white) ![Zabbix](https://img.shields.io/badge/Zabbix-D46A9F?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0yIDEyaDVsMi41LTYgNSAxMiAyLjUtNkgyMiIvPjwvc3ZnPg%3D%3D) ![CloudWatch](https://img.shields.io/badge/CloudWatch-D46A9F?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik03IDE4YTQgNCAwIDAgMS0uNS04QTYgNiAwIDAgMSAxOCA5LjUgNC41IDQuNSAwIDAgMSAxNy41IDE4eiIvPjwvc3ZnPg%3D%3D) |
| **Databases** | ![MySQL](https://img.shields.io/badge/MySQL-2A1030?style=flat-square&logo=mysql&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-2A1030?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-2A1030?style=flat-square&logo=redis&logoColor=white) |
| **Offensive lab tools** | ![Kali Linux](https://img.shields.io/badge/Kali%20Linux-6A1B4D?style=flat-square&logo=kalilinux&logoColor=white) ![Nmap](https://img.shields.io/badge/Nmap-6A1B4D?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxyZWN0IHg9IjMiIHk9IjQiIHdpZHRoPSIxOCIgaGVpZ2h0PSIxNiIgcng9IjIiLz48cGF0aCBkPSJNNyA5bDMgMy0zIDNNMTMgMTVoNCIvPjwvc3ZnPg%3D%3D) ![BloodHound](https://img.shields.io/badge/BloodHound-6A1B4D?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxyZWN0IHg9IjMiIHk9IjQiIHdpZHRoPSIxOCIgaGVpZ2h0PSIxNiIgcng9IjIiLz48cGF0aCBkPSJNNyA5bDMgMy0zIDNNMTMgMTVoNCIvPjwvc3ZnPg%3D%3D) ![Impacket](https://img.shields.io/badge/Impacket-6A1B4D?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxyZWN0IHg9IjMiIHk9IjQiIHdpZHRoPSIxOCIgaGVpZ2h0PSIxNiIgcng9IjIiLz48cGF0aCBkPSJNNyA5bDMgMy0zIDNNMTMgMTVoNCIvPjwvc3ZnPg%3D%3D) ![NetExec](https://img.shields.io/badge/NetExec-6A1B4D?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxyZWN0IHg9IjMiIHk9IjQiIHdpZHRoPSIxOCIgaGVpZ2h0PSIxNiIgcng9IjIiLz48cGF0aCBkPSJNNyA5bDMgMy0zIDNNMTMgMTVoNCIvPjwvc3ZnPg%3D%3D) ![Responder](https://img.shields.io/badge/Responder-6A1B4D?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxyZWN0IHg9IjMiIHk9IjQiIHdpZHRoPSIxOCIgaGVpZ2h0PSIxNiIgcng9IjIiLz48cGF0aCBkPSJNNyA5bDMgMy0zIDNNMTMgMTVoNCIvPjwvc3ZnPg%3D%3D) |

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
