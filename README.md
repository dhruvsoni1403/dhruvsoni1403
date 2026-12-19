<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1b2a,100:1b998b&height=180&section=header&text=Dhruv%20Patadia&fontColor=ffffff&fontSize=46&fontAlignY=38&desc=Cybersecurity%20%7C%20VAPT%20%7C%20Python%20Automation&descAlignY=60&descSize=17" alt="Dhruv Patadia banner" />

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&pause=1200&color=1B998B&center=true&vCenter=true&width=640&lines=VAPT+Intern+Candidate;Building+ThreatLens%3A+a+local+security+toolkit;Python+%7C+Linux+%7C+OWASP+Top+10;Discover.+Analyze.+Learn.+Secure.)](https://github.com/dhruvsoni1403)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Dhruv%20Patadia-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dhruv-patadia-509450284)
![Location](https://img.shields.io/badge/Ahmedabad-India-0d1b2a?style=for-the-badge&logo=googlemaps&logoColor=1b998b)
![Status](https://img.shields.io/badge/Open%20to-VAPT%20Internships-1b998b?style=for-the-badge)

</div>

---

## `> whoami`

B.Tech Computer Science Engineering student (2025 - 2028) and cybersecurity apprentice at TechDefence, Ahmedabad.
I focus on **Vulnerability Assessment and Penetration Testing (VAPT)** and like automating repetitive security checks with **Python on Linux**.
I have working knowledge across security domains (network security, SOC fundamentals, incident response, threat intelligence) and go deepest on web and network VAPT.

---

## `> featured: ThreatLens`

**ThreatLens** is a local security assessment toolkit that runs on your own PC (browser extension + Python companion). It is **in active development**.
Everything it does is scoped, read-only and non-destructive, and secrets are masked in all output.

```mermaid
flowchart LR
    A[Target / Artifacts] --> B[Authorization and SSRF Gate]
    B --> C[Web Audit<br/>TLS, Headers, CORS, JS Bundles]
    B --> D[Network Audit<br/>Ports, Banners, ML Triage]
    B --> E[SOC Hunter<br/>Logs, Email, IOCs, SAST]
    C --> F[Correlation and Risk Score 0-100]
    D --> F
    E --> F
    F --> G[Reports<br/>JSON / Markdown]
```

<details>
<summary><b>Web and Surface Auditor</b></summary>

- TLS certificate and protocol audit, including legacy TLS 1.0 / 1.1 checks
- Security headers (CSP, HSTS, X-Frame-Options and more), cookie flags, CORS reflection, risky HTTP methods
- JavaScript bundle analysis: exposed `.js.map` source maps, outdated libraries, hardcoded secrets (always masked)
- Exposed files such as `/.env` and `/.git/HEAD`, with SPA soft-404 filtering to cut false positives
- Findings mapped to CWE and OWASP Top 10:2025 with remediation steps

</details>

<details>
<summary><b>Network Exposure and ML Triage</b></summary>

- Authorized TCP port and banner scanner (Nmap when available, Python fallback)
- Multinomial Naive Bayes classifier that labels exposed services by role
- 2x2 confusion matrix with precision, recall, F1 and accuracy against an expected port list

</details>

<details>
<summary><b>SOC Artifact Hunter</b></summary>

- Sigma-style log detections mapped to MITRE ATT&CK, plus brute-force-to-success correlation
- Phishing email (`.eml`) header analysis: SPF / DKIM / DMARC, Return-Path mismatch, punycode lookalikes
- IOC refang / defang, Splunk and Sentinel query pivots, STIX 2.1 export
- Safe source-code and ZIP secret and SAST scanning with zip-bomb and path-traversal guards

</details>

The standalone, dependency-free Python editions of these modules are in **[threatlens-toolkit](https://github.com/dhruvsoni1403/threatlens-toolkit)**.

---

## `> toolbox`

**Languages and platforms**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

**Security**

![Burp Suite](https://img.shields.io/badge/Burp%20Suite-FF6633?style=for-the-badge&logo=portswigger&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-0E83CD?style=for-the-badge&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![OWASP](https://img.shields.io/badge/OWASP%20Top%2010-000000?style=for-the-badge&logo=owasp&logoColor=white)

---

## `> currently`

- Building ThreatLens and hardening its web, network and SOC modules
- Practicing VAPT in hands-on labs and writing reproducible bug reports
- Learning Machine Learning to improve security triage

---

## `> responsible use`

My tools are for **authorized testing only**. Run them against systems you own or have written permission to assess.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1b998b,100:0d1b2a&height=100&section=footer" alt="footer" />

</div>
