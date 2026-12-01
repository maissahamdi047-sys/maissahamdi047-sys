<img src="https://capsule-render.vercel.app/api?type=soft&color=0:1a0b2e,60:6a1b4d,100:c2185b&height=190&section=header&text=Maissa%20Hamdi&fontSize=46&fontColor=ffffff&fontAlign=26&fontAlignY=42&desc=Cybersecurity%20Engineering%20Student&descSize=18&descAlign=26&descAlignY=64&animation=fadeIn" width="100%" alt="Maissa Hamdi, Cybersecurity Engineering Student"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=400&size=17&pause=1500&color=D46A9F&vCenter=true&width=520&height=32&lines=DevSecOps+%26+CI%2FCD;SOC+%2F+Blue+Team;Network+Security;Cloud+Security;Security+Automation" alt="DevSecOps and CI/CD, SOC / Blue Team, Network Security, Cloud Security, Security Automation"/>

TEK-UP University, Tunis · **Open to a PFE internship, 2026–2027**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-d46a9f?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maissa-hamdi-04a75a390)
[![Email](https://img.shields.io/badge/Email-c2185b?style=flat-square&logo=gmail&logoColor=white)](mailto:maissahamdi047@gmail.com)
![PFE 2026-2027](https://img.shields.io/badge/PFE_2026--2027-open_to_offers-6a1b4d?style=flat-square)

<sub>[About](#about) · [Focus](#focus) · [Experience](#education--experience) · [Projects](#selected-projects) · [Labs](#research--labs) · [Stack](#stack) · [Learning](#learning--certifications) · [Activity](#activity) · [Contact](#contact)</sub>

---

## About

I study cybersecurity engineering, with a focus on computer systems and network security.

I like security that is built in rather than added later: in the pipeline, in the network design and in the alerting. I document each project with its architecture, its tools and how it was validated.

> *Security is a habit built into every commit, every packet path and every alert.*

---

## Focus

**DevSecOps**
Security checks that run on every push: SAST, secret scanning, dependency and container scanning.

**SOC / Blue Team**
From network alert to handled case: detection, SIEM, case management and SOAR automation.

**Network Security**
Segmented, redundant and monitored networks: VLANs, ACLs, dynamic routing, MPLS, AAA.

**Cloud & Automation**
Infrastructure as code with Terraform on AWS, and scripts that turn findings into actions.

---

## Education & Experience

**Cybersecurity Engineering** (Computer Systems & Network Security)
TEK-UP University, Tunis

**Network Architecture Design Intern, Banking Infrastructure**
BIAT Innovation & Technology · La Goulette, Tunisia (hybrid) · Jul 2025 – present

Design and securing of a bank network using the Collapsed Core approach.

- Critical services isolated with **VLANs**
- **ACLs** and traffic-filtering policies
- **OSPF** and **BGP** for inter-site connectivity
- **HSRP**, EtherChannel and Spanning Tree for availability
- **DHCP** deployment

Languages: Arabic (native) · French (B2) · English (B2)

---

## Selected Projects

### Open SOC
*Security operations · validated · team project with Aymen Reguigui, 2025–2026*

An open-source SOC in a segmented WAN/LAN/DMZ lab. Suricata IDS/IPS runs on pfSense, Wazuh provides SIEM/EDR with file integrity monitoring, and Shuffle workflows open cases in TheHive. Validated with Nmap scans and SSH brute force (Hydra) against a DVWA target, traced from detection to case.

**Contribution:** deployed the full stack and validated it end to end.
**Stack:** `pfSense` `Suricata` `Wazuh` `TheHive` `Shuffle` `DVWA` `Kali Linux` `VMware`

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'14px','primaryColor':'#2a1030','primaryTextColor':'#ffffff','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f'}}}%%
flowchart LR
    A("Kali<br/>Nmap · Hydra"):::base --> B("pfSense + Suricata<br/>WAN · LAN · DMZ"):::core --> C("Wazuh<br/>alerts"):::core --> D("Shuffle"):::key --> E("TheHive<br/>cases"):::key
    classDef base fill:#2a1030,stroke:#d46a9f,color:#ffffff;
    classDef core fill:#6a1b4d,stroke:#d46a9f,color:#ffffff;
    classDef key fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
```

[Repository](https://github.com/maissahamdi047-sys/SOC) · [Demo](https://github.com/maissahamdi047-sys/SOC/releases/download/v1.1.1/soc.mp4) · [Report (PDF)](https://github.com/maissahamdi047-sys/SOC/blob/main/rapport_soc_maissaaymen.pdf)

<br/>

### King Shopping
*DevSecOps CI/CD · in progress*

A full-stack e-commerce platform with security built into delivery. A GitHub Actions pipeline on a self-hosted runner runs backend tests, Semgrep (SAST), Gitleaks (secrets), OWASP Dependency-Check (SCA) and Trivy (container scan) on every push, then builds a hardened multi-stage Docker image.

**Contribution:** designed and hardened the CI/CD pipeline.
**Stack:** `Spring Boot` `Next.js` `FastAPI` `MySQL` `Docker` `GitHub Actions`

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'14px','primaryColor':'#2a1030','primaryTextColor':'#ffffff','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f'}}}%%
flowchart LR
    P("Push"):::base --> T("Tests"):::base --> S1("Semgrep"):::core --> S2("Gitleaks"):::core --> S3("Dependency-<br/>Check"):::core --> K("Docker<br/>build"):::base --> S4("Trivy"):::core --> H("Hardened<br/>image"):::key
    classDef base fill:#2a1030,stroke:#d46a9f,color:#ffffff;
    classDef core fill:#6a1b4d,stroke:#d46a9f,color:#ffffff;
    classDef key fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
```

<br/>

### PyHunter
*Python security analysis · complete*

A Python CLI that reads PCAP/PCAPNG captures, Unix authentication logs and Windows EVTX/XML events, applies editable YAML detection rules (port scan, SSH/RDP brute force, high-entropy DNS) and maps findings to MITRE ATT&CK. It exports HTML and JSON reports, with optional VirusTotal enrichment. Containment scripts are generated as dry runs and applied only on explicit request.

**Quality:** automated tests with `pytest`.
**Stack:** `Python` `Scapy` `YAML` `pytest`

[Repository](https://github.com/maissahamdi047-sys/PyHunter)

<br/>

### Backbone
*Network architecture & security · complete · team project with Aymen Reguigui, 2025–2026*

A multi-site network designed in GNS3: an IP/MPLS backbone (LDP, VRF, MP-BGP) linking a headquarters and two branches, a redundant HQ LAN (VLAN trunking, VTP, EtherChannel, HSRP, OSPF, DHCP) and a security and monitoring layer. Security uses AAA/RADIUS, an extended ACL restricting SSH to two administrators, SNMPv3, Syslog and NTP. Zabbix and IP SLA measure latency, jitter and loss. Failover and connectivity were tested.

**Stack:** `GNS3` `Cisco IOS` `MPLS` `OSPF` `Zabbix` `VMware`

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'14px','primaryColor':'#2a1030','primaryTextColor':'#ffffff','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f'}}}%%
flowchart LR
    H("Headquarters<br/>HSRP · OSPF"):::base --> C("IP/MPLS backbone<br/>LDP · VRF · MP-BGP"):::core --> B("Two branches"):::base
    Z("Zabbix · SNMPv3<br/>AAA · Syslog · NTP"):::key -.-> C
    classDef base fill:#2a1030,stroke:#d46a9f,color:#ffffff;
    classDef core fill:#6a1b4d,stroke:#d46a9f,color:#ffffff;
    classDef key fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
