<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a0b2e,50:6a1b4d,100:c2185b&height=250&section=header&text=Maissa%20Hamdi&fontSize=58&fontColor=ffffff&fontAlign=50&fontAlignY=38&desc=Cybersecurity%20Engineering%20Student&descSize=20&descAlign=50&descAlignY=58&animation=fadeIn" width="100%" alt="Maissa Hamdi"/>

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

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a0b2e,50:c2185b,100:1a0b2e&height=3&section=header&animation=twinkling" width="100%" alt=""/>

## 👋 At a glance

| | |
|:---|:---|
| 🎓 **Studying** | Cybersecurity Engineering (Computer Systems & Network Security), TEK-UP University, Tunis |
| 💼 **Working at** | BIAT Innovation & Technology: network architecture for banking infrastructure (since Jul 2025) |
| 🔨 **Building** | A DevSecOps pipeline for an e-commerce platform (King Shopping) |
| 🎯 **Looking for** | A **PFE internship (2026-2027)** in DevSecOps, SOC / Blue Team or Network & Cloud Security |
| 🌍 **Languages** | Arabic (native) · French · English |

> *Security is a habit built into every commit, every packet path and every alert.*

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a0b2e,50:c2185b,100:1a0b2e&height=3&section=header&animation=twinkling" width="100%" alt=""/>

## 🧭 How I work

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'13px','primaryColor':'#2a1030','primaryTextColor':'#f5e6ee','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f','edgeLabelBackground':'#0d1117','tertiaryColor':'#0d1117','clusterBkg':'transparent','clusterBorder':'#6a1b4d','titleColor':'#d46a9f'}}}%%
flowchart LR
    A("Code"):::d --> B("Build"):::d --> C("Scan"):::m --> D("Container"):::m --> E("Deploy"):::d --> F("Monitor"):::h --> G("Respond"):::h
    G -.feedback.-> A
    classDef d fill:#2a1030,stroke:#d46a9f,stroke-width:1px,color:#f5e6ee;
    classDef m fill:#6a1b4d,stroke:#d46a9f,stroke-width:1px,color:#ffffff;
    classDef h fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
    linkStyle default stroke:#d46a9f,stroke-width:1px;
```

| 🛠️ Shift left | 🔭 Detect early | ⚡ Respond fast |
|:---|:---|:---|
| Security checks run inside the CI/CD pipeline, on every commit | Segmented networks with monitored zones | Alerts become cases and automated actions |
| `Semgrep` `Gitleaks` `Trivy` | `Suricata` `Wazuh` `pfSense` | `TheHive` `Shuffle` |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a0b2e,50:c2185b,100:1a0b2e&height=3&section=header&animation=twinkling" width="100%" alt=""/>

## 🗂️ Featured projects

*Each project comes with its flow: what goes in, what happens, what comes out.*

### 🛡️ Open SOC · *Blue Team* · ✅ validated
> **Problem:** how do you go from a network alert to a handled incident?
> **Solution:** a full open-source SOC in a segmented WAN/LAN/DMZ lab covering Monitor → Detect → Analyze → Respond. Validated with real attacks (Nmap reconnaissance, SSH brute-force with Hydra), traced from detection to alert to case.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'13px','primaryColor':'#2a1030','primaryTextColor':'#f5e6ee','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f','edgeLabelBackground':'#0d1117','tertiaryColor':'#0d1117','clusterBkg':'transparent','clusterBorder':'#6a1b4d','titleColor':'#d46a9f'}}}%%
flowchart LR
    A("Kali<br/>Nmap · Hydra"):::d --> B("pfSense + Suricata<br/>WAN · LAN · DMZ"):::m --> C("Wazuh<br/>detection · alerts"):::m --> D("Shuffle<br/>automation"):::h --> E("TheHive<br/>case management"):::h
    classDef d fill:#2a1030,stroke:#d46a9f,stroke-width:1px,color:#f5e6ee;
    classDef m fill:#6a1b4d,stroke:#d46a9f,stroke-width:1px,color:#ffffff;
    classDef h fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
    linkStyle default stroke:#d46a9f,stroke-width:1px;
```

