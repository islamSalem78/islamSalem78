<!-- ====================================================== -->
<!-- ISV0x1 — Islam Salem | OFFENSIVE SECURITY PROFILE      -->
<!-- Red Team Identity | Black / Crimson / Electric Blue    -->
<!-- ====================================================== -->

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=230&section=header&text=ISV0x1&fontSize=76&fontColor=ffffff&fontAlignY=38&desc=OFFENSIVE%20SECURITY%20%7C%20VULNERABILITY%20RESEARCH&descAlignY=60&descSize=16&animation=fadeIn&color=0:08090D,45:4A0B18,75:9B1C32,100:0B3D91" alt="ISV0x1 — Offensive Security | Vulnerability Research" />

# Islam Salem · ISV0x1

### Junior Penetration Tester &nbsp;|&nbsp; Security Researcher

**Web Security · Vulnerability Research · Red & Purple Teaming**

Exploit Development · Reverse Engineering · Bug Bounty · DFIR · CTFs

<br/>

<a href="https://www.linkedin.com/in/islam-salem-5a13a032b">
  <img src="https://img.shields.io/badge/LINKEDIN-CONNECT-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="https://isv0x1.medium.com/">
  <img src="https://img.shields.io/badge/MEDIUM-ARTICLES-111111?style=for-the-badge&logo=medium&logoColor=white" alt="Medium articles"/>
</a>
<a href="https://tryhackme.com/p/00xxISvxx">
  <img src="https://img.shields.io/badge/TRYHACKME-PROFILE-B91C36?style=for-the-badge&logo=tryhackme&logoColor=white" alt="TryHackMe profile"/>
</a>
<a href="https://hackerone.com/isl_argent">
  <img src="https://img.shields.io/badge/HACKERONE-RESEARCH-202020?style=for-the-badge&logo=hackerone&logoColor=white" alt="HackerOne research"/>
</a>

<br/>

<img src="https://img.shields.io/badge/STATUS-ACTIVE%20RESEARCH-EF4444?style=flat-square" alt="Status: active research"/>
<img src="https://img.shields.io/badge/FOCUS-OFFENSIVE%20SECURITY-2563EB?style=flat-square" alt="Focus: offensive security"/>

<br/><br/>

<!-- AT A GLANCE -->

<img src="https://img.shields.io/badge/GHSA%20ADVISORIES-4-F04452?style=for-the-badge&labelColor=1F2937" alt="4 published GHSA advisories"/>
<img src="https://img.shields.io/badge/SECURITY%20PROJECTS-3-4B9EFF?style=for-the-badge&labelColor=1F2937" alt="3 security projects"/>
<img src="https://img.shields.io/badge/YARA%20RULES-108-EF4444?style=for-the-badge&labelColor=1F2937" alt="108 YARA rules"/>
<img src="https://img.shields.io/badge/TESTS%20PASSING-104%2F104-22C55E?style=for-the-badge&labelColor=1F2937" alt="104 of 104 tests passing"/>
<img src="https://img.shields.io/badge/ARTICLES-10%2B-4B9EFF?style=for-the-badge&labelColor=1F2937" alt="10+ technical articles published"/>

</div>

---

## `01` / ABOUT ME

Junior penetration tester and security researcher focused on **web application security**, **vulnerability research**, and **evidence-driven DFIR tooling**. I take applications apart — reading the source, tracing the trust boundaries, finding where the assumptions break — then prove the impact with a clear, reproducible PoC and a coordinated disclosure.

- **Web & API security** — authentication, authorization, broken access control, session management
- **Vulnerability research** — source review, root-cause analysis, responsible disclosure
- **Offensive testing** — red & purple teaming, exploit development, reverse engineering, CTFs
- **DFIR tooling** — building analyst-first tools across cloud, network, host and malware evidence

> *Effective security research goes beyond discovering vulnerabilities — it requires understanding why they exist, proving their impact, and communicating meaningful remediation.*

