<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:1a0b2e,50:6a1b4d,100:c2185b&height=240&section=header&text=Maissa%20Hamdi&fontSize=56&fontColor=ffffff&fontAlignY=40&desc=Securing%20code%2C%20networks%20%26%20operations&descSize=19&descAlignY=62&animation=twinkling" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=2800&pause=900&color=D46A9F&background=1A0B2E00&center=true&vCenter=true&width=780&height=45&lines=%24+whoami+%E2%86%92+cybersecurity+engineering+student;%24+focus+%E2%86%92+DevSecOps+%7C+SOC+%7C+Network+Security;%24+building+%E2%86%92+secure+pipelines+%26+detection+labs;%24+status+%E2%86%92+open+to+PFE+2026-2027" alt="Typing animation"/>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-D46A9F?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maissa-hamdi-04a75a390)
[![Email](https://img.shields.io/badge/Email-C2185B?style=for-the-badge&logo=gmail&logoColor=white)](mailto:maissahamdi047@gmail.com)
![Views](https://komarev.com/ghpvc/?username=maissahamdi047-sys&label=Views&color=6a1b4d&style=for-the-badge)

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a0b2e,50:6a1b4d,100:c2185b&height=2&section=header" width="100%"/>

## ◆ Profile

```bash
maissa@tek-up:~$ cat profile.txt

  Name       : Maissa Hamdi
  Role       : Final-year Cybersecurity Engineering student
  School     : Tek-Up University, Tunisia
  Specialty  : Computer Systems & Network Security
  Interests  : DevSecOps · SOC / Blue Team · Network & Cloud Security
  Languages  : Arabic (native) · French · English
  Status     : Seeking a PFE internship (2026-2027)
```

> *Security is not a feature added at the end. It is a habit built into every commit, every packet path, and every alert.*

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a0b2e,50:6a1b4d,100:c2185b&height=2&section=header" width="100%"/>

## ◆ How I Think About Security

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1a0b2e','primaryTextColor':'#ffffff','primaryBorderColor':'#c2185b','lineColor':'#d46a9f','fontFamily':'Poppins'}}}%%
flowchart LR
    A[Code] --> B[Build]
    B --> C[Scan<br/>SAST · Secrets · Deps]
    C --> D[Container<br/>Trivy]
    D --> E[Deploy]
    E --> F[Monitor<br/>Wazuh · Suricata]
    F --> G[Respond<br/>TheHive · Shuffle]
    G -.feedback.-> A
    style C fill:#6a1b4d,stroke:#d46a9f,color:#fff
    style D fill:#6a1b4d,stroke:#d46a9f,color:#fff
    style F fill:#c2185b,stroke:#d46a9f,color:#fff
    style G fill:#c2185b,stroke:#d46a9f,color:#fff
```

<div align="center">

| 🛠️ **Shift left** | 🔭 **Detect early** | ⚡ **Respond fast** |
|:---:|:---:|:---:|
| Security checks inside the CI/CD pipeline | Segmented networks with monitored zones | Alerts that turn into cases and actions |

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a0b2e,50:6a1b4d,100:c2185b&height=2&section=header" width="100%"/>

## ◆ Mission Log

*Featured projects, presented like case files.*

<table>
<tr>
<td width="50%" valign="top">

#### 🛒 OPERATION: KING SHOPPING
`STATUS: IN PROGRESS` · `DOMAIN: DevSecOps`

**Objective:** deliver an e-commerce platform with security built into the pipeline.
**Approach:** GitHub Actions on a self-hosted runner with **SAST**, **secret scanning**, **dependency analysis** and **container scanning**.

`Spring Boot` `Next.js` `FastAPI` `MySQL` `Docker` `Trivy` `Semgrep` `Gitleaks`

</td>
<td width="50%" valign="top">

#### 🛡️ OPERATION: OPEN SOC
`STATUS: VALIDATED` · `DOMAIN: Blue Team`

**Objective:** detect and handle incidents end to end.
**Approach:** segmented WAN/LAN/DMZ lab linking pfSense/Suricata, Wazuh, Shuffle and TheHive, tested with controlled attack simulations.

`pfSense` `Suricata` `Wazuh` `TheHive` `Shuffle` `Kali`

[Repository](https://github.com/maissahamdi047-sys/SOC) · [Demo](https://github.com/maissahamdi047-sys/SOC/releases/download/v1.1.1/soc.mp4)

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🐍 OPERATION: PYHUNTER
`STATUS: COMPLETE` · `DOMAIN: Detection`

**Objective:** triage network and host artifacts quickly.
**Approach:** Python CLI reading PCAP/PCAPNG, auth logs and EVTX/XML, with YAML rules (port scan, brute force, suspicious DNS), ATT&CK mapping, JSON/HTML reports and optional VirusTotal enrichment.

`Python` `Scapy` `YAML` `pytest`

[Repository](https://github.com/maissahamdi047-sys/PyHunter)

</td>
<td width="50%" valign="top">

#### 🌐 OPERATION: BACKBONE
`STATUS: COMPLETE` · `DOMAIN: Networks`

**Objective:** connect headquarters and branch securely and redundantly.
**Approach:** MPLS/VRF with MP-BGP, redundant LAN (HSRP, EtherChannel, OSPF), Zabbix monitoring and access control.

`GNS3` `Cisco IOS` `MPLS` `OSPF` `Zabbix`

[Repository](https://github.com/maissahamdi047-sys/Network-Architecture-and-Security)

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🏗️ OPERATION: ALWAYS-ON
`STATUS: COMPLETE` · `DOMAIN: High availability`

**Objective:** keep two applications available when a node fails.
**Approach:** two-VM platform with HAProxy/Keepalived, PostgreSQL replication, Redis Sentinel and Prometheus/Grafana.

`Docker Compose` `Flask` `HAProxy` `PostgreSQL` `Grafana`

[Repository](https://github.com/maissahamdi047-sys/Plateforme-hebergement-HA)

</td>
<td width="50%" valign="top">

#### 🖥️ OPERATION: DOMAIN CONTROL
`STATUS: COMPLETE` · `DOMAIN: Active Directory`

**Objective:** understand how AD attack paths work, and how to close them.
**Approach:** authorized GOAD lab covering enumeration, authentication weaknesses, attack-path analysis and remediation.

`BloodHound` `Impacket` `Kali`

[Repository](https://github.com/maissahamdi047-sys/GOAD_Lab)

</td>
</tr>
</table>

### 🔬 Research Lab

*Authorized, isolated lab environments only.*

| Case | What I studied | Links |
|---|---|---|
| 🦠 **AsyncRAT** | Static and dynamic malware analysis, ATT&CK mapping, detection guidance | [Repo](https://github.com/maissahamdi047-sys/AsyncRAT) · [Demo](https://github.com/maissahamdi047-sys/AsyncRAT/releases/download/v1.1.2/analyse.dynamique.mp4) |
| 🔍 **Juice Shop** | OWASP Top 10 (2021) assessment with evidence, impact and fixes | [Repo](https://github.com/maissahamdi047-sys/Juice_shop) · [Demo](https://github.com/maissahamdi047-sys/Juice_shop/releases/download/v1.5/Enregistrement.de.l.ecran.2026-03-10.060319.mp4) |
| 🔐 **Ransomware simulation** | Educational scenario for detection and response. ⚠️ Isolated lab only | [Demo](https://github.com/maissahamdi047-sys/Ransomware/releases/download/v1.0/Scenario.mp4) |
| 👁️ **Recon** | Facial-recognition access control prototype (LBPH, encrypted data, log integrity). Academic prototype | [Repo](https://github.com/maissahamdi047-sys/Biometrics) |

<details>
<summary><b>📁 More builds (development projects)</b></summary>

<br/>

| Project | Description | Links |
|---|---|---|
| 🦷 **Dental Clinic Management** | Symfony app: records, appointments, invoicing, PDF, Stripe | [Repo](https://github.com/maissahamdi047-sys/Dental-Clinic) · [Demo](https://github.com/maissahamdi047-sys/Dental-Clinic/releases/download/v1.2/Enregistrement.2026-06-18.212640.mp4) |
| 🌍 **Tunisco** | Tourism website prototype with interactive map and booking flow | [Screenshot](https://github.com/maissahamdi047-sys/TUNISCO/releases/download/v1.3/1777157875891.jpg) |
| 🤖 **Mars AI Assistant** | Streamlit chatbot (Groq, Gemini) with voice input and uploads | [Repo](https://github.com/maissahamdi047-sys/chatbot) |
| 🎮 **Hangman Game** | JavaFX game packaged with Maven | [Repo](https://github.com/maissahamdi047-sys/Hangman_Game) |

</details>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a0b2e,50:6a1b4d,100:c2185b&height=2&section=header" width="100%"/>

## ◆ Toolbox

<div align="center">

![Docker](https://img.shields.io/badge/Docker-1a0b2e?style=for-the-badge&logo=docker&logoColor=D46A9F) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1a0b2e?style=for-the-badge&logo=githubactions&logoColor=D46A9F) ![Trivy](https://img.shields.io/badge/Trivy-1a0b2e?style=for-the-badge&logo=aquasecurity&logoColor=D46A9F) ![Semgrep](https://img.shields.io/badge/Semgrep-1a0b2e?style=for-the-badge&logo=semgrep&logoColor=D46A9F) ![Gitleaks](https://img.shields.io/badge/Gitleaks-1a0b2e?style=for-the-badge&logoColor=D46A9F) ![Red Hat](https://img.shields.io/badge/Red_Hat-1a0b2e?style=for-the-badge&logo=redhat&logoColor=D46A9F)
![pfSense](https://img.shields.io/badge/pfSense-1a0b2e?style=for-the-badge&logo=pfsense&logoColor=D46A9F) ![Suricata](https://img.shields.io/badge/Suricata-1a0b2e?style=for-the-badge&logo=suricata&logoColor=D46A9F) ![Wazuh](https://img.shields.io/badge/Wazuh-1a0b2e?style=for-the-badge&logo=wazuh&logoColor=D46A9F) ![TheHive](https://img.shields.io/badge/TheHive-1a0b2e?style=for-the-badge&logo=hive&logoColor=D46A9F) ![Shuffle](https://img.shields.io/badge/Shuffle-1a0b2e?style=for-the-badge&logoColor=D46A9F)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-1a0b2e?style=for-the-badge&logo=burpsuite&logoColor=D46A9F) ![Kali Linux](https://img.shields.io/badge/Kali_Linux-1a0b2e?style=for-the-badge&logo=kalilinux&logoColor=D46A9F) ![OWASP](https://img.shields.io/badge/OWASP-1a0b2e?style=for-the-badge&logo=owasp&logoColor=D46A9F)
![Cisco](https://img.shields.io/badge/Cisco_IOS-1a0b2e?style=for-the-badge&logo=cisco&logoColor=D46A9F) ![GNS3](https://img.shields.io/badge/GNS3-1a0b2e?style=for-the-badge&logoColor=D46A9F) ![AWS](https://img.shields.io/badge/AWS-1a0b2e?style=for-the-badge&logo=amazonwebservices&logoColor=D46A9F) ![Zabbix](https://img.shields.io/badge/Zabbix-1a0b2e?style=for-the-badge&logo=zabbix&logoColor=D46A9F)
![Python](https://img.shields.io/badge/Python-1a0b2e?style=for-the-badge&logo=python&logoColor=D46A9F) ![Java](https://img.shields.io/badge/Java-1a0b2e?style=for-the-badge&logo=openjdk&logoColor=D46A9F) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-1a0b2e?style=for-the-badge&logo=springboot&logoColor=D46A9F) ![Next.js](https://img.shields.io/badge/Next.js-1a0b2e?style=for-the-badge&logo=nextdotjs&logoColor=D46A9F) ![FastAPI](https://img.shields.io/badge/FastAPI-1a0b2e?style=for-the-badge&logo=fastapi&logoColor=D46A9F) ![MySQL](https://img.shields.io/badge/MySQL-1a0b2e?style=for-the-badge&logo=mysql&logoColor=D46A9F)

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a0b2e,50:6a1b4d,100:c2185b&height=2&section=header" width="100%"/>

## ◆ Experience

```text
2025 ─────────────────────────────────────────────────────────── 2026
 │ Jul 2025 → present   BIAT Innovation & Technology
 │                      Network Architecture Design Intern · Banking Infrastructure
 │                      La Goulette, Tunisia · Hybrid
 │ 2026                 Tek-Up University
 │                      DevSecOps Project · King Shopping
```

**BIAT Innovation & Technology** — Collapsed Core architecture work:
- **Segmentation:** VLAN-based separation of services
- **Hardening:** ACLs and traffic-filtering policies
- **Routing:** OSPF and BGP for inter-site connectivity
- **Availability:** HSRP, EtherChannel, Spanning Tree
- **Services:** DHCP deployment

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a0b2e,50:6a1b4d,100:c2185b&height=2&section=header" width="100%"/>

## ◆ GitHub Activity

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=maissahamdi047-sys&show_icons=true&hide_border=true&count_private=true&bg_color=1a0b2e&title_color=D46A9F&icon_color=C2185B&text_color=FFFFFF&ring_color=C2185B" width="48%"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=maissahamdi047-sys&layout=compact&hide_border=true&langs_count=8&bg_color=1a0b2e&title_color=D46A9F&text_color=FFFFFF" width="48%"/>

<img src="https://streak-stats.demolab.com/?user=maissahamdi047-sys&hide_border=true&background=1a0b2e&ring=C2185B&fire=D46A9F&currStreakNum=FFFFFF&sideNums=FFFFFF&currStreakLabel=D46A9F&sideLabels=D46A9F&dates=9C6BA0" width="70%"/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=maissahamdi047-sys&bg_color=1a0b2e&color=D46A9F&line=C2185B&point=FFFFFF&area=true&area_color=6a1b4d&hide_border=true" width="100%"/>

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a0b2e,50:6a1b4d,100:c2185b&height=2&section=header" width="100%"/>

<div align="center">

## ◆ Let's Connect

```bash
maissa@tek-up:~$ ./contact.sh --role "PFE 2026-2027" --domain "DevSecOps | SOC | Network Security"
> Ready to contribute. Message me.
```

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-D46A9F?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maissa-hamdi-04a75a390) [![Email](https://img.shields.io/badge/Send_an_Email-C2185B?style=for-the-badge&logo=gmail&logoColor=white)](mailto:maissahamdi047@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:c2185b,50:6a1b4d,100:1a0b2e&height=110&section=footer" width="100%"/>

</div>