`pfSense` `Suricata` `Wazuh` `TheHive` `Shuffle` `Kali` `VMware` · [Repo](https://github.com/maissahamdi047-sys/SOC) · [Demo video](https://github.com/maissahamdi047-sys/SOC/releases/download/v1.1.1/soc.mp4)

### 🛒 King Shopping · *DevSecOps* · 🚧 in progress
> **Problem:** security checks that come too late are expensive.
> **Solution:** a full-stack e-commerce platform whose GitHub Actions pipeline (self-hosted runner) runs SAST (Semgrep), secret scanning (Gitleaks), SCA (OWASP Dependency-Check) and container scanning (Trivy) on every push, with a backend test suite and hardened multi-stage Docker builds.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'13px','primaryColor':'#2a1030','primaryTextColor':'#f5e6ee','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f','edgeLabelBackground':'#0d1117','tertiaryColor':'#0d1117','clusterBkg':'transparent','clusterBorder':'#6a1b4d','titleColor':'#d46a9f'}}}%%
flowchart LR
    subgraph CI["GitHub Actions · self-hosted runner · every push"]
      direction LR
      T("Backend<br/>tests"):::d --> B("SAST<br/>Semgrep"):::m --> C("Secrets<br/>Gitleaks"):::m --> S("SCA<br/>Dependency-Check"):::m --> K("Multi-stage<br/>Docker build"):::d --> E("Container scan<br/>Trivy"):::m
    end
    A("Push"):::d --> T
    E --> F("Hardened<br/>image"):::h
    style CI fill:none,stroke:#6a1b4d,stroke-dasharray:4 3,color:#d46a9f
    classDef d fill:#2a1030,stroke:#d46a9f,stroke-width:1px,color:#f5e6ee;
    classDef m fill:#6a1b4d,stroke:#d46a9f,stroke-width:1px,color:#ffffff;
    classDef h fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
    linkStyle default stroke:#d46a9f,stroke-width:1px;
```

`Spring Boot` `Next.js` `FastAPI` `MySQL` `Docker` `Trivy` `Semgrep` `Gitleaks`

### 🐍 PyHunter · *Detection* · ✅ complete
> **Problem:** triaging network and host artifacts by hand is slow.
> **Solution:** a Python CLI that reads PCAP/PCAPNG, auth logs and EVTX/XML, applies YAML rules, maps findings to MITRE ATT&CK and exports JSON/HTML reports, with optional VirusTotal enrichment.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'13px','primaryColor':'#2a1030','primaryTextColor':'#f5e6ee','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f','edgeLabelBackground':'#0d1117','tertiaryColor':'#0d1117','clusterBkg':'transparent','clusterBorder':'#6a1b4d','titleColor':'#d46a9f'}}}%%
flowchart LR
    A("Inputs<br/>PCAP · auth logs · EVTX"):::d --> B("YAML rules<br/>port scan · brute force · DNS"):::m --> C("ATT&CK mapping"):::m --> D("JSON / HTML report"):::h
    V("VirusTotal<br/>optional"):::d -.enrichment.-> C
    classDef d fill:#2a1030,stroke:#d46a9f,stroke-width:1px,color:#f5e6ee;
    classDef m fill:#6a1b4d,stroke:#d46a9f,stroke-width:1px,color:#ffffff;
    classDef h fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
    linkStyle default stroke:#d46a9f,stroke-width:1px;
```