**Currently:** shipping **CloudTrace AI v1.0** · writing **Cyber Incident Files — Case 02** · publishing research on [Medium](https://isv0x1.medium.com/)

---

## `02` / SECURITY RESEARCH

### Published Security Advisories

**4 coordinated disclosures across 2 open-source projects — all fixed.**

| Project | Finding | Severity | CWE | Advisory |
| :--- | :--- | :---: | :---: | :---: |
| **nginx-ui** | **Backup session exposure** — a full-backup export via an `api:write` service token still carried active interactive login sessions; replaying one reached routes that service tokens are denied.<br/><sub>Fixed in 2.9.1</sub> | <img src="https://img.shields.io/badge/MODERATE%20%C2%B7%206.6-D97706?style=flat-square" alt="Moderate, CVSS 6.6"/> | `CWE-863` | [`GHSA-hf3h-p3fr-3f2r`](https://github.com/0xJacky/nginx-ui/security/advisories/GHSA-hf3h-p3fr-3f2r) |
| **nginx-ui** | **OpenAI API key exfiltration** — changing the saved `BaseUrl` / proxy while sending the redacted-token sentinel preserved the stored key and sent it to an attacker-controlled endpoint.<br/><sub>Fixed in 2.9.1</sub> | <img src="https://img.shields.io/badge/LOW%20%C2%B7%202.7-3B82F6?style=flat-square" alt="Low, CVSS 2.7"/> | `CWE-522` | [`GHSA-p355-qjwh-8hgm`](https://github.com/0xJacky/nginx-ui/security/advisories/GHSA-p355-qjwh-8hgm) |
| **nginx-ui** | **JWT secret overwrite** — `JwtSecret` was writable through the settings API, invalidating every active session at once and persisting in `app.ini`.<br/><sub>Fixed in 2.9.1</sub> | <img src="https://img.shields.io/badge/LOW%20%C2%B7%203.8-3B82F6?style=flat-square" alt="Low, CVSS 3.8"/> | `CWE-863` | [`GHSA-2rjr-44wx-8qpg`](https://github.com/0xJacky/nginx-ui/security/advisories/GHSA-2rjr-44wx-8qpg) |
| **NetBird**<br/><sub>dashboard</sub> | **Browser RDP client TOFU bypass** — after one accepted host certificate, a page-wide latch silently auto-accepted later certificate changes, exposing RDP credentials to a substituted endpoint.<br/><sub>CVSS 4.0 · fixed in dashboard 2.96.0</sub> | <img src="https://img.shields.io/badge/MODERATE%20%C2%B7%205.9-D97706?style=flat-square" alt="Moderate, CVSS 5.9"/> | `CWE-295` | [`GHSA-hp75-qfqq-74m7`](https://github.com/netbirdio/netbird/security/advisories/GHSA-hp75-qfqq-74m7) |

<div align="center">

<img src="https://img.shields.io/badge/RESPONSIBLE-DISCLOSURE-EF4444?style=flat-square" alt="Responsible disclosure"/>
<img src="https://img.shields.io/badge/SOURCE%20REVIEW-%E2%86%92%20ROOT%20CAUSE%20%E2%86%92%20PoC-2563EB?style=flat-square" alt="Source review, root cause, proof of concept"/>

</div>

---

## `03` / FEATURED PROJECTS

### 01 · CloudTrace AI

| <a href="https://github.com/islamSalem78/CloudTraceAI"><img src="https://raw.githubusercontent.com/islamSalem78/CloudTraceAI/main/assets/cover.png" width="400" alt="CloudTrace AI — Cloud DFIR platform cover"/></a> | **Cloud DFIR platform for Huawei Cloud ECS, RDS & ModelArts** — one desktop workspace for cloud log forensics, network capture analysis, live host triage, static malware analysis and tamper-evident chain of custody.<br/>• Cloud CTS + OBS audit-log forensics with deterministic anomaly detectors<br/>• Streaming PCAP/PcapNG — C2 beacon, port-scan, DNS-tunneling & exfiltration detection<br/>• Persistence hunter · PE/ELF malware lab · cross-layer ATT&CK attack map<br/>• SHA-256 hash-chained custody · PDF reports · STIX/CSV IOC export<br/><br/>`Electron` · `React` · `Node.js` · `Python` · **v1.0.0** · 1,249-event demo → 6-stage ATT&CK attack map<br/><br/>[**EXPLORE CLOUDTRACE AI →**](https://github.com/islamSalem78/CloudTraceAI) |
| :---: | :--- |

### 02 · Iv_Scope

| <a href="https://github.com/islamSalem78/Iv_Scope"><img src="https://raw.githubusercontent.com/islamSalem78/Iv_Scope/main/banner.png" width="400" alt="Iv_Scope — Advanced Static File Analysis Toolkit banner"/></a> | **Advanced static file analysis toolkit** — deep, explainable triage of suspicious files without ever executing them.<br/>• PE · ELF · Mach-O · PDF · archives · scripts — content-first identification<br/>• **108 built-in YARA rules** across 20 categories · explainable 0–100 risk engine<br/>• ClamAV · VirusTotal hash intel (opt-in) · local IOC store · 16-section terminal report<br/>• **104/104 tests passing**, including a benign Windows-System32 silence corpus<br/><br/>`Python` · `YARA` · `ClamAV` · `VirusTotal` · Linux / WSL<br/><br/>[**EXPLORE IV_SCOPE →**](https://github.com/islamSalem78/Iv_Scope) |
| :---: | :--- |

### 03 · Cyber Incident Files

| <a href="https://github.com/islamSalem78/Cyber-Incident-Files"><img src="https://raw.githubusercontent.com/islamSalem78/Cyber-Incident-Files/main/main.png" width="400" alt="Cyber Incident Files — series poster"/></a> | **Real-world cyberattack investigations & simulated labs** — a 50-case educational series that turns major incidents into hands-on investigations.<br/>• **Case 01 — MGM Resorts Cyberattack (2023)** available now: attack chain, Docker lab, walkthrough & evidence<br/>• Public incident facts paired with controlled, self-contained lab simulations<br/>• Cases 02–50 in development · write-ups published on Medium<br/><br/>`Python` · `Docker` · defensive / educational<br/><br/>[**EXPLORE CYBER INCIDENT FILES →**](https://github.com/islamSalem78/Cyber-Incident-Files) · [**READ CASE 01 →**](https://isv0x1.medium.com/cyber-incident-files-001-mgm-resorts-cyberattack-2023-from-help-desk-social-engineering-to-da5fcc0f0234) |
| :---: | :--- |

---

## `04` / TECHNICAL ARSENAL

<div align="center">

**Languages & Frameworks**

<img src="https://skillicons.dev/icons?i=python,bash,js,ts,php,c,go,nodejs,react,electron,tailwind,docker,git,linux,windows&theme=dark" alt="Python, Bash, JavaScript, TypeScript, PHP, C, Go, Node.js, React, Electron, Tailwind CSS, Docker, Git, Linux, Windows"/>

<br/><br/>

**Offensive Security**

<img src="https://img.shields.io/badge/BURP%20SUITE-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white" alt="Burp Suite"/>
<img src="https://img.shields.io/badge/PORTSWIGGER-FF6633?style=for-the-badge&logo=portswigger&logoColor=white" alt="PortSwigger"/>
<img src="https://img.shields.io/badge/NMAP-1679A7?style=for-the-badge" alt="Nmap"/>
<img src="https://img.shields.io/badge/METASPLOIT-2596CD?style=for-the-badge&logo=metasploit&logoColor=white" alt="Metasploit"/>
<img src="https://img.shields.io/badge/TRYHACKME-B91C36?style=for-the-badge&logo=tryhackme&logoColor=white" alt="TryHackMe"/>
<img src="https://img.shields.io/badge/HACK%20THE%20BOX-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=black" alt="Hack The Box"/>

<br/><br/>

**DFIR & Malware Analysis**

<img src="https://img.shields.io/badge/WIRESHARK-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark"/>
<img src="https://img.shields.io/badge/YARA-EF4444?style=for-the-badge" alt="YARA"/>
<img src="https://img.shields.io/badge/CLAMAV-4B9EFF?style=for-the-badge" alt="ClamAV"/>
<img src="https://img.shields.io/badge/VIRUSTOTAL-394EFF?style=for-the-badge&logo=virustotal&logoColor=white" alt="VirusTotal"/>
<img src="https://img.shields.io/badge/MITRE%20ATT%26CK-0D1117?style=for-the-badge" alt="MITRE ATT&amp;CK"/>

</div>

---

## `05` / WRITING

I publish vulnerability write-ups, incident investigations, CTF solutions and security fundamentals on [Medium](https://isv0x1.medium.com/).

| Article | Topic | Published |
| :--- | :--- | :---: |
| [Cyber Incident Files #001 — MGM Resorts Cyberattack (2023)](https://isv0x1.medium.com/cyber-incident-files-001-mgm-resorts-cyberattack-2023-from-help-desk-social-engineering-to-da5fcc0f0234) | Incident investigation | Dec 20, 2026 |
| [From a Broken Rating Dropdown to Root: Chaining SQLite SQL Injection into RCE](https://isv0x1.medium.com/from-a-broken-rating-dropdown-to-root-chaining-sqlite-sql-injection-into-rce-ieee-jordan-5c84b6011eed) | SQL injection → RCE | Dec 18, 2026 |
| [Pentesting 101: A Hands-On Walkthrough of Metasploitable2 with Nmap, Metasploit, John & Wireshark](https://isv0x1.medium.com/pentesting-101-a-hands-on-walkthrough-of-metasploitable2-with-nmap-metasploit-john-wireshark-6e7b993b5f9c) | Pentesting walkthrough | Dec 17, 2026 |
| [One Exposed API Key, 680 AWS Accounts: A Deep Dive into a Critical Bug Bounty Finding](https://isv0x1.medium.com/one-exposed-api-key-680-aws-accounts-a-deep-dive-into-a-critical-bug-bounty-finding-d2cddc42d606) | Bug bounty deep dive | Dec 14, 2026 |
| [XSS Explained: From a Simple alert(1) to Real-World Impact](https://isv0x1.medium.com/xss-explained-from-a-simple-alert-1-to-real-world-impact-cves-21c95cbb5cbe) | Web security | Nov 20, 2026 |
| [TOFU Bypass in a Browser RDP Client — CVSS 5.9](https://isv0x1.medium.com/tofu-bypass-in-one-of-open-source-project-browser-rdp-client-cvss-5-9-medium-7296e1e1283d) | Vulnerability research | Nov 18, 2026 |
| [Path Traversal: The Vulnerability That Lets You Walk Right Out the Front Door](https://isv0x1.medium.com/path-traversal-the-vulnerability-that-lets-you-walk-right-out-the-front-door-7f6d737ec0c0) | Web security | Nov 17, 2026 |
| [Tech Vision CTF 2026 — .NET Reverse Engineering Writeups](https://isv0x1.medium.com/tech-vision-ctf-2026-net-reverse-engineering-writeups-5480653388fa) | Reverse engineering | Nov 13, 2026 |
| [Session Management Weaknesses: 10 Ways Attackers Take Over Accounts](https://isv0x1.medium.com/session-management-weaknesses-10-ways-attackers-take-over-accounts-554491f8f274) | Web security | Nov 12, 2026 |
| [Inside Windows Monitoring: How Antivirus and EDR Observe System Activity](https://isv0x1.medium.com/inside-windows-monitoring-how-antivirus-and-edr-observe-system-activity-66646098d69e) | Detection engineering | Nov 6, 2026 |

<div align="center">

[**READ ALL ARTICLES ON MEDIUM →**](https://isv0x1.medium.com/)

</div>

---

## `06` / GITHUB ANALYTICS

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=islamSalem78&theme=github_dark">
  <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=islamSalem78&theme=github">
  <img width="98%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=islamSalem78&theme=github_dark" alt="islamSalem78 — GitHub profile summary"/>
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=islamSalem78&theme=github_dark">
  <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=islamSalem78&theme=github">
  <img width="48%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=islamSalem78&theme=github_dark" alt="GitHub stats — stars, commits, PRs, issues"/>
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=islamSalem78&theme=github_dark">
  <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=islamSalem78&theme=github">
  <img width="48%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=islamSalem78&theme=github_dark" alt="Top languages by commit"/>
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=islamSalem78&theme=dark&hide_border=true&background=0D1117&ring=F04452&fire=4B9EFF&currStreakLabel=F04452">
  <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=islamSalem78&theme=default&hide_border=true&background=FFFFFF&ring=B91C36&fire=2563EB&currStreakLabel=B91C36">
  <img width="70%" src="https://streak-stats.demolab.com?user=islamSalem78&theme=dark&hide_border=true&background=0D1117&ring=F04452&fire=4B9EFF&currStreakLabel=F04452" alt="GitHub contribution streak"/>
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=islamSalem78&theme=tokyo-night&hide_border=true&bg_color=0D1117&color=C9D1D9&line=F04452&point=4B9EFF&title_color=F04452">
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=islamSalem78&theme=github-compact&hide_border=true&bg_color=FFFFFF&color=1F2328&line=B91C36&point=2563EB&title_color=B91C36">
  <img width="98%" src="https://github-readme-activity-graph.vercel.app/graph?username=islamSalem78&theme=tokyo-night&hide_border=true&bg_color=0D1117&color=C9D1D9&line=F04452&point=4B9EFF&title_color=F04452" alt="Contribution activity graph"/>
</picture>

</div>

---

## `07` / CONNECT

<div align="center">

**Open to security research, responsible disclosure, CTF teams & collaboration.**

[LinkedIn](https://www.linkedin.com/in/islam-salem-5a13a032b) &nbsp;·&nbsp; [Medium](https://isv0x1.medium.com/) &nbsp;·&nbsp; [TryHackMe](https://tryhackme.com/p/00xxISvxx) &nbsp;·&nbsp; [HackerOne](https://hackerone.com/isl_argent) &nbsp;·&nbsp; [GitHub](https://github.com/islamSalem78)

<br/>

**RESEARCH · ANALYZE · EXPLOIT · SECURE**

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0B3D91,55:5B1020,100:08090D&height=120&section=footer" alt=""/>

</div>
