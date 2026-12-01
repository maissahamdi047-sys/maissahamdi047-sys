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
| **DevSecOps** | ![Docker](https://img.shields.io/badge/Docker-D46A9F?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-D46A9F?style=flat-square&logo=githubactions&logoColor=white) ![Git](https://img.shields.io/badge/Git-D46A9F?style=flat-square&logo=git&logoColor=white) ![Semgrep](https://img.shields.io/badge/Semgrep-D46A9F?style=flat-square&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAASFBMVEUQoX4RsosVzaAHSDcPlHQPpIAMgWQGPzEAAAASvJITxZkQqYMFOCsKZU8CFxEDJBwNiGoOl3YELCIIWkcLdFsIVkIMfGAPon6udbrkAAAAGHRSTlPE2%2F8qm7x2IwD5%2Fs0bUAYNjawSRWg6cbgLjxKwAAABGUlEQVR42r2Ta6%2FCIAyG5y5KKfeB%2B%2F%2F%2FVNoyhicnMfGDTZaN9pHeXif1waYfAt4GAHwW10PGRoATSAG01vTcsiDLwY4G2PrdrCJGKRdm8QiQdYtpeRm1tS%2B5YW8nPJARbcIMlA%2B2jYDETp0NFRZqwBaO34qXLqoPODFbvW4H8kTX2vScP%2FXurOY49jlYOtphNFHq6ABn8AOwc4JrklTP28A9Ac8BGPn%2FAPx0A9eQ%2FtZwXACf8wAgd%2FHogIOxK54DGbquB84BZozrPc7HOUkuqu7ibpxyi0xpTTROm5qiyrlNBNkm%2BFXzshFFD%2FZdDzVdPD1NUWVUFCbW0KioWsedfk%2BGbW9mZc%2BlaldyxJiXax7Jhmn66T%2Fra%2BAF3RYklwjDKGgAAAAASUVORK5CYII%3D) ![Gitleaks](https://img.shields.io/badge/Gitleaks-D46A9F?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0xMiAzbDggM3Y2YzAgNS0zLjUgOC04IDktNC41LTEtOC00LTgtOVY2eiIvPjxwYXRoIGQ9Ik04LjUgMTJsMi41IDIuNSA0LjUtNSIvPjwvc3ZnPg%3D%3D) ![Trivy](https://img.shields.io/badge/Trivy-D46A9F?style=flat-square&logo=trivy&logoColor=white) ![OWASP Dependency-Check](https://img.shields.io/badge/OWASP%20Dependency--Check-D46A9F?style=flat-square&logo=owasp&logoColor=white) |
| **SOC & Blue Team** | ![Wazuh](https://img.shields.io/badge/Wazuh-2A1030?style=flat-square&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAASFBMVEUNIDwgT5QmX7A1hfgAAAEQKk45kP4dSYgrbMohVJwKGzIXOWsuddoweuIxfekjWactcdMaQnsaQ30TMVsTL1cgUZYnY7kGEB6jsCoJAAAAGHRSTlMPXIL9ABn%2BTatlCjDE0%2BN0tz5BIiBcjgRqeB8yAAABHUlEQVR42oWTWZLEIAhA0yPuW9Lp5f43HcRotNRqPoSUL2zCBj9ka2z%2BVoGxoDSfAnZnVdwxAHwXrBHheQ882SCyBaQYAaFv4Dm5R0IWgLOF8AtwK8BnwIoVIA4CkoO3keTTKDyVKUFdAujjD77pBt2hsndWHAFNFoCi0g3aBmIBNAKKrDP1ykDiVJO2QiCQFfFfB%2BaBPZOw1TQDArUiHzEDMIK3ja8AphNPiMIARvh0QChvgxl49I%2FtY10IVdKhnu9ZKZuL22uZVIKuCs9YyixNsRghj4FDz5lmr9Lq5M1Stx2pD7dXbQgc68eS%2Bbn9Cgi%2FBsaWkZPzkdP30OrZ0MZ27OUI6H5xXr534u2wekczu07Ol1dfy3sutnsq%2F6kxElCfiMt8AAAAAElFTkSuQmCC) ![Suricata](https://img.shields.io/badge/Suricata-2A1030?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0yIDEyczQtNyAxMC03IDEwIDcgMTAgNy00IDctMTAgN1MyIDEyIDIgMTJ6Ii8%2BPGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iMyIvPjwvc3ZnPg%3D%3D) ![TheHive](https://img.shields.io/badge/TheHive-2A1030?style=flat-square&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAASFBMVEX00S8AAADwzSr01kz%2B%2Ffn45pP67K7%2F4TP888r23WpTRxBYSxF8axiPehuZhB7LribYuSnhwSsTEAPyyxv34Hmiix778L0AAAAq1hk0AAAAGHRSTlP%2BAPr%2F%2F%2F%2F%2F%2F%2F%2F%2FHSFBV2Swx9QB%2F%2F9w%2FwBx0hP0AAABNElEQVR42oWTB5LFIAhA%2BYAtzbSf%2Bx91sZC4md2RzFjgSRAQPh2BZj0sEUXiMvwF7NMKt6zT%2FgbGzUE6DmV02%2FgbmJPh8ZDWcwt8XWsuiPs%2BwOxe5oy4WYERqv09jQXYt6pCY7OYuoVtz8BUf4DhkpEAbKgKN2VgVQeewCAaIq8u1gQM1X4YcwADMOVVIQYBlgIgeBnIWpKtV90iQKwbe6KEySwh4mkrEAXQS11yFIP3EiFqFIANQJdYUpLl03u0AByiNXIRbyQSVbZA8s8mkGGhoAGipoGYmUTSpImIzzUlT8wWrU3znanlSVR2ECgEOm8XJVGaarR8oRERF75NtRYLkZDOEE6SgmFbrM9dbgTxztp8Uu53w6RaGLo32jBty5XGfrdcv2n7bd9%2FOP2n13%2B8%2F8kPm2AKeD3iMH4AAAAASUVORK5CYII%3D) ![Shuffle](https://img.shields.io/badge/Shuffle-2A1030?style=flat-square&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAASFBMVEX%2Bg0MBAAAgEQlEIxLtej7%2FkErwe0AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADLueesAAAAGHRSTlP9AAQS3f%2FiAAAAAAAAAAAAAAAAAAAAAABZ0DMCAAAAUElEQVR42tXS0Q4AEAiF4Qjv%2F8hG2M6o7tr8V82%2BCyxKTpTI7CvQstIGxfuHOMAzmAFwHXMVgc9cQA4FlGhA9yUPeDwNgVYk0Fal%2Fbf2FnDqySsCzdmKzCgAAAAASUVORK5CYII%3D) ![pfSense](https://img.shields.io/badge/pfSense-2A1030?style=flat-square&logo=pfsense&logoColor=white) |
| **Networking** | ![Cisco IOS](https://img.shields.io/badge/Cisco%20IOS-6A1B4D?style=flat-square&logo=cisco&logoColor=white) ![GNS3](https://img.shields.io/badge/GNS3-6A1B4D?style=flat-square&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAASFBMVEUcj85aW8gKGywYLlEeZZwTTXRZULkTXogsbrU8bcMxNHBXN5lHSJ0GRl0Hg6xCNII9OIAIi7ZJKHZuOrEAAABJZ8c0eMgIpda4foykAAAAGHRSTlP6%2FQ0rmlbqc9D5VaKkNbBwcMdjxQD9%2FP%2Bk8JF6AAABXElEQVR42oWT6YKDIAyEQw5A69o9FN%2F%2FTXeCYumx3ekPC3yZBAi0%2FCN6GMvP5VveAZcAXeQdEGME8icQ3QFI5JcAX8NVxF1AySPAV0zXwNGJ6ZPvAJ7cXJZxxGAKAJaxB6RmDviuCBxXwJN2QJ0Bg2CfljXg1zlIXcfccQC6QrGrIa6H4sG79LaLcT2VhdncbVjtBjQDOHuikED1JylhcAWRkHMpw5BVk5mJHICWoUDKpfAiir9EVBQ%2BB5BLlSSqadnU5C7FDpAYKS%2Bs6alhyiGRXDKljNSSc75dVqay57WFObk5k7DQeVBKVKsiapmTsXI678IqoItQazXDQC03gCuA2gyRx2Vo77Dn8CG2YUd7IOzjBHYLLx6ftr%2BZutu0zQlEcDshnneD1jDqxKatSE61pr7lUiU2UlxS%2Btq2LT22vfmyM1Vkzw8HtltbTvzyZfFH0nnur%2FLF03vSLyQAOfecOtNYAAAAAElFTkSuQmCC) ![MPLS](https://img.shields.io/badge/MPLS-6A1B4D?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxjaXJjbGUgY3g9IjYiIGN5PSI2IiByPSIyLjUiLz48Y2lyY2xlIGN4PSIxOCIgY3k9IjYiIHI9IjIuNSIvPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTgiIHI9IjIuNSIvPjxwYXRoIGQ9Ik04LjUgNmg3TTcuMiA4LjJsMy42IDcuNk0xNi44IDguMmwtMy42IDcuNiIvPjwvc3ZnPg%3D%3D) ![OSPF / BGP](https://img.shields.io/badge/OSPF%20%2F%20BGP-6A1B4D?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxjaXJjbGUgY3g9IjYiIGN5PSI2IiByPSIyLjUiLz48Y2lyY2xlIGN4PSIxOCIgY3k9IjYiIHI9IjIuNSIvPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTgiIHI9IjIuNSIvPjxwYXRoIGQ9Ik04LjUgNmg3TTcuMiA4LjJsMy42IDcuNk0xNi44IDguMmwtMy42IDcuNiIvPjwvc3ZnPg%3D%3D) ![VLAN](https://img.shields.io/badge/VLAN-6A1B4D?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxjaXJjbGUgY3g9IjYiIGN5PSI2IiByPSIyLjUiLz48Y2lyY2xlIGN4PSIxOCIgY3k9IjYiIHI9IjIuNSIvPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTgiIHI9IjIuNSIvPjxwYXRoIGQ9Ik04LjUgNmg3TTcuMiA4LjJsMy42IDcuNk0xNi44IDguMmwtMy42IDcuNiIvPjwvc3ZnPg%3D%3D) |
| **Cloud & Infrastructure** | ![AWS](https://img.shields.io/badge/AWS-C2185B?style=flat-square&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAASFBMVEXKyspRUVGdXwBUMwCVlZUtGwDkiwBxRQDKewC5ubnk5OS7cQDXgQAAAAD8%2FPwXFRF0dHMqKir7mAD%2FqADn5%2Bc3NzdoaGimpqYy9KkeAAAAGHRSTlOhGmEcWAjMMqCHzIm1APkCNAf3%2F9IMK2wCHwD7AAABDUlEQVR42t2TSXLEIAxFAWE8dDRgpvvfNBLpxEmqM6xbCwzSK%2F0vVdnhH%2BGeBoiVyHkUx4jeNcRsL9IkTyDXIfEg9uQRd4qoxexpdNnbJWFVGsi1asZVBb94yJxJLN%2BoExsZKbbLA1GtCgixVCafTWuohf4GCMWcuwJaGBGryGyfxWnOAGfvTIof8RAczu13%2FenHmnlsztyrVlO7ptCbGY8TaLoGEmc30oNJbeoU1x6Qfc%2FIbEL5%2FcDWxf9z1ctPpTVst6BACPywDmFdX4pJhBQedwGEc3qAVLb1G8MQzk27302uqZQUAsBiAap%2BlgTIiT%2BmgNtZNE6N%2BQ1gSfg85gJhSwakbVaf7r%2F4NV4BaDcyP6u8IvUAAAAASUVORK5CYII%3D) ![Terraform](https://img.shields.io/badge/Terraform-C2185B?style=flat-square&logo=terraform&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-C2185B?style=flat-square&logo=linux&logoColor=white) ![VMware](https://img.shields.io/badge/VMware-C2185B?style=flat-square&logo=vmware&logoColor=white) ![HAProxy](https://img.shields.io/badge/HAProxy-C2185B?style=flat-square&logo=haproxy&logoColor=white) ![Keepalived](https://img.shields.io/badge/Keepalived-C2185B?style=flat-square&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAASFBMVEUBAQH4liAlISEFBAQMCwtgXV3Z2Nehn59QMg%2F3zZLDdBdtaWb1sl9sRxpLS0ujYxaBfHe0bBWcm5tLSUrXmk9APT2NfGnIyMgpEWCgAAAAGHRSTlMC%2BfRemPn5%2Bx7znFD7MCJv8o2sirl7UKpjjBDJAAAAwUlEQVR42u2RaxKDIAyEA%2BERROuj1t7%2Fpl1EijrOeAGXX0k%2BFpIQPaqSUSnVdCV8TX6w7129UVlzDifnAVhrSl0VtUFw3aHuPQCt6%2F1eSHoAgegLICL9AbB6COr5dVkBOGzOOlvAYCyPtcFFinGLOFvAQAyTwWFN2iPHxIbZbBYASKckEB60tcihDIj%2FgCA2nDzIUhoAzFImA%2Fs%2FEC3OudMfahf9HLrU5amLwxxw2Z3ncJjkcjXJ3S7kehf323x0rx8gBQatRr75EwAAAABJRU5ErkJggg%3D%3D) |
| **Monitoring** | ![Prometheus](https://img.shields.io/badge/Prometheus-D46A9F?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-D46A9F?style=flat-square&logo=grafana&logoColor=white) ![Zabbix](https://img.shields.io/badge/Zabbix-D46A9F?style=flat-square&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAASFBMVEUAAADRAQHul5fXFhbyt7foeXniVlbwqKjbKircMzPlZ2fgR0f1x8frh4f30dHfRET%2B%2BvoAAAAAAAAAAAAAAAAAAAAAAAAAAABEy5Z%2FAAAAGHRSTlMA%2Bf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwAAAAAAAABmOzDfAAAAhklEQVR42u2PuQ7DMAxDQ52%2B4vT%2Fv7Z067nomCFvICSIoOnjeLgP%2BMkyNDnTAavQFKmgXDgRDa3jm6Cjok9HMfSEoQyYwiKxDRmAqKgOt8BwBtJQXroNJx%2FQGbxZDaFcglTEjN3BoHBpnmWlK9dJqaZWPgYhzRnnhVNfe7Cks1fDP998uAtvVIEDibqkTXYAAAAASUVORK5CYII%3D) ![CloudWatch](https://img.shields.io/badge/CloudWatch-D46A9F?style=flat-square&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAASFBMVEXka5j30%2BDWR37TJ2gAAADmOXjFF1v0RYPdMnG8ElbMHWDtQH7sl7fuqcPriK21DVH1xtfjKGzxtMvZVYjme6Ptob7GClPmU4n0%2F0kGAAAAGHRSTlP%2F%2F%2F%2F%2FAP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F84vapSAAABRUlEQVR42oXSi5KDIAwFUCwlZTHJIoL%2B%2F59uAvjq1O2d8THjMRCjeX6JeVqJ997tGcfXkQ7uxQZuxQ7uxAFU2Gl6F2dgnWFep6s4AcuxMMZ0rXGAwNGHylxbqIkDzLFtNHAyaHaxAyATvBJnh5gju7GJA6TH1svLTeMgRxUCQn2eB9%2BBnNxE0Ux1FQUiAJPfmllzll5N5CoEQLAwpyX0r5EIMZGb3LDqThWAXdBAfz8ykhDpFWuJNwCIhN5jKQgnEBZTllYgMYH2zMm2bVYgiWbRiyU0QaaSC63o3AnYRJpZll9qBZJmO%2FipAh6zxCITyzyoEPgddNEqxaxdcIoc6h9UQRP6wSz4VBDLIHtEHUwHvUYQE2DOeQaM0pCKDk7C6tUCx6SLeAG%2FF7FNRArV0Sn4LNpdA59FSwP%2FiA7uxQZuhYAv%2BQOOFBzE2gCLTgAAAABJRU5ErkJggg%3D%3D) |
| **Databases** | ![MySQL](https://img.shields.io/badge/MySQL-2A1030?style=flat-square&logo=mysql&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-2A1030?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-2A1030?style=flat-square&logo=redis&logoColor=white) |
| **Offensive lab tools** | ![Kali Linux](https://img.shields.io/badge/Kali%20Linux-6A1B4D?style=flat-square&logo=kalilinux&logoColor=white) ![Nmap](https://img.shields.io/badge/Nmap-6A1B4D?style=flat-square&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAASFBMVEXX7fWc0uozSVV3udB1m6xHaXk8Xm9Yd4ZulaeIq7ogLTSOuc1CVl9RaHQqO0NWd4eGprV%2BwdUBAQEOExS11uTP6PGRxdioy9rLU8y5AAAAGHRSTlP%2B%2FjD17FZM%2F6XbFfg5%2Fx92uP8AAv38%2FfzQhdR8AAABAUlEQVR42sWT23KEMAiGgUTjebeGw%2Fu%2FaUGnnd2OY3rV%2FjcG%2BfILJMLeEPwzUOstUEO3Dk1gbwKOvAPTtiz9stXrLmr3ZAGX2EAXDt0cuUP%2BHJcfDtvoCVZNKX2oupM8p1fgwSCoKQANTFGAu29g8u1s7Jk5lzKrW3goMkxnDWRel8eMpmVdi9oRmYhROBBH4PUBo5aci3tFFJuYHFC2%2BWwPwPK6ZjuWrtlYHRhVEeOVMKCNozHEPAQQVQcHKvVDQgxfPhR5NtT8oOlrUJUG55kxgOgH8ZzmyyQpY3iGfJHp4rh7%2F9Cp1F8ft1fTuXqqv7wwDaDe38laG8DeBP7w3%2FwETbZBY030RCoAAAAASUVORK5CYII%3D) ![BloodHound](https://img.shields.io/badge/BloodHound-6A1B4D?style=flat-square&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgBAMAAACBVGfHAAAAMFBMVEUwDg7oRkZdGxumMTG7Nzd6JCQAAADwR0eyNDTFOjrRPT2XLCyGKChJFRXZQEBwISGer4sUAAAAEHRSTlML5yh6pEQA%2BJGxyWpTGNM5I0PKWwAAAWFJREFUeNpjTGNABUwMpAswFqCrUEAVYDa58QFNxSs0LUzsExgYjq9cABNg%2BbmAKfQzt5rQ%2FTyI6Uwsgf%2F2XGo%2FK%2Fe%2BIwpiqPF%2FhR8v9%2Fttrn13VeADxGE3eM9IntZcI9DwFuZS7nhXk%2FPX%2FnB%2FUWBgYGBhYPj1OuQ015eVIrldAm8TGJiNGZgN2FT2lj6S%2BGbWr%2FGCgYmBgeHuXov%2FZWV%2FQ5T2Mi1gYGFgYPsrU3xm4b6G36VyezdsYGJgyOZ58EOj9YsRT8NjseMMzMZ%2FbnPEXPj7g0tM6t2Fiz5nmI1Z2f%2FtOFOkeG2DGu%2FnO4o%2FmBgYN0QezlvA8M9JyfFbZoIBE0Ps5AnPPyxg%2BM1y7gzT5QQGJgaHvTJxDz58KPtp8Mj4rsEBJoYMhhmMzD8v9B548OcCwwMGxjQGpye3DB9IfXv%2FiZ%2B5MqSe2Zjh%2FluGZ1wuF9i%2FWC25JH6WkRpRiS4AAPBDhGrg1XfvAAAAAElFTkSuQmCC) ![Impacket](https://img.shields.io/badge/Impacket-6A1B4D?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxyZWN0IHg9IjMiIHk9IjQiIHdpZHRoPSIxOCIgaGVpZ2h0PSIxNiIgcng9IjIiLz48cGF0aCBkPSJNNyA5bDMgMy0zIDNNMTMgMTVoNCIvPjwvc3ZnPg%3D%3D) ![NetExec](https://img.shields.io/badge/NetExec-6A1B4D?style=flat-square&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAASFBMVEVMHYjd0%2BnEtNl5VKg0FFxCGXc9B4GcgL%2Beg8BHG34dCzQoD0YAAABNHIxTIZGumMuUdrpwSaO5ptKJaLKjisRlOZstEVAbCjBm9%2BLeAAAAGHRSTlPl%2F%2F%2F%2BarD%2F%2F%2F%2FKIzsA%2Ff7%2F%2F%2F7%2F%2F%2F%2F%2FTx2ETn1lAAABjElEQVR42oVTi5KDIAzkoaLtQUIS8P%2F%2F9ILI1NbeXKZDgawbWDbm558wl%2FleZxOjmev%2BFfCcU4znb37eALtJKZocdcxGR7O%2FA6omUvTUPiev05TqFTBpQoOhxFiAj0WaXoDa8soNvUT7axt1APbj%2BxQBGnVMALHv7CfAnAQW%2By3QnhSmA%2BogsEUJlKLYQVEPwDYI1iUiEcZlHRRbA4wToJXMjshxll7sOIUZV4zJCQKIAKC4sTcpYD7IUIOzJhWUua2O7VkBvYBjX4oE1ghSimfXi3SAiuzIZ3SkFEAOsyfnD8QAFICyMImzzgnx0tYXgEqCFBa24BAJLC%2BB0IwS3QaFKBkrFkAHk4hKN8a4ZopCuCAK0Yo6IelKTUMoFZL0qfSOICoS0CnlfpFagE0q7NVNDHKR%2BuWGMPQLF0dcnnsNub9mDuvbc%2F88Tgrk7gfGk%2BDxYTmtfzjK84flumlVi9xeKGHuGkx326%2FSErLeba%2FnaI0zSrTGedxar26v1tvq9%2BadevNO%2Bx%2Fd%2FTV%2BAYWDM4ee%2BNrgAAAAAElFTkSuQmCC) ![Responder](https://img.shields.io/badge/Responder-6A1B4D?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxyZWN0IHg9IjMiIHk9IjQiIHdpZHRoPSIxOCIgaGVpZ2h0PSIxNiIgcng9IjIiLz48cGF0aCBkPSJNNyA5bDMgMy0zIDNNMTMgMTVoNCIvPjwvc3ZnPg%3D%3D) |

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