`Python` `Scapy` `YAML` `pytest` · [Repo](https://github.com/maissahamdi047-sys/PyHunter)

### 🌐 Backbone · *Networks* · ✅ complete
> **Problem:** connect headquarters and a branch securely, with no single point of failure.
> **Solution:** designed in GNS3: an IP/MPLS backbone with VRF and MP-BGP for multi-site interconnection, a fully redundant LAN (HSRP, EtherChannel, OSPF) and centralised supervision with AAA/RADIUS and SNMPv3.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'13px','primaryColor':'#2a1030','primaryTextColor':'#f5e6ee','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f','edgeLabelBackground':'#0d1117','tertiaryColor':'#0d1117','clusterBkg':'transparent','clusterBorder':'#6a1b4d','titleColor':'#d46a9f'}}}%%
flowchart LR
    subgraph HQ["Headquarters"]
      H("Redundant LAN<br/>HSRP · EtherChannel · OSPF"):::d
    end
    subgraph CORE["IP/MPLS backbone"]
      C("VRF + MP-BGP"):::m
    end
    subgraph BR["Branch"]
      B("Branch site"):::d
    end
    H --> C --> B
    Z("Zabbix · SNMPv3<br/>AAA / RADIUS"):::h -.supervision.-> C
    style HQ fill:none,stroke:#6a1b4d,stroke-dasharray:4 3,color:#d46a9f
    style CORE fill:none,stroke:#6a1b4d,stroke-dasharray:4 3,color:#d46a9f
    style BR fill:none,stroke:#6a1b4d,stroke-dasharray:4 3,color:#d46a9f
    classDef d fill:#2a1030,stroke:#d46a9f,stroke-width:1px,color:#f5e6ee;
    classDef m fill:#6a1b4d,stroke:#d46a9f,stroke-width:1px,color:#ffffff;
    classDef h fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
    linkStyle default stroke:#d46a9f,stroke-width:1px;
```

`GNS3` `Cisco IOS` `MPLS` `OSPF` `Zabbix` `VMware` · [Repo](https://github.com/maissahamdi047-sys/Network-Architecture-and-Security)

### 🏗️ Always-On · *High availability* · ✅ complete
> **Problem:** keep two applications available when a node fails.
> **Solution:** a two-VM platform with HAProxy/Keepalived, PostgreSQL replication, Redis Sentinel and Prometheus/Grafana monitoring.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'13px','primaryColor':'#2a1030','primaryTextColor':'#f5e6ee','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f','edgeLabelBackground':'#0d1117','tertiaryColor':'#0d1117','clusterBkg':'transparent','clusterBorder':'#6a1b4d','titleColor':'#d46a9f'}}}%%
flowchart LR
    U("Users"):::d --> LB("HAProxy + Keepalived"):::m
    LB --> A("VM 1<br/>Flask app"):::d
    LB --> B("VM 2<br/>Flask app"):::d
    A --> DB("PostgreSQL<br/>replication"):::m
    B --> DB
    A --> R("Redis Sentinel"):::m
    B --> R
    P("Prometheus + Grafana"):::h -.monitors.-> LB
    classDef d fill:#2a1030,stroke:#d46a9f,stroke-width:1px,color:#f5e6ee;
    classDef m fill:#6a1b4d,stroke:#d46a9f,stroke-width:1px,color:#ffffff;
    classDef h fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
    linkStyle default stroke:#d46a9f,stroke-width:1px;
```

`Docker Compose` `Flask` `HAProxy` `PostgreSQL` `Grafana` · [Repo](https://github.com/maissahamdi047-sys/Plateforme-hebergement-HA)

### 🖥️ Domain Control · *Active Directory* · ✅ complete
> **Problem:** understand how AD attack paths work, and how to close them.
> **Solution:** a hands-on lab on GOAD (Game Of Active Directory), a deliberately vulnerable multi-domain environment: enumeration, lateral movement and privilege escalation (Kerberoasting, ACL abuse, pass-the-hash), then remediation.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'13px','primaryColor':'#2a1030','primaryTextColor':'#f5e6ee','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f','edgeLabelBackground':'#0d1117','tertiaryColor':'#0d1117','clusterBkg':'transparent','clusterBorder':'#6a1b4d','titleColor':'#d46a9f'}}}%%
flowchart LR
    A("Enumeration<br/>BloodHound"):::d --> B("Lateral movement<br/>Kerberoasting · pass-the-hash"):::m --> C("Privilege escalation<br/>ACL abuse"):::m --> D("Remediation"):::h
    classDef d fill:#2a1030,stroke:#d46a9f,stroke-width:1px,color:#f5e6ee;
    classDef m fill:#6a1b4d,stroke:#d46a9f,stroke-width:1px,color:#ffffff;
    classDef h fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
    linkStyle default stroke:#d46a9f,stroke-width:1px;
