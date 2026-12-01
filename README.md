<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a0b2e,50:6a1b4d,100:c2185b&height=230&section=header&animation=fadeIn&text=Maissa%20Hamdi&fontSize=54&fontColor=ffffff&fontAlignY=38&desc=Cybersecurity%20Engineering%20Student&descSize=20&descAlignY=60" width="100%" alt="Maissa Hamdi, Cybersecurity Engineering Student"/>

<a href="#featured-projects"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1400&color=D46A9F&center=true&vCenter=true&width=620&height=40&lines=DevSecOps+%26+CI%2FCD+Security;SOC+%2F+Blue+Team;Network+Security;Cloud+Security;Security+Automation" alt="DevSecOps and CI/CD Security, SOC / Blue Team, Network Security, Cloud Security, Security Automation"/></a>

TEK-UP University, Tunis · **Open to a PFE internship (2026–2027)**

![DevSecOps](https://img.shields.io/badge/DevSecOps-6a1b4d?style=flat-square)
![SOC / Blue Team](https://img.shields.io/badge/SOC_%2F_Blue_Team-6a1b4d?style=flat-square)
![Network Security](https://img.shields.io/badge/Network_Security-6a1b4d?style=flat-square)
![Cloud Security](https://img.shields.io/badge/Cloud_Security-6a1b4d?style=flat-square)
![Security Automation](https://img.shields.io/badge/Security_Automation-6a1b4d?style=flat-square)
![PFE 2026-2027](https://img.shields.io/badge/PFE_2026--2027-open_to_offers-c2185b?style=flat-square)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Maissa_Hamdi-d46a9f?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maissa-hamdi-04a75a390)
[![Email](https://img.shields.io/badge/Email-maissahamdi047%40gmail.com-c2185b?style=for-the-badge&logo=gmail&logoColor=white)](mailto:maissahamdi047@gmail.com)

[About](#about) · [Expertise](#core-expertise) · [Experience](#education--experience) · [Method](#working-method) · [Projects](#featured-projects) · [Labs](#research--security-labs) · [Skills](#technical-skills) · [Learning](#certifications--learning) · [Stats](#github-statistics) · [Contact](#contact)

</div>

---

## About

I am a cybersecurity engineering student specialising in computer systems and network security. I work across the three pillars of a modern security team: **building security into software delivery**, **detecting and responding to threats**, and **designing resilient networks**.

I currently design banking network architecture at BIAT Innovation & Technology and build a DevSecOps pipeline for an e-commerce platform. Each project is documented end to end, with architecture, tooling and validation.

> *Security is a habit built into every commit, every packet path and every alert.*

---

## Core Expertise

| | DevSecOps | SOC / Blue Team | Network Security |
|:--|:--|:--|:--|
| **Focus** | Shift security left in CI/CD | Detect, analyse, respond and automate | Segment, harden and keep available |
| **Practice** | SAST, secret scanning, SCA and container scanning on every push | Segmented lab with detection, alerting, case management and SOAR automation | VLANs, ACLs, OSPF/BGP, HSRP, MPLS, AAA/RADIUS, SNMPv3 |
| **Tools** | `Semgrep` `Gitleaks` `Dependency-Check` `Trivy` | `pfSense` `Suricata` `Wazuh` `TheHive` `Shuffle` | `Cisco IOS` `GNS3` `Zabbix` |

Complementary areas: **cloud infrastructure as code** (Terraform, AWS), **high availability**, **Active Directory attack paths** and **malware analysis**, all practised in isolated labs.

---

## Education & Experience

| | |
|:--|:--|
| **Education** | Cybersecurity Engineering (Computer Systems & Network Security), TEK-UP University, Tunis |
| **Languages** | Arabic (native) · French (B2) · English (B2) |

**Network Architecture Design Intern, Banking Infrastructure**
BIAT Innovation & Technology · La Goulette, Tunisia (hybrid) · *Jul 2025 – present*

Design and securing of a bank network infrastructure using the Collapsed Core approach:

- **Segmentation:** critical services isolated with VLANs
- **Hardening:** ACLs and traffic-filtering policies
- **Routing:** OSPF and BGP for inter-site connectivity
- **Availability:** HSRP, EtherChannel and Spanning Tree
- **Services:** DHCP deployment

---

## Working Method

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'14px','primaryColor':'#2a1030','primaryTextColor':'#ffffff','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f'}}}%%
flowchart LR
    A("Code"):::base --> B("Build"):::base --> C("Scan"):::core --> D("Container"):::core --> E("Deploy"):::base --> F("Monitor"):::key --> G("Respond"):::key
    G -.-> A
    classDef base fill:#2a1030,stroke:#d46a9f,color:#ffffff;
    classDef core fill:#6a1b4d,stroke:#d46a9f,color:#ffffff;
    classDef key fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
```

| Shift left | Detect early | Respond fast |
|:--|:--|:--|
| Security checks run in the pipeline, on every commit | Segmented networks with monitored zones | Alerts become cases and automated actions |

---

## Featured Projects

### Open SOC · Security Operations / Blue Team

**Status:** validated · Academic team project with Aymen Reguigui, TEK-UP University, 2025–2026

| | |
|:--|:--|
| **Problem** | Go from a network alert to a handled incident |
| **Solution** | A full open-source SOC in a segmented WAN/LAN/DMZ environment covering **Monitor → Detect → Analyse → Respond**: Suricata IDS/IPS on pfSense, Wazuh SIEM/EDR with file integrity monitoring, and Shuffle SOAR workflows feeding TheHive cases. DVWA in the DMZ serves as the attack target |
| **Validation** | Real attack simulations (Nmap reconnaissance and subnet sweep, SSH brute force with Hydra), traced from detection to alert to case |
| **Contribution** | Deployed the full stack and validated it end to end |
| **Stack** | `pfSense` `Suricata` `Wazuh` `TheHive` `Shuffle` `DVWA` `Kali Linux` `VMware` |

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'14px','primaryColor':'#2a1030','primaryTextColor':'#ffffff','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f'}}}%%
flowchart LR
    A("Kali<br/>Nmap · Hydra"):::base --> B("pfSense + Suricata<br/>WAN · LAN · DMZ"):::core --> C("Wazuh<br/>detection · alerts"):::core --> D("Shuffle<br/>automation"):::key --> E("TheHive<br/>cases"):::key
    classDef base fill:#2a1030,stroke:#d46a9f,color:#ffffff;
    classDef core fill:#6a1b4d,stroke:#d46a9f,color:#ffffff;
    classDef key fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
```

[Repository](https://github.com/maissahamdi047-sys/SOC) · [Demo video](https://github.com/maissahamdi047-sys/SOC/releases/download/v1.1.1/soc.mp4) · [Full report (PDF)](https://github.com/maissahamdi047-sys/SOC/blob/main/rapport_soc_maissaaymen.pdf)

---

### King Shopping · DevSecOps CI/CD

**Status:** in progress

| | |
|:--|:--|
| **Problem** | Security checks that come too late are expensive to fix |
| **Solution** | A full-stack e-commerce platform with security integrated into every stage of delivery. A GitHub Actions pipeline (self-hosted runner) runs on every push |
| **Controls** | SAST (Semgrep), secret scanning (Gitleaks), SCA (OWASP Dependency-Check), container scanning (Trivy), backend test suite, hardened multi-stage Docker builds to reduce the production image's attack surface |
| **Contribution** | Designed and hardened the CI/CD pipeline |
| **Stack** | `Spring Boot` `Next.js` `FastAPI` `MySQL` `Docker` `GitHub Actions` |

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'14px','primaryColor':'#2a1030','primaryTextColor':'#ffffff','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f'}}}%%
flowchart LR
    P("Push"):::base --> T("Backend<br/>tests"):::base --> S1("SAST<br/>Semgrep"):::core --> S2("Secrets<br/>Gitleaks"):::core --> S3("SCA<br/>Dependency-Check"):::core --> K("Multi-stage<br/>Docker build"):::base --> S4("Container scan<br/>Trivy"):::core --> H("Hardened image"):::key
    classDef base fill:#2a1030,stroke:#d46a9f,color:#ffffff;
    classDef core fill:#6a1b4d,stroke:#d46a9f,color:#ffffff;
    classDef key fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
```

---

### PyHunter · Python Security Analysis

**Status:** complete

| | |
|:--|:--|
| **Problem** | Triaging network and host artifacts by hand is slow |
| **Solution** | A Python CLI that reads PCAP/PCAPNG captures, Unix authentication logs and Windows EVTX/XML events, applies YAML detection rules, maps findings to MITRE ATT&CK and exports self-contained HTML and JSON reports. Optional VirusTotal enrichment with local cache and offline mode |
| **Detections** | TCP port scan, SSH/RDP authentication brute force (including Windows events 4624/4625), high-entropy DNS queries. Rules are editable without touching the code |
| **Automation** | SOAR-oriented JSON export and draft blocklists. Containment scripts are generated as dry runs and applied only on explicit request |
| **Quality** | Automated test suite with `pytest` |
| **Stack** | `Python` `Scapy` `YAML` `pytest` |

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'14px','primaryColor':'#2a1030','primaryTextColor':'#ffffff','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f'}}}%%
flowchart LR
    A("PCAP · auth logs<br/>EVTX / XML"):::base --> B("YAML rules<br/>scan · brute force · DNS"):::core --> C("MITRE ATT&CK<br/>mapping"):::core --> D("HTML / JSON report<br/>SOAR export"):::key
    V("VirusTotal<br/>optional"):::base -.-> C
    classDef base fill:#2a1030,stroke:#d46a9f,color:#ffffff;
    classDef core fill:#6a1b4d,stroke:#d46a9f,color:#ffffff;
    classDef key fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
```

[Repository](https://github.com/maissahamdi047-sys/PyHunter)

---

### Backbone · Network Architecture & Security

**Status:** complete · Academic team project with Aymen Reguigui, TEK-UP University, 2025–2026

| | |
|:--|:--|
| **Problem** | Connect a headquarters and two branches securely, with no single point of failure |
| **Solution** | End-to-end design in GNS3 in three parts: an IP/MPLS backbone with LDP, VRF and MP-BGP for multi-site interconnection; a redundant headquarters LAN (VLAN trunking, VTP, EtherChannel, HSRP, OSPF, DHCP); and a monitoring and security layer |
| **Security** | AAA/RADIUS, extended ACL limiting VTY (SSH) access to two administrators, SNMPv3 with authentication and encryption, centralised Syslog and NTP |
| **Monitoring** | Zabbix supervision and IP SLA (UDP jitter) to measure latency, jitter and packet loss between sites |
| **Validation** | HSRP and EtherChannel failover, OSPF adjacency, inter- and intra-VLAN connectivity tests |
| **Stack** | `GNS3` `Cisco IOS` `MPLS` `OSPF` `Zabbix` `VMware` |

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'14px','primaryColor':'#2a1030','primaryTextColor':'#ffffff','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f'}}}%%
flowchart LR
    H("Headquarters<br/>HSRP · EtherChannel · OSPF"):::base --> C("IP/MPLS backbone<br/>LDP · VRF + MP-BGP"):::core --> B("Two branch sites"):::base
    Z("Zabbix · SNMPv3<br/>AAA / RADIUS · Syslog · NTP"):::key -.-> C
    classDef base fill:#2a1030,stroke:#d46a9f,color:#ffffff;
    classDef core fill:#6a1b4d,stroke:#d46a9f,color:#ffffff;
    classDef key fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
```

[Repository](https://github.com/maissahamdi047-sys/Network-Architecture-and-Security) · [Full report (PDF)](https://github.com/maissahamdi047-sys/Network-Architecture-and-Security/blob/main/mpls_1.pdf)

---

### MediCare Tunis · Cloud Security (AWS, Terraform)

**Status:** complete · Cloud Security course project

| | |
|:--|:--|
| **Problem** | Provision a small healthcare business's infrastructure on AWS in a reproducible, reviewable way |
| **Solution** | Infrastructure as code on AWS with Terraform |
| **Stack** | `Terraform` `AWS` |

<!-- TODO: list only the AWS resources that actually exist in the Terraform code, and add the repository link. -->

---

## Additional Projects

<details>
<summary><b>Always-On · High availability platform</b></summary>

<br/>

**Problem:** keep two applications available when a node fails.

**Solution:** two-VM platform running a help-desk and a shop application behind a keepalived virtual IP and HAProxy. PostgreSQL 16 streaming replication with automatic failover (about 10 s), Redis with three Sentinels, TLS with a lab CA, scheduled backups with restore tests, failure drills (`app`, `lb`, `node`, `db`) and Prometheus/Grafana alerting. Documented against ISO 22301 and checked by a GitHub Actions pipeline (tests and ShellCheck). Known limits are listed in the repository: asynchronous replication and a two-node setup without a witness.

**Stack:** `Docker Compose` `Flask` `HAProxy` `Keepalived` `PostgreSQL` `Redis Sentinel` `Prometheus` `Grafana` `GitHub Actions`

[Repository](https://github.com/maissahamdi047-sys/Plateforme-hebergement-HA)

</details>

<details>
<summary><b>Domain Control · Active Directory pentesting lab</b></summary>

<br/>

**Problem:** understand how Active Directory attack paths work and how to close them.

**Solution:** assessment of the GOAD (Game Of Active Directory) lab, a deliberately vulnerable multi-domain environment, ending in full compromise of the `north` child domain. Ten documented findings, among them SMB signing disabled, AS-REP roasting, Kerberoasting, NTLM relay, pass-the-hash, DCSync and Golden Ticket persistence, each followed by immediate, short-term and long-term remediation.

**Stack:** `Nmap` `NetExec` `BloodHound` `Impacket` `Responder` `Kali Linux`

[Repository](https://github.com/maissahamdi047-sys/GOAD_Lab)

</details>

---

## Research & Security Labs

*Authorised, isolated environments only.*

<details open>
<summary><b>AsyncRAT analysis</b></summary>

<br/>

Static, dynamic and automated analysis of a live sample: sandbox detonation (VirusTotal, ANY.RUN, Hybrid Analysis, MetaDefender), packed PE analysis, process hollowing and Startup-folder persistence confirmed. Full MITRE ATT&CK mapping and detection recommendations.

`Detect-It-Easy` `FLOSS` `Process Hacker` `Process Monitor`

[Repository](https://github.com/maissahamdi047-sys/AsyncRAT) · [Demo](https://github.com/maissahamdi047-sys/AsyncRAT/releases/download/v1.1.2/analyse.dynamique.mp4)

</details>

<details>
<summary><b>OWASP Top 10 (2021), Juice Shop</b></summary>

<br/>

Assessment of each of the ten vulnerability classes: attack vector, proof of exploitation, CVSS-rated impact and remediation.

`Burp Suite` `Hashcat` `Gobuster` `Kali Linux`

[Repository](https://github.com/maissahamdi047-sys/Juice_shop) · [Report (PDF)](https://github.com/maissahamdi047-sys/Juice_shop/blob/main/OWASP_JuiceShop_Rapport_final.pdf)

</details>

<details>
<summary><b>Ransomware simulation (strictly academic)</b></summary>

<br/>

Simulated attack chain (encryption, C2 server, decryption) built to study attacker mechanics for detection and response. Available on request.

`Python` `Flask` `Cryptography`

</details>

<details>
<summary><b>Recon · Biometric access control</b></summary>

<br/>

LBPH facial recognition, low-light detection, AES-256 encryption of stored images and database, LSB watermarking of access logs for tamper evidence, email alerts, GDPR-aware design.

`Python` `OpenCV` `Cryptography` `Tkinter` `SQLite`

[Repository](https://github.com/maissahamdi047-sys/Biometrics)

</details>

---

## Development Projects

<details>
<summary><b>Show development projects</b></summary>

<br/>

| Project | Description | Stack | Links |
|:--|:--|:--|:--|
| **Dental Clinic Management** | Full-stack medical practice platform: patients, scheduling, invoicing, PDF reports, Stripe payments | `Symfony` `PHP` `MySQL` `Stripe` `DomPDF` | [Repo](https://github.com/maissahamdi047-sys/Dental-Clinic) · [Demo](https://github.com/maissahamdi047-sys/Dental-Clinic/releases/download/v1.2/Enregistrement.2026-06-18.212640.mp4) |
| **Tunisco** | Tunisia tourism platform with an interactive map and booking flow | `HTML5` `CSS3` `JavaScript` | |
| **Mars AI Assistant** | Multi-model chatbot (Groq and Gemini) with voice input and file upload | `Python` `Streamlit` `Groq` `Gemini` | [Repo](https://github.com/maissahamdi047-sys/chatbot) · [Screenshot](https://github.com/maissahamdi047-sys/chatbot/releases/download/v1.4/1750979190287.jpg) |
| **Hangman Game** | Graphical Hangman with a full JavaFX interface, packaged with Maven | `Java` `JavaFX` `Maven` | [Repo](https://github.com/maissahamdi047-sys/Hangman_Game) · [Screenshot](https://github.com/maissahamdi047-sys/Hangman_Game/releases/tag/v1.1.3) |

</details>

---

## Technical Skills

| Category | Tools |
|:--|:--|
| **Programming & Scripting** | ![Python](https://img.shields.io/badge/Python-6a1b4d?style=flat-square) ![Java](https://img.shields.io/badge/Java-6a1b4d?style=flat-square) ![PHP](https://img.shields.io/badge/PHP-6a1b4d?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-6a1b4d?style=flat-square) |
| **DevSecOps & CI/CD** | ![Docker](https://img.shields.io/badge/Docker-6a1b4d?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-6a1b4d?style=flat-square) ![Git](https://img.shields.io/badge/Git-6a1b4d?style=flat-square) ![Semgrep](https://img.shields.io/badge/Semgrep-6a1b4d?style=flat-square) ![Gitleaks](https://img.shields.io/badge/Gitleaks-6a1b4d?style=flat-square) ![Trivy](https://img.shields.io/badge/Trivy-6a1b4d?style=flat-square) ![OWASP Dependency-Check](https://img.shields.io/badge/OWASP_Dependency--Check-6a1b4d?style=flat-square) |
| **SOC & Blue Team** | ![Wazuh](https://img.shields.io/badge/Wazuh-6a1b4d?style=flat-square) ![Suricata](https://img.shields.io/badge/Suricata-6a1b4d?style=flat-square) ![pfSense](https://img.shields.io/badge/pfSense-6a1b4d?style=flat-square) ![TheHive](https://img.shields.io/badge/TheHive-6a1b4d?style=flat-square) ![Shuffle](https://img.shields.io/badge/Shuffle-6a1b4d?style=flat-square) ![Wireshark](https://img.shields.io/badge/Wireshark-6a1b4d?style=flat-square) |
| **Cloud & Infrastructure as Code** | ![Terraform](https://img.shields.io/badge/Terraform-6a1b4d?style=flat-square) ![AWS](https://img.shields.io/badge/AWS-6a1b4d?style=flat-square) ![Linux](https://img.shields.io/badge/Linux-6a1b4d?style=flat-square) |
| **Network & Infrastructure Security** | ![Cisco IOS](https://img.shields.io/badge/Cisco_IOS-6a1b4d?style=flat-square) ![GNS3](https://img.shields.io/badge/GNS3-6a1b4d?style=flat-square) ![MPLS](https://img.shields.io/badge/MPLS-6a1b4d?style=flat-square) ![OSPF](https://img.shields.io/badge/OSPF-6a1b4d?style=flat-square) ![BGP](https://img.shields.io/badge/BGP-6a1b4d?style=flat-square) ![HSRP](https://img.shields.io/badge/HSRP-6a1b4d?style=flat-square) ![VLAN](https://img.shields.io/badge/VLAN-6a1b4d?style=flat-square) ![AAA/RADIUS](https://img.shields.io/badge/AAA%2FRADIUS-6a1b4d?style=flat-square) ![SNMPv3](https://img.shields.io/badge/SNMPv3-6a1b4d?style=flat-square) |
| **Offensive Security (academic labs)** | ![Kali Linux](https://img.shields.io/badge/Kali_Linux-6a1b4d?style=flat-square) ![Nmap](https://img.shields.io/badge/Nmap-6a1b4d?style=flat-square) ![Burp Suite](https://img.shields.io/badge/Burp_Suite-6a1b4d?style=flat-square) ![BloodHound](https://img.shields.io/badge/BloodHound-6a1b4d?style=flat-square) ![Impacket](https://img.shields.io/badge/Impacket-6a1b4d?style=flat-square) ![Hashcat](https://img.shields.io/badge/Hashcat-6a1b4d?style=flat-square) |
| **Monitoring & High Availability** | ![Prometheus](https://img.shields.io/badge/Prometheus-6a1b4d?style=flat-square) ![Grafana](https://img.shields.io/badge/Grafana-6a1b4d?style=flat-square) ![Zabbix](https://img.shields.io/badge/Zabbix-6a1b4d?style=flat-square) ![HAProxy](https://img.shields.io/badge/HAProxy-6a1b4d?style=flat-square) |
| **Databases & Development** | ![MySQL](https://img.shields.io/badge/MySQL-6a1b4d?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-6a1b4d?style=flat-square) ![SQLite](https://img.shields.io/badge/SQLite-6a1b4d?style=flat-square) ![Redis](https://img.shields.io/badge/Redis-6a1b4d?style=flat-square) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6a1b4d?style=flat-square) ![Next.js](https://img.shields.io/badge/Next.js-6a1b4d?style=flat-square) ![FastAPI](https://img.shields.io/badge/FastAPI-6a1b4d?style=flat-square) ![Flask](https://img.shields.io/badge/Flask-6a1b4d?style=flat-square) ![Symfony](https://img.shields.io/badge/Symfony-6a1b4d?style=flat-square) |

---

## Certifications & Learning

<!-- TODO: add only certifications that have been obtained, with issuer and year. None are listed until confirmed. -->

Frameworks and practices applied in my projects:

- **MITRE ATT&CK**: mapping of detections (PyHunter) and malware behaviour (AsyncRAT analysis)
- **OWASP Top 10 (2021)**: hands-on assessment on Juice Shop
- **ISO 22301**: business continuity documentation (Always-On)
- **Active Directory security**: attack paths and layered remediation (Domain Control)

---

## GitHub Statistics

<div align="center">

<img src="https://ghchart.rshah.org/c2185b/maissahamdi047-sys" alt="GitHub contribution graph" width="95%"/>

<br/><br/>

<img src="https://github-readme-stats.vercel.app/api?username=maissahamdi047-sys&show_icons=true&hide_border=true&bg_color=1a0b2e&title_color=d46a9f&text_color=d8d2de&icon_color=c2185b&ring_color=c2185b&rank_icon=github" height="165" alt="GitHub statistics"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=maissahamdi047-sys&layout=compact&hide_border=true&bg_color=1a0b2e&title_color=d46a9f&text_color=d8d2de" height="165" alt="Most used languages"/>

</div>

---

## Contact

I am looking for a **PFE internship (2026–2027)** in **DevSecOps, SOC / Blue Team, Network Security or Cloud Security**. If my work fits your team, I would be glad to talk.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-d46a9f?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maissa-hamdi-04a75a390)
[![Email](https://img.shields.io/badge/Send_an_Email-c2185b?style=for-the-badge&logo=gmail&logoColor=white)](mailto:maissahamdi047@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:c2185b,50:6a1b4d,100:1a0b2e&height=90&section=footer&animation=fadeIn" width="100%" alt=""/>

</div>
