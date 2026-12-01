<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:1a0b2e,50:6a1b4d,100:c2185b&height=220&section=header&text=Maissa%20Hamdi&fontSize=54&fontColor=ffffff&fontAlignY=40&desc=Cybersecurity%20Engineering%20Student%20%C2%B7%20DevSecOps%20%C2%B7%20SOC%20%C2%B7%20Network%20Security&descSize=16&descAlignY=62" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&duration=2800&pause=900&color=D46A9F&background=1A0B2E00&center=true&vCenter=true&width=780&height=45&lines=I+build+secure+pipelines;I+build+detection+labs+that+turn+alerts+into+action;I+design+segmented%2C+resilient+networks;Open+to+a+PFE+internship+2026-2027" alt="Typing animation"/>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-D46A9F?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maissa-hamdi-04a75a390)
[![Email](https://img.shields.io/badge/Email-C2185B?style=for-the-badge&logo=gmail&logoColor=white)](mailto:maissahamdi047@gmail.com)

</div>

---

## 👋 About me

I'm a cybersecurity engineering student at **TEK-UP University** (Tunis), specialised in **Computer Systems & Network Security**. I like projects where security is part of the design from day one, not a patch added at the end.

- 🔐 **Now:** securing a CI/CD pipeline (King Shopping) and designing banking network architecture as an intern at **BIAT Innovation & Technology**
- 🎯 **Looking for:** a **PFE internship (2026-2027)** in DevSecOps, SOC / Blue Team or Network & Cloud Security
- 🌍 **Languages:** Arabic (native) · French · English

> *Security is a habit built into every commit, every packet path and every alert.*

---

## 🧭 What I do

| 🛠️ Shift left | 🔭 Detect early | ⚡ Respond fast |
|:---|:---|:---|
| SAST, secret and dependency scans, container scanning inside CI/CD | Segmented networks, IDS/IPS and SIEM with monitored zones | Alerts become cases and automated actions |
| `GitHub Actions` `Semgrep` `Gitleaks` `Trivy` | `pfSense` `Suricata` `Wazuh` | `TheHive` `Shuffle` |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1a0b2e','primaryTextColor':'#ffffff','primaryBorderColor':'#c2185b','lineColor':'#d46a9f'}}}%%
flowchart LR
    A[Code] --> B[Build] --> C[Scan] --> D[Container] --> E[Deploy] --> F[Monitor] --> G[Respond]
    G -.feedback.-> A
    style C fill:#6a1b4d,stroke:#d46a9f,color:#fff
    style D fill:#6a1b4d,stroke:#d46a9f,color:#fff
    style F fill:#c2185b,stroke:#d46a9f,color:#fff
    style G fill:#c2185b,stroke:#d46a9f,color:#fff
```

---

## 🗂️ Featured projects

*Presented like case files: objective, approach, stack.*

| Project | What it does | Stack | Links |
|:---|:---|:---|:---|
| 🛒 **King Shopping**<br/>`DevSecOps` · *in progress* | E-commerce platform with security built into the pipeline: SAST, secret scanning, dependency analysis and container scanning on a self-hosted runner. | Spring Boot, Next.js, FastAPI, MySQL, Docker, Trivy, Semgrep, Gitleaks | — |
| 🛡️ **Open SOC**<br/>`Blue Team` | Segmented WAN/LAN/DMZ lab linking pfSense/Suricata, Wazuh, Shuffle and TheHive. Validated with controlled attack simulations, from detection to case handling. | pfSense, Suricata, Wazuh, TheHive, Shuffle, Kali | [Repo](https://github.com/maissahamdi047-sys/SOC) · [Demo](https://github.com/maissahamdi047-sys/SOC/releases/download/v1.1.1/soc.mp4) |
| 🐍 **PyHunter**<br/>`Detection` | Python CLI that triages PCAP/PCAPNG, auth logs and EVTX/XML with YAML rules (port scan, brute force, suspicious DNS), ATT&CK mapping, JSON/HTML reports and optional VirusTotal enrichment. | Python, Scapy, YAML, pytest | [Repo](https://github.com/maissahamdi047-sys/PyHunter) |
| 🌐 **Backbone**<br/>`Networks` | Secure, redundant link between headquarters and a branch: MPLS/VRF with MP-BGP, redundant LAN (HSRP, EtherChannel, OSPF), Zabbix monitoring and access control. | GNS3, Cisco IOS, MPLS, OSPF, Zabbix | [Repo](https://github.com/maissahamdi047-sys/Network-Architecture-and-Security) |
| 🏗️ **Always-On**<br/>`High availability` | Two-VM platform that keeps two applications available when a node fails: HAProxy/Keepalived, PostgreSQL replication, Redis Sentinel, Prometheus/Grafana. | Docker Compose, Flask, HAProxy, PostgreSQL, Grafana | [Repo](https://github.com/maissahamdi047-sys/Plateforme-hebergement-HA) |
| 🖥️ **Domain Control**<br/>`Active Directory` | Authorised GOAD lab: enumeration, authentication weaknesses, attack-path analysis and remediation. | BloodHound, Impacket, Kali | [Repo](https://github.com/maissahamdi047-sys/GOAD_Lab) |

### 🔬 Research lab

*Authorised, isolated environments only.*

| Case | What I studied | Links |
|:---|:---|:---|
| 🦠 **AsyncRAT** | Static and dynamic malware analysis, ATT&CK mapping, detection guidance | [Repo](https://github.com/maissahamdi047-sys/AsyncRAT) · [Demo](https://github.com/maissahamdi047-sys/AsyncRAT/releases/download/v1.1.2/analyse.dynamique.mp4) |
| 🔍 **Juice Shop** | OWASP Top 10 (2021) assessment with evidence, impact and fixes | [Repo](https://github.com/maissahamdi047-sys/Juice_shop) · [Demo](https://github.com/maissahamdi047-sys/Juice_shop/releases/download/v1.5/Enregistrement.de.l.ecran.2026-03-10.060319.mp4) |
| 🔐 **Ransomware simulation** | Educational detection and response scenario (isolated lab only) | [Demo](https://github.com/maissahamdi047-sys/Ransomware/releases/download/v1.0/Scenario.mp4) |
| 👁️ **Recon** | Facial-recognition access control prototype: LBPH, encrypted data, log integrity | [Repo](https://github.com/maissahamdi047-sys/Biometrics) |

<details>
<summary><b>📁 More builds (development)</b></summary>

<br/>

| Project | Description | Links |
|:---|:---|:---|
| 🦷 **Dental Clinic Management** | Symfony app: records, appointments, invoicing, PDF, Stripe | [Repo](https://github.com/maissahamdi047-sys/Dental-Clinic) · [Demo](https://github.com/maissahamdi047-sys/Dental-Clinic/releases/download/v1.2/Enregistrement.2026-06-18.212640.mp4) |
| 🌍 **Tunisco** | Tourism website prototype with interactive map and booking flow | [Screenshot](https://github.com/maissahamdi047-sys/TUNISCO/releases/download/v1.3/1777157875891.jpg) |
| 🤖 **Mars AI Assistant** | Streamlit chatbot (Groq, Gemini) with voice input and uploads | [Repo](https://github.com/maissahamdi047-sys/chatbot) |
| 🎮 **Hangman Game** | JavaFX game packaged with Maven | [Repo](https://github.com/maissahamdi047-sys/Hangman_Game) |

</details>

---

## 🧰 Toolbox

| Area | Tools |
|:---|:---|
| **DevSecOps** | `Docker` `GitHub Actions` `Trivy` `Semgrep` `Gitleaks` `Red Hat` |
| **SOC / Blue Team** | `pfSense` `Suricata` `Wazuh` `TheHive` `Shuffle` |
| **Offensive (lab)** | `Kali Linux` `Burp Suite` `BloodHound` `Impacket` `OWASP` |
| **Network & Cloud** | `Cisco IOS` `GNS3` `Zabbix` `AWS` |
| **Development** | `Python` `Java` `Spring Boot` `Next.js` `FastAPI` `MySQL` |

---

## 💼 Experience

**Network Architecture Design Intern** · BIAT Innovation & Technology · La Goulette, Tunisia (hybrid) · *Jul 2025 → present*
Collapsed Core design for banking infrastructure:
- **Segmentation:** VLAN-based separation of services
- **Hardening:** ACLs and traffic-filtering policies
- **Routing:** OSPF and BGP for inter-site connectivity
- **Availability:** HSRP, EtherChannel, Spanning Tree
- **Services:** DHCP deployment

---

## 📊 GitHub activity

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=maissahamdi047-sys&show_icons=true&hide_border=true&count_private=true&bg_color=1a0b2e&title_color=D46A9F&icon_color=C2185B&text_color=FFFFFF&ring_color=C2185B" width="48%"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=maissahamdi047-sys&layout=compact&hide_border=true&langs_count=8&bg_color=1a0b2e&title_color=D46A9F&text_color=FFFFFF" width="48%"/>

</div>

---

<div align="center">

## 🤝 Let's connect

I'm looking for a **PFE internship (2026-2027)** in **DevSecOps · SOC · Network Security**.

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-D46A9F?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maissa-hamdi-04a75a390) [![Email](https://img.shields.io/badge/Send_an_Email-C2185B?style=for-the-badge&logo=gmail&logoColor=white)](mailto:maissahamdi047@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:c2185b,50:6a1b4d,100:1a0b2e&height=100&section=footer" width="100%"/>

</div>