```

`BloodHound` `Impacket` `Kali` · [Repo](https://github.com/maissahamdi047-sys/GOAD_Lab)

### ☁️ MediCare Tunis · *Cloud security*
> **Solution:** infrastructure as code on AWS with Terraform for a small healthcare business, built for the Cloud Security course.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'13px','primaryColor':'#2a1030','primaryTextColor':'#f5e6ee','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f','edgeLabelBackground':'#0d1117','tertiaryColor':'#0d1117','clusterBkg':'transparent','clusterBorder':'#6a1b4d','titleColor':'#d46a9f'}}}%%
flowchart LR
    A("Terraform code"):::d --> B("plan"):::m --> C("apply"):::m --> D("AWS resources<br/>MediCare Tunis"):::h
    classDef d fill:#2a1030,stroke:#d46a9f,stroke-width:1px,color:#f5e6ee;
    classDef m fill:#6a1b4d,stroke:#d46a9f,stroke-width:1px,color:#ffffff;
    classDef h fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
    linkStyle default stroke:#d46a9f,stroke-width:1px;
```

`Terraform` `AWS`

### 🔬 Research lab

*Authorised, isolated environments only.*

#### 🦠 AsyncRAT
Static, dynamic and automated analysis of a live AsyncRAT sample, with full MITRE ATT&CK mapping and detection recommendations. [Repo](https://github.com/maissahamdi047-sys/AsyncRAT) · [Demo](https://github.com/maissahamdi047-sys/AsyncRAT/releases/download/v1.1.2/analyse.dynamique.mp4)

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'13px','primaryColor':'#2a1030','primaryTextColor':'#f5e6ee','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f','edgeLabelBackground':'#0d1117','tertiaryColor':'#0d1117','clusterBkg':'transparent','clusterBorder':'#6a1b4d','titleColor':'#d46a9f'}}}%%
flowchart LR
    A("Sandbox detonation<br/>VirusTotal · ANY.RUN · Hybrid Analysis"):::d --> B("Static analysis<br/>Detect-It-Easy · FLOSS"):::m --> C("Dynamic analysis<br/>Process Hacker · Procmon"):::m --> D("Findings<br/>process hollowing · Startup persistence"):::m --> E("ATT&CK mapping<br/>+ detection advice"):::h
    classDef d fill:#2a1030,stroke:#d46a9f,stroke-width:1px,color:#f5e6ee;
    classDef m fill:#6a1b4d,stroke:#d46a9f,stroke-width:1px,color:#ffffff;
    classDef h fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
    linkStyle default stroke:#d46a9f,stroke-width:1px;
```

#### 🔍 Juice Shop
Full OWASP Top 10 (2021) assessment of the intentionally vulnerable Juice Shop: attack vector, proof of exploitation, business impact and remediation for each class. [Repo](https://github.com/maissahamdi047-sys/Juice_shop) · [Demo](https://github.com/maissahamdi047-sys/Juice_shop/releases/download/v1.5/Enregistrement.de.l.ecran.2026-03-10.060319.mp4)

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'13px','primaryColor':'#2a1030','primaryTextColor':'#f5e6ee','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f','edgeLabelBackground':'#0d1117','tertiaryColor':'#0d1117','clusterBkg':'transparent','clusterBorder':'#6a1b4d','titleColor':'#d46a9f'}}}%%
flowchart LR
    A("Attack vector<br/>per vulnerability class"):::d --> B("Proof of exploitation<br/>Burp Suite · Hashcat"):::m --> C("Business impact"):::m --> D("Remediation"):::h
    classDef d fill:#2a1030,stroke:#d46a9f,stroke-width:1px,color:#f5e6ee;
    classDef m fill:#6a1b4d,stroke:#d46a9f,stroke-width:1px,color:#ffffff;
    classDef h fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
    linkStyle default stroke:#d46a9f,stroke-width:1px;
```

