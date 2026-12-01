<div align="center">

# Maissa Hamdi

**Cybersecurity Engineering Student · DevSecOps · SOC / Blue Team · Network Security**

TEK-UP University, Tunis · Seeking a **PFE internship (2026–2027)**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Maissa_Hamdi-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maissa-hamdi-04a75a390)
[![Email](https://img.shields.io/badge/Email-maissahamdi047%40gmail.com-C2185B?style=flat-square&logo=gmail&logoColor=white)](mailto:maissahamdi047@gmail.com)

</div>

---

## About

I am a cybersecurity engineering student specialising in computer systems and network security. My work covers three areas that a modern security team relies on: building security into the software delivery pipeline, detecting and responding to threats, and designing resilient networks.

Currently, I design banking network architecture at **BIAT Innovation & Technology** and build a **DevSecOps pipeline** for an e-commerce platform.

| | |
|:--|:--|
| **Education** | Cybersecurity Engineering (Computer Systems & Network Security), TEK-UP University |
| **Current role** | Network Architecture Design Intern, BIAT Innovation & Technology (since Jul 2025) |
| **Looking for** | PFE internship 2026–2027: DevSecOps, SOC / Blue Team, or Network & Cloud Security |
| **Languages** | Arabic (native) · French (B2) · English (B2) |

---

## Areas of Focus

| Area | What I do | Tools |
|:--|:--|:--|
| **DevSecOps** | Run security checks (SAST, secrets, SCA, container scanning) automatically on every commit | Semgrep, Gitleaks, OWASP Dependency-Check, Trivy, GitHub Actions |
| **SOC / Blue Team** | Monitor segmented networks, detect attacks, turn alerts into cases and automated actions | pfSense, Suricata, Wazuh, TheHive, Shuffle |
| **Network Security** | Design segmented, redundant and supervised networks | Cisco IOS, GNS3, MPLS, OSPF, BGP, Zabbix |
| **Cloud** | Provision cloud infrastructure as code | AWS, Terraform |

---

## Experience

**Network Architecture Design Intern** · BIAT Innovation & Technology
La Goulette, Tunisia (hybrid) · Jul 2025 – present

Design of a banking network infrastructure based on the Collapsed Core model:

- **Segmentation:** VLAN-based separation of services
- **Hardening:** ACLs and traffic-filtering policies
- **Routing:** OSPF and BGP for inter-site connectivity
- **Availability:** HSRP, EtherChannel and Spanning Tree
- **Services:** DHCP deployment

---

## Featured Projects

### Security Engineering

#### King Shopping: Secured E-commerce Platform · *In progress*
Full-stack e-commerce platform with security built into the delivery pipeline. A GitHub Actions workflow (self-hosted runner) runs on every push:

`Backend tests → SAST (Semgrep) → Secret scanning (Gitleaks) → SCA (Dependency-Check) → Multi-stage Docker build → Container scan (Trivy)`

Docker images are built in multiple stages to reduce the production attack surface.
**Stack:** Spring Boot, Next.js, FastAPI, MySQL, Docker, GitHub Actions

#### PyHunter: Log & Traffic Detection Tool · *Complete*
Python CLI that analyses PCAP/PCAPNG files, authentication logs and EVTX/XML, applies YAML detection rules (port scan, brute force, DNS), maps findings to MITRE ATT&CK and exports JSON/HTML reports. Optional VirusTotal enrichment.
**Stack:** Python, Scapy, YAML, pytest · [Repository](https://github.com/maissahamdi047-sys/PyHunter)

### Blue Team

#### Open-Source SOC Lab · *Validated*
Full SOC in a segmented WAN/LAN/DMZ environment covering **Monitor → Detect → Analyze → Respond**. Validated with real attacks (Nmap reconnaissance, SSH brute force with Hydra), traced from detection to alert to case management.

`Kali → pfSense + Suricata → Wazuh → Shuffle → TheHive`

**Stack:** pfSense, Suricata, Wazuh, TheHive, Shuffle, Kali Linux, VMware · [Repository](https://github.com/maissahamdi047-sys/SOC) · [Demo video](https://github.com/maissahamdi047-sys/SOC/releases/download/v1.1.1/soc.mp4)

### Networks & Infrastructure

#### Enterprise Network Backbone · *Complete*
Secure interconnection of a headquarters and a branch with no single point of failure, designed in GNS3: IP/MPLS backbone with VRF and MP-BGP, fully redundant LAN (HSRP, EtherChannel, OSPF), and centralised supervision with AAA/RADIUS and SNMPv3.
**Stack:** GNS3, Cisco IOS, MPLS, OSPF, Zabbix, VMware · [Repository](https://github.com/maissahamdi047-sys/Network-Architecture-and-Security)

#### Always-On: High-Availability Platform · *Complete*
Two-VM platform that keeps two applications available when a node fails: HAProxy and Keepalived load balancing, PostgreSQL replication, Redis Sentinel, and Prometheus/Grafana monitoring.
**Stack:** Docker Compose, Flask, HAProxy, PostgreSQL, Redis, Grafana · [Repository](https://github.com/maissahamdi047-sys/Plateforme-hebergement-HA)

#### MediCare Tunis: Cloud Infrastructure as Code
AWS infrastructure for a small healthcare business, provisioned with Terraform for the Cloud Security course.
**Stack:** Terraform, AWS

### Security Research Labs
*All work below was done in authorised, isolated environments.*

| Project | Description | Links |
|:--|:--|:--|
| **GOAD Lab** (Active Directory) | Enumeration, lateral movement and privilege escalation (Kerberoasting, ACL abuse, pass-the-hash) on a deliberately vulnerable multi-domain environment, followed by remediation. *BloodHound, Impacket, Kali* | [Repo](https://github.com/maissahamdi047-sys/GOAD_Lab) |
| **AsyncRAT Analysis** | Static, dynamic and automated analysis of a live sample: sandbox detonation, packed-binary analysis, confirmation of process hollowing and Startup-folder persistence. Full MITRE ATT&CK mapping and detection recommendations. *Detect-It-Easy, FLOSS, Process Hacker, Procmon* | [Repo](https://github.com/maissahamdi047-sys/AsyncRAT) · [Demo](https://github.com/maissahamdi047-sys/AsyncRAT/releases/download/v1.1.2/analyse.dynamique.mp4) |
| **OWASP Top 10 (2021): Juice Shop** | Assessment of each vulnerability class: attack vector, proof of exploitation, business impact and remediation. *Burp Suite, Hashcat, Kali* | [Repo](https://github.com/maissahamdi047-sys/Juice_shop) · [Demo](https://github.com/maissahamdi047-sys/Juice_shop/releases/download/v1.5/Enregistrement.de.l.ecran.2026-03-10.060319.mp4) |
| **Ransomware Simulation** | Simulated attack chain (encryption, C2 server, decryption) built to study attacker mechanics for detection and response. *Strictly academic, isolated environment.* *Python, Flask* | [Demo](https://github.com/maissahamdi047-sys/Ransomware/releases/download/v1.0/Scenario.mp4) |
| **Recon** (Biometric access control) | LBPH facial recognition, low-light detection, AES-256 encryption of stored images and database, LSB watermarking of access logs for tamper evidence, GDPR-aware design. *Python, OpenCV* | [Repo](https://github.com/maissahamdi047-sys/Biometrics) |

<details>
<summary><b>Development projects</b></summary>

<br/>

| Project | Description | Stack | Links |
|:--|:--|:--|:--|
| **Dental Clinic Management** | Medical practice platform: patients, scheduling, invoicing, PDF reports and Stripe payments | Symfony, PHP, MySQL, Stripe, DomPDF | [Repo](https://github.com/maissahamdi047-sys/Dental-Clinic) · [Demo](https://github.com/maissahamdi047-sys/Dental-Clinic/releases/download/v1.2/Enregistrement.2026-06-18.212640.mp4) |
| **Tunisco** | Tunisia tourism platform with interactive map and booking flow | HTML5, CSS3, JavaScript | [Screenshot](https://github.com/maissahamdi047-sys/TUNISCO/releases/download/v1.3/1777157875891.jpg) |
| **Mars AI Assistant** | Multi-model chatbot (Groq, Gemini) with voice input and file upload | Python, Streamlit | [Repo](https://github.com/maissahamdi047-sys/chatbot) |
| **Hangman Game** | Graphical Hangman game with a JavaFX interface | Java, JavaFX, Maven | [Repo](https://github.com/maissahamdi047-sys/Hangman_Game) |

</details>

---

## Technical Skills

| Category | Technologies |
|:--|:--|
| **Languages** | Python, Java, PHP, JavaScript |
| **Frameworks** | Spring Boot, Next.js, FastAPI, Flask, Symfony |
| **DevOps & Cloud** | Docker, GitHub Actions, Terraform, AWS, Linux (Red Hat), Git |
| **Pipeline security** | Semgrep, Gitleaks, Trivy, OWASP Dependency-Check |
| **SOC / Blue Team** | Wazuh, Suricata, pfSense, TheHive, Shuffle, Wireshark |
| **Networks** | Cisco IOS, GNS3, MPLS, OSPF, BGP, HSRP, VLAN, Zabbix |
| **Databases & monitoring** | MySQL, PostgreSQL, Redis, Prometheus, Grafana |
| **Offensive (lab)** | Kali Linux, Burp Suite, BloodHound, Impacket, Hashcat |

---

## Certifications in Progress

| Certification | Status |
|:--|:--|
| Red Hat Certified System Administrator (RHCSA) | In preparation |
| AWS Certified Solutions Architect – Associate (SAA-C03) | In preparation |
| ISO 27001 Foundation | In preparation |

---

## Contact

I am looking for a **PFE internship (2026–2027)** in **DevSecOps, SOC / Blue Team or Network & Cloud Security**.

- LinkedIn: [maissa-hamdi-04a75a390](https://www.linkedin.com/in/maissa-hamdi-04a75a390)
- Email: [maissahamdi047@gmail.com](mailto:maissahamdi047@gmail.com)
