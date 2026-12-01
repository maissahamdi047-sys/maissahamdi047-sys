<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:1a0b2e,50:6a1b4d,100:c2185b&height=230&section=header&text=Maissa%20Hamdi&fontSize=54&fontColor=ffffff&fontAlignY=40&desc=Cybersecurity%20Engineering%20Student&descSize=20&descAlignY=62&animation=twinkling" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&duration=2800&pause=900&color=D46A9F&background=1A0B2E00&center=true&vCenter=true&width=780&height=45&lines=I+secure+code+before+it+ships;I+turn+alerts+into+investigations;I+design+networks+that+survive+failure;Open+to+a+PFE+internship+2026-2027" alt="Typing animation"/>

<br/>

![DevSecOps](https://img.shields.io/badge/DevSecOps-6a1b4d?style=flat-square)
![SOC](https://img.shields.io/badge/SOC_%2F_Blue_Team-6a1b4d?style=flat-square)
![Network Security](https://img.shields.io/badge/Network_Security-6a1b4d?style=flat-square)
![Cloud](https://img.shields.io/badge/Cloud_Security-6a1b4d?style=flat-square)
![PFE](https://img.shields.io/badge/PFE_2026--2027-open-C2185B?style=flat-square)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-D46A9F?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maissa-hamdi-04a75a390)
[![Email](https://img.shields.io/badge/Email-C2185B?style=for-the-badge&logo=gmail&logoColor=white)](mailto:maissahamdi047@gmail.com)

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a0b2e,50:c2185b,100:1a0b2e&height=3&section=header&animation=twinkling" width="100%"/>

## 👋 At a glance

| | |
|:---|:---|
| 🎓 **Studying** | Cybersecurity Engineering (Computer Systems & Network Security), TEK-UP University, Tunis |
| 💼 **Working at** | BIAT Innovation & Technology: network architecture for banking infrastructure (since Jul 2025) |
| 🔨 **Building** | A DevSecOps pipeline for an e-commerce platform (King Shopping) |
| 🎯 **Looking for** | A **PFE internship (2026-2027)** in DevSecOps, SOC / Blue Team or Network & Cloud Security |
| 🌍 **Languages** | Arabic (native) · French · English |

> *Security is a habit built into every commit, every packet path and every alert.*

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a0b2e,50:c2185b,100:1a0b2e&height=3&section=header&animation=twinkling" width="100%"/>

## 🧭 How I work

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

| 🛠️ Shift left | 🔭 Detect early | ⚡ Respond fast |
|:---|:---|:---|
| Security checks run inside the CI/CD pipeline, on every commit | Segmented networks with monitored zones | Alerts become cases and automated actions |
| `Semgrep` `Gitleaks` `Trivy` | `Suricata` `Wazuh` `pfSense` | `TheHive` `Shuffle` |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a0b2e,50:c2185b,100:1a0b2e&height=3&section=header&animation=twinkling" width="100%"/>

## 🗂️ Featured projects

### 🛡️ Open SOC · *Blue Team* · ✅ validated
> **Problem:** how do you go from a network alert to a handled incident?
> **Solution:** a segmented WAN/LAN/DMZ lab where pfSense/Suricata and Wazuh detect, Shuffle automates and TheHive tracks cases, tested with controlled attack simulations.

`pfSense` `Suricata` `Wazuh` `TheHive` `Shuffle` `Kali` · [Repo](https://github.com/maissahamdi047-sys/SOC) · [Demo video](https://github.com/maissahamdi047-sys/SOC/releases/download/v1.1.1/soc.mp4)

### 🛒 King Shopping · *DevSecOps* · 🚧 in progress
> **Problem:** security checks that come too late are expensive.
> **Solution:** an e-commerce platform whose GitHub Actions pipeline (self-hosted runner) runs SAST, secret scanning, dependency analysis and container scanning on every change.

`Spring Boot` `Next.js` `FastAPI` `MySQL` `Docker` `Trivy` `Semgrep` `Gitleaks`

### 🐍 PyHunter · *Detection* · ✅ complete
> **Problem:** triaging network and host artifacts by hand is slow.
> **Solution:** a Python CLI that reads PCAP/PCAPNG, auth logs and EVTX/XML, applies YAML rules (port scan, brute force, suspicious DNS), maps findings to MITRE ATT&CK and exports JSON/HTML reports, with optional VirusTotal enrichment.

`Python` `Scapy` `YAML` `pytest` · [Repo](https://github.com/maissahamdi047-sys/PyHunter)

<table>
<tr>
<td width="50%" valign="top">

#### 🌐 Backbone · *Networks*
HQ and branch connected securely and redundantly: MPLS/VRF with MP-BGP, redundant LAN (HSRP, EtherChannel, OSPF), Zabbix monitoring, access control.

`GNS3` `Cisco IOS` `OSPF` `Zabbix`
[Repo](https://github.com/maissahamdi047-sys/Network-Architecture-and-Security)

</td>
<td width="50%" valign="top">

#### 🏗️ Always-On · *High availability*
Two applications that stay up when a node fails: HAProxy/Keepalived, PostgreSQL replication, Redis Sentinel, Prometheus/Grafana.

`Docker Compose` `HAProxy` `PostgreSQL` `Grafana`
[Repo](https://github.com/maissahamdi047-sys/Plateforme-hebergement-HA)

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🖥️ Domain Control · *Active Directory*
Authorised GOAD lab: enumeration, authentication weaknesses, attack-path analysis, then remediation.

`BloodHound` `Impacket` `Kali`
[Repo](https://github.com/maissahamdi047-sys/GOAD_Lab)

</td>
<td width="50%" valign="top">

#### ☁️ MediCare Tunis · *Cloud security*
Infrastructure as code on AWS with Terraform for a small healthcare business, built for the Cloud Security course.

`Terraform` `AWS`

</td>
</tr>
</table>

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

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a0b2e,50:c2185b,100:1a0b2e&height=3&section=header&animation=twinkling" width="100%"/>

## 🧰 Toolbox

<div align="center">

**DevSecOps**<br/>
<img src="https://img.shields.io/badge/Docker-1a0b2e?style=for-the-badge&logo=docker&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/GitHub_Actions-1a0b2e?style=for-the-badge&logo=githubactions&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/Trivy-1a0b2e?style=for-the-badge&logo=aquasecurity&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/Semgrep-1a0b2e?style=for-the-badge&logo=semgrep&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/Gitleaks-1a0b2e?style=for-the-badge&logo=git&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/Terraform-1a0b2e?style=for-the-badge&logo=terraform&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/Red_Hat-1a0b2e?style=for-the-badge&logo=redhat&logoColor=D46A9F"/>
<br/><br/>

**SOC / Blue Team**<br/>
<img src="https://img.shields.io/badge/pfSense-1a0b2e?style=for-the-badge&logo=pfsense&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/Suricata-1a0b2e?style=for-the-badge&logo=suricata&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/Wazuh-1a0b2e?style=for-the-badge&logo=wazuh&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/TheHive-1a0b2e?style=for-the-badge&logo=hive&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/Shuffle-1a0b2e?style=for-the-badge&logo=shuffle&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/Wireshark-1a0b2e?style=for-the-badge&logo=wireshark&logoColor=D46A9F"/>
<br/><br/>

**Offensive (lab)**<br/>
<img src="https://img.shields.io/badge/Kali_Linux-1a0b2e?style=for-the-badge&logo=kalilinux&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/Burp_Suite-1a0b2e?style=for-the-badge&logo=burpsuite&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/OWASP-1a0b2e?style=for-the-badge&logo=owasp&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/BloodHound-1a0b2e?style=for-the-badge&logo=bloodhound&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/Impacket-1a0b2e?style=for-the-badge&logo=python&logoColor=D46A9F"/>
<br/><br/>

**Network & Cloud**<br/>
<img src="https://img.shields.io/badge/Cisco_IOS-1a0b2e?style=for-the-badge&logo=cisco&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/GNS3-1a0b2e?style=for-the-badge&logo=gns3&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/Zabbix-1a0b2e?style=for-the-badge&logo=zabbix&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/AWS-1a0b2e?style=for-the-badge&logo=amazonwebservices&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/HAProxy-1a0b2e?style=for-the-badge&logo=haproxy&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/Grafana-1a0b2e?style=for-the-badge&logo=grafana&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/Prometheus-1a0b2e?style=for-the-badge&logo=prometheus&logoColor=D46A9F"/>
<br/><br/>

**Development**<br/>
<img src="https://img.shields.io/badge/Python-1a0b2e?style=for-the-badge&logo=python&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/Java-1a0b2e?style=for-the-badge&logo=openjdk&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/Spring_Boot-1a0b2e?style=for-the-badge&logo=springboot&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/Next.js-1a0b2e?style=for-the-badge&logo=nextdotjs&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/FastAPI-1a0b2e?style=for-the-badge&logo=fastapi&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/Flask-1a0b2e?style=for-the-badge&logo=flask&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/MySQL-1a0b2e?style=for-the-badge&logo=mysql&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/PostgreSQL-1a0b2e?style=for-the-badge&logo=postgresql&logoColor=D46A9F"/>
<img src="https://img.shields.io/badge/Redis-1a0b2e?style=for-the-badge&logo=redis&logoColor=D46A9F"/>
<br/><br/>

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a0b2e,50:c2185b,100:1a0b2e&height=3&section=header&animation=twinkling" width="100%"/>

## 💼 Experience

**Network Architecture Design Intern** · BIAT Innovation & Technology · La Goulette, Tunisia (hybrid) · *Jul 2025 → present*

Collapsed Core design for banking infrastructure:
- **Segmentation:** VLAN-based separation of services
- **Hardening:** ACLs and traffic-filtering policies
- **Routing:** OSPF and BGP for inter-site connectivity
- **Availability:** HSRP, EtherChannel, Spanning Tree
- **Services:** DHCP deployment

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a0b2e,50:c2185b,100:1a0b2e&height=3&section=header&animation=twinkling" width="100%"/>

## 📊 GitHub activity

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=maissahamdi047-sys&show_icons=true&hide_border=true&count_private=true&bg_color=1a0b2e&title_color=D46A9F&icon_color=C2185B&text_color=FFFFFF&ring_color=C2185B" width="48%"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=maissahamdi047-sys&layout=compact&hide_border=true&langs_count=8&bg_color=1a0b2e&title_color=D46A9F&text_color=FFFFFF" width="48%"/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=maissahamdi047-sys&bg_color=1a0b2e&color=D46A9F&line=C2185B&point=FFFFFF&area=true&area_color=6a1b4d&hide_border=true" width="100%"/>

<br/>

## 🤝 Let's connect

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&duration=3000&pause=1000&color=D46A9F&background=1A0B2E00&center=true&vCenter=true&width=700&height=40&lines=Let%27s+talk+DevSecOps;Let%27s+talk+SOC+%26+detection;Let%27s+talk+secure+networks" alt="Typing"/>

Looking for a **PFE internship (2026-2027)** in **DevSecOps · SOC · Network Security**.

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-D46A9F?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maissa-hamdi-04a75a390) [![Email](https://img.shields.io/badge/Send_an_Email-C2185B?style=for-the-badge&logo=gmail&logoColor=white)](mailto:maissahamdi047@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:c2185b,50:6a1b4d,100:1a0b2e&height=100&section=footer&animation=twinkling" width="100%"/>

</div>