#### 🔐 Ransomware simulation
Simulated attack chain (encryption, C2 server, decryption) built to study attacker mechanics for detection and response. ⚠️ Strictly academic, isolated environment only. [Demo](https://github.com/maissahamdi047-sys/Ransomware/releases/download/v1.0/Scenario.mp4)

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'13px','primaryColor':'#2a1030','primaryTextColor':'#f5e6ee','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f','edgeLabelBackground':'#0d1117','tertiaryColor':'#0d1117','clusterBkg':'transparent','clusterBorder':'#6a1b4d','titleColor':'#d46a9f'}}}%%
flowchart LR
    A("Payload<br/>isolated lab"):::d --> B("File encryption"):::m --> C("C2 server<br/>Flask"):::m --> D("Decryption"):::m --> E("Study for detection<br/>and response"):::h
    classDef d fill:#2a1030,stroke:#d46a9f,stroke-width:1px,color:#f5e6ee;
    classDef m fill:#6a1b4d,stroke:#d46a9f,stroke-width:1px,color:#ffffff;
    classDef h fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
    linkStyle default stroke:#d46a9f,stroke-width:1px;
```

#### 👁️ Recon
Biometric access control: LBPH facial recognition, low-light detection, AES-256 encryption of stored images and database, LSB watermarking of access logs for tamper evidence, GDPR-compliant design. [Repo](https://github.com/maissahamdi047-sys/Biometrics)

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'13px','primaryColor':'#2a1030','primaryTextColor':'#f5e6ee','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f','edgeLabelBackground':'#0d1117','tertiaryColor':'#0d1117','clusterBkg':'transparent','clusterBorder':'#6a1b4d','titleColor':'#d46a9f'}}}%%
flowchart LR
    A("Camera<br/>low-light detection"):::d --> B("LBPH<br/>face recognition"):::m --> C("Access decision"):::m --> D("AES-256 storage<br/>+ LSB-watermarked logs"):::h
    classDef d fill:#2a1030,stroke:#d46a9f,stroke-width:1px,color:#f5e6ee;
    classDef m fill:#6a1b4d,stroke:#d46a9f,stroke-width:1px,color:#ffffff;
    classDef h fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
    linkStyle default stroke:#d46a9f,stroke-width:1px;
```

<details>
<summary><b>📁 More builds (development)</b></summary>

<br/>

#### 🦷 Dental Clinic Management
Full-stack medical practice platform on Symfony: patients, scheduling, invoicing, PDF reports (DomPDF) and Stripe payments. [Repo](https://github.com/maissahamdi047-sys/Dental-Clinic) · [Demo](https://github.com/maissahamdi047-sys/Dental-Clinic/releases/download/v1.2/Enregistrement.2026-06-18.212640.mp4)

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'13px','primaryColor':'#2a1030','primaryTextColor':'#f5e6ee','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f','edgeLabelBackground':'#0d1117','tertiaryColor':'#0d1117','clusterBkg':'transparent','clusterBorder':'#6a1b4d','titleColor':'#d46a9f'}}}%%
flowchart LR
    A("Patients"):::d --> B("Scheduling"):::d --> C("Invoicing"):::m --> D("PDF reports<br/>DomPDF"):::m
    C --> E("Stripe<br/>payments"):::h
    classDef d fill:#2a1030,stroke:#d46a9f,stroke-width:1px,color:#f5e6ee;
    classDef m fill:#6a1b4d,stroke:#d46a9f,stroke-width:1px,color:#ffffff;
    classDef h fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
    linkStyle default stroke:#d46a9f,stroke-width:1px;
```

#### 🌍 Tunisco
Tunisia tourism platform with an interactive map and booking flow. [Screenshot](https://github.com/maissahamdi047-sys/TUNISCO/releases/download/v1.3/1777157875891.jpg)

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'13px','primaryColor':'#2a1030','primaryTextColor':'#f5e6ee','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f','edgeLabelBackground':'#0d1117','tertiaryColor':'#0d1117','clusterBkg':'transparent','clusterBorder':'#6a1b4d','titleColor':'#d46a9f'}}}%%
flowchart LR
    A("Visitor"):::d --> B("Interactive map<br/>HTML5 · CSS3 · JS"):::m --> C("Booking flow"):::h
    classDef d fill:#2a1030,stroke:#d46a9f,stroke-width:1px,color:#f5e6ee;
    classDef m fill:#6a1b4d,stroke:#d46a9f,stroke-width:1px,color:#ffffff;
    classDef h fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
    linkStyle default stroke:#d46a9f,stroke-width:1px;
```