```

[Repository](https://github.com/maissahamdi047-sys/Network-Architecture-and-Security) · [Report (PDF)](https://github.com/maissahamdi047-sys/Network-Architecture-and-Security/blob/main/mpls_1.pdf)

<br/>

### MediCare Tunis
*Cloud security · complete · Cloud Security course*

Infrastructure as code on AWS with Terraform for a small healthcare business.

**Stack:** `Terraform` `AWS`

<!-- TODO: list only the AWS resources that exist in the Terraform code, and add the repository link. -->

<br/>

### Always-On
*High availability platform · complete*

Two applications (a help desk and a shop) kept available across two VMs behind a keepalived virtual IP and HAProxy. PostgreSQL 16 streaming replication fails over automatically in about 10 s, Redis runs with three Sentinels, and TLS uses a lab CA. Backups are restore-tested, failure drills cover `app`, `lb`, `node` and `db`, and Prometheus/Grafana handle alerting. Documented against ISO 22301 and checked in CI (tests, ShellCheck). Known limits are listed in the repository: asynchronous replication and no witness node.

**Stack:** `Docker Compose` `Flask` `HAProxy` `Keepalived` `PostgreSQL` `Redis Sentinel` `Prometheus` `Grafana` `GitHub Actions`

[Repository](https://github.com/maissahamdi047-sys/Plateforme-hebergement-HA)

<br/>

### Domain Control
*Active Directory pentesting lab · complete*

Assessment of the GOAD lab, a deliberately vulnerable multi-domain environment, ending in full compromise of the `north` child domain. Ten documented findings (SMB signing disabled, AS-REP roasting, Kerberoasting, NTLM relay, pass-the-hash, DCSync, Golden Ticket persistence and more), each with immediate, short-term and long-term remediation.

**Stack:** `Nmap` `NetExec` `BloodHound` `Impacket` `Responder` `Kali Linux`

[Repository](https://github.com/maissahamdi047-sys/GOAD_Lab)

---

## Research & Labs

*Authorised, isolated environments only.*

**AsyncRAT analysis**
Static, dynamic and automated analysis of a live sample, with sandbox detonation, packed PE analysis, and process hollowing and Startup-folder persistence confirmed. Full MITRE ATT&CK mapping and detection recommendations.
[Repository](https://github.com/maissahamdi047-sys/AsyncRAT) · [Demo](https://github.com/maissahamdi047-sys/AsyncRAT/releases/download/v1.1.2/analyse.dynamique.mp4)

**OWASP Top 10 (2021) on Juice Shop**
Each of the ten classes assessed with attack vector, proof of exploitation, CVSS-rated impact and remediation.
[Repository](https://github.com/maissahamdi047-sys/Juice_shop) · [Report (PDF)](https://github.com/maissahamdi047-sys/Juice_shop/blob/main/OWASP_JuiceShop_Rapport_final.pdf)

**Recon, biometric access control**
LBPH facial recognition, low-light detection, AES-256 encryption of stored images and database, LSB watermarking of access logs, email alerts, GDPR-aware design.
[Repository](https://github.com/maissahamdi047-sys/Biometrics)

**Ransomware simulation** (strictly academic)
Simulated chain of encryption, C2 server and decryption, built to study attacker mechanics for detection and response. Available on request.

<details>
<summary><b>Development projects</b></summary>

<br/>

**Dental Clinic Management**: patients, scheduling, invoicing, PDF reports and Stripe payments. `Symfony` `PHP` `MySQL` `Stripe` `DomPDF`
[Repository](https://github.com/maissahamdi047-sys/Dental-Clinic) · [Demo](https://github.com/maissahamdi047-sys/Dental-Clinic/releases/download/v1.2/Enregistrement.2026-06-18.212640.mp4)

**Tunisco**: Tunisia tourism platform with an interactive map and booking flow. `HTML5` `CSS3` `JavaScript`

**Mars AI Assistant**: multi-model chatbot (Groq and Gemini) with voice input and file upload. `Python` `Streamlit` `Groq` `Gemini`
[Repository](https://github.com/maissahamdi047-sys/chatbot) · [Screenshot](https://github.com/maissahamdi047-sys/chatbot/releases/download/v1.4/1750979190287.jpg)

**Hangman Game**: JavaFX interface packaged with Maven. `Java` `JavaFX` `Maven`
[Repository](https://github.com/maissahamdi047-sys/Hangman_Game) · [Screenshot](https://github.com/maissahamdi047-sys/Hangman_Game/releases/tag/v1.1.3)

</details>

---

## Stack

**Languages** · `Python` `Java` `PHP` `JavaScript`

**DevSecOps** · `Docker` `GitHub Actions` `Git` `Semgrep` `Gitleaks` `Trivy` `OWASP Dependency-Check`

**SOC & Blue Team** · `Wazuh` `Suricata` `pfSense` `TheHive` `Shuffle` `Wireshark`

**Network** · `Cisco IOS` `GNS3` `MPLS` `OSPF` `BGP` `HSRP` `VLAN` `AAA/RADIUS` `SNMPv3`

**Cloud & IaC** · `Terraform` `AWS` `Linux`

**Offensive (academic labs)** · `Kali Linux` `Nmap` `Burp Suite` `BloodHound` `Impacket` `Hashcat`

**Monitoring & HA** · `Prometheus` `Grafana` `Zabbix` `HAProxy`

**Data & Web** · `MySQL` `PostgreSQL` `SQLite` `Redis` `Spring Boot` `Next.js` `FastAPI` `Flask` `Symfony`

---

## Learning & Certifications

<!-- TODO: add only certifications that have been obtained, with issuer and year. None are listed until confirmed. -->

Frameworks I work with in my projects:

- **MITRE ATT&CK** for detections and malware behaviour
- **OWASP Top 10 (2021)** through hands-on assessment
- **ISO 22301** for business continuity documentation
- **Active Directory security**: attack paths and layered remediation

---

## Activity

<img src="https://ghchart.rshah.org/c2185b/maissahamdi047-sys" alt="GitHub contribution graph" width="100%"/>

---

## Contact

I am looking for a **PFE internship (2026–2027)** in DevSecOps, SOC / Blue Team, Network Security or Cloud Security.

[LinkedIn](https://www.linkedin.com/in/maissa-hamdi-04a75a390) · [maissahamdi047@gmail.com](mailto:maissahamdi047@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=soft&color=0:c2185b,60:6a1b4d,100:1a0b2e&height=80&section=footer" width="100%" alt=""/>