#### 🤖 Mars AI Assistant
Multi-model chatbot (Groq and Gemini) with voice input and file upload. [Repo](https://github.com/maissahamdi047-sys/chatbot)

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'13px','primaryColor':'#2a1030','primaryTextColor':'#f5e6ee','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f','edgeLabelBackground':'#0d1117','tertiaryColor':'#0d1117','clusterBkg':'transparent','clusterBorder':'#6a1b4d','titleColor':'#d46a9f'}}}%%
flowchart LR
    A("Text · voice · file upload"):::d --> B("Streamlit app"):::m --> C("Groq / Gemini<br/>multi-model"):::m --> D("Answer"):::h
    classDef d fill:#2a1030,stroke:#d46a9f,stroke-width:1px,color:#f5e6ee;
    classDef m fill:#6a1b4d,stroke:#d46a9f,stroke-width:1px,color:#ffffff;
    classDef h fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
    linkStyle default stroke:#d46a9f,stroke-width:1px;
```

#### 🎮 Hangman Game
Graphical Hangman with a full JavaFX interface, packaged with Maven. [Repo](https://github.com/maissahamdi047-sys/Hangman_Game)

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'13px','primaryColor':'#2a1030','primaryTextColor':'#f5e6ee','primaryBorderColor':'#d46a9f','lineColor':'#d46a9f','edgeLabelBackground':'#0d1117','tertiaryColor':'#0d1117','clusterBkg':'transparent','clusterBorder':'#6a1b4d','titleColor':'#d46a9f'}}}%%
flowchart LR
    A("JavaFX interface"):::d --> B("Maven build"):::h
    classDef d fill:#2a1030,stroke:#d46a9f,stroke-width:1px,color:#f5e6ee;
    classDef m fill:#6a1b4d,stroke:#d46a9f,stroke-width:1px,color:#ffffff;
    classDef h fill:#1a0b2e,stroke:#c2185b,stroke-width:2px,color:#ffffff;
    linkStyle default stroke:#d46a9f,stroke-width:1px;
```

</details>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a0b2e,50:c2185b,100:1a0b2e&height=3&section=header&animation=twinkling" width="100%" alt=""/>

## 🛠️ Tech Stack

<div align="center">

**Languages**<br/>
<img src="https://skillicons.dev/icons?i=py,java,php,js&theme=dark&perline=10" alt="py,java,php,js"/>

<br/>

**Web & Frameworks**<br/>
<img src="https://skillicons.dev/icons?i=spring,nextjs,fastapi,flask,symfony&theme=dark&perline=10" alt="spring,nextjs,fastapi,flask,symfony"/>

<br/>

**DevOps & Cloud**<br/>
<img src="https://skillicons.dev/icons?i=docker,githubactions,terraform,aws,linux,git,github&theme=dark&perline=10" alt="docker,githubactions,terraform,aws,linux,git,github"/> <img src="https://cdn.simpleicons.org/redhat/EE0000" width="56" height="56" alt="Red Hat" title="Red Hat"/>

<br/>

**Pipeline Security**<br/>
<img src="https://github.com/semgrep.png?size=96" width="56" height="56" alt="Semgrep" title="Semgrep"/> <img src="https://github.com/gitleaks.png?size=96" width="56" height="56" alt="Gitleaks" title="Gitleaks"/> <img src="https://github.com/aquasecurity.png?size=96" width="56" height="56" alt="Trivy" title="Trivy"/> <img src="https://github.com/OWASP.png?size=96" width="56" height="56" alt="OWASP" title="OWASP"/>

<br/>

**Data, Databases & Monitoring**<br/>
<img src="https://skillicons.dev/icons?i=mysql,postgres,redis,grafana,prometheus&theme=dark&perline=10" alt="mysql,postgres,redis,grafana,prometheus"/> <img src="https://github.com/zabbix.png?size=96" width="56" height="56" alt="Zabbix" title="Zabbix"/> <img src="https://github.com/haproxy.png?size=96" width="56" height="56" alt="HAProxy" title="HAProxy"/>

<br/>

**SOC & Blue Team**<br/>
<img src="https://github.com/wazuh.png?size=96" width="56" height="56" alt="Wazuh" title="Wazuh"/> <img src="https://github.com/OISF.png?size=96" width="56" height="56" alt="Suricata" title="Suricata"/> <img src="https://github.com/pfsense.png?size=96" width="56" height="56" alt="pfSense" title="pfSense"/> <img src="https://github.com/TheHive-Project.png?size=96" width="56" height="56" alt="TheHive" title="TheHive"/> <img src="https://github.com/Shuffle.png?size=96" width="56" height="56" alt="Shuffle" title="Shuffle"/> <img src="https://github.com/wireshark.png?size=96" width="56" height="56" alt="Wireshark" title="Wireshark"/>

<br/>

**Networks**<br/>
<img src="https://github.com/cisco.png?size=96" width="56" height="56" alt="Cisco" title="Cisco"/> <img src="https://github.com/GNS3.png?size=96" width="56" height="56" alt="GNS3" title="GNS3"/>

<br/>

**Offensive (lab)**<br/>
<img src="https://skillicons.dev/icons?i=kali&theme=dark&perline=10" alt="kali"/> <img src="https://github.com/PortSwigger.png?size=96" width="56" height="56" alt="Burp Suite" title="Burp Suite"/> <img src="https://github.com/BloodHoundAD.png?size=96" width="56" height="56" alt="BloodHound" title="BloodHound"/> <img src="https://github.com/hashcat.png?size=96" width="56" height="56" alt="Hashcat" title="Hashcat"/>

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a0b2e,50:c2185b,100:1a0b2e&height=3&section=header&animation=twinkling" width="100%" alt=""/>

## 💼 Experience

**Network Architecture Design Intern** · BIAT Innovation & Technology · La Goulette, Tunisia (hybrid) · *Jul 2025 → present*

Collapsed Core design for banking infrastructure:
- **Segmentation:** VLAN-based separation of services
- **Hardening:** ACLs and traffic-filtering policies
- **Routing:** OSPF and BGP for inter-site connectivity
- **Availability:** HSRP, EtherChannel, Spanning Tree
- **Services:** DHCP deployment

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1a0b2e,50:c2185b,100:1a0b2e&height=3&section=header&animation=twinkling" width="100%" alt=""/>

## 📊 GitHub activity

<div align="center">

<img src="https://img.shields.io/github/followers/maissahamdi047-sys?style=for-the-badge&color=6a1b4d&labelColor=1a0b2e&logo=github&logoColor=D46A9F" alt="Followers"/>
<img src="https://img.shields.io/github/last-commit/maissahamdi047-sys/SOC?style=for-the-badge&color=6a1b4d&labelColor=1a0b2e&logo=git&logoColor=D46A9F&label=last%20commit" alt="Last commit"/>

<br/><br/>

<img src="https://ghchart.rshah.org/c2185b/maissahamdi047-sys" alt="Contribution graph" width="95%"/>

<br/><br/>

## 🤝 Let's connect

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&duration=3000&pause=1000&color=D46A9F&background=1A0B2E00&center=true&vCenter=true&width=700&height=40&lines=Let%27s+talk+DevSecOps;Let%27s+talk+SOC+%26+detection;Let%27s+talk+secure+networks" alt="Typing"/>

Looking for a **PFE internship (2026-2027)** in **DevSecOps · SOC · Network Security**.

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-D46A9F?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maissa-hamdi-04a75a390) [![Email](https://img.shields.io/badge/Send_an_Email-C2185B?style=for-the-badge&logo=gmail&logoColor=white)](mailto:maissahamdi047@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:c2185b,50:6a1b4d,100:1a0b2e&height=100&section=footer&animation=twinkling" width="100%" alt=""/>

</div>
