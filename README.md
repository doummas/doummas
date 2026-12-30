<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rounded&color=0:0D1117,50:161B22,100:5B1326&height=200&section=header&text=DOUMMAS&fontSize=58&fontColor=FFFFFF&fontAlignY=36&desc=Build%20it.%20Break%20it.%20Understand%20it.%20Secure%20it.&descAlignY=62&descSize=17" width="100%" alt="Doummas — Offensive Security and Vulnerability Research" />

<br>

<a href="https://github.com/doummas">
<img src="https://img.shields.io/badge/GitHub-doummas-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</a>
<a href="https://hackerone.com/doummas1?type=user">
<img src="https://img.shields.io/badge/HackerOne-doummas1-CC2936?style=for-the-badge&logo=hackerone&logoColor=white" alt="HackerOne" />
</a>
<a href="https://tryhackme.com/p/sammoud666">
<img src="https://img.shields.io/badge/TryHackMe-sammoud666-212C42?style=for-the-badge&logo=tryhackme&logoColor=white" alt="TryHackMe" />
</a>
<a href="https://medium.com/@doummas">
<img src="https://img.shields.io/badge/Medium-%40doummas-111111?style=for-the-badge&logo=medium&logoColor=white" alt="Medium" />
</a>

<br><br>

<img src="https://img.shields.io/badge/Bug_Bounty-4_Resolved_Reports-CC2936?style=flat-square" alt="4 resolved bug bounty reports" />
<img src="https://img.shields.io/badge/Impact-Critical_Report-8B0000?style=flat-square" alt="Critical report" />
<img src="https://img.shields.io/badge/TryHackMe-Top_1%25-212C42?style=flat-square" alt="TryHackMe Top 1%" />
<img src="https://img.shields.io/badge/HackerOne-ID_Verified-1F6FEB?style=flat-square" alt="HackerOne ID verified" />

</div>

<br>

## 01 / Profile

> *Build systems from scratch. Break them with permission. Understand why they failed.*

I'm **Doummas** (also **sam**) — a high school student and bug bounty hunter focused on **web & API security**, **security tooling**, and **vulnerability research**. I don't want to only run tools: I build the platforms, infrastructure, and labs behind them so I can understand every layer of an attack and its defense.

<table>
<tr>
<td width="54%" valign="top">

**What I do**

- Hunt for vulnerabilities on authorized targets and bug bounty programs
- Build scope-aware reconnaissance, scanning, and assessment tooling in Python
- Document exploitation chains from web entry points to privilege escalation
- Study enterprise architecture, Windows, and Active Directory security

</td>
<td width="46%" valign="top">

```yaml
handle: doummas
focus:
  - Web & API security
  - Vulnerability research
  - Offensive tool development
building:
  - APEX assessment platform
  - SentinelRecon
  - ACME enterprise lab
principle: authorized_testing_only
```

</td>
</tr>
</table>

<sub>Authorized research only — all testing and assessment work are performed within explicit scope, controlled labs, or on systems I own.</sub>

## 02 / Selected Systems

<table>
<tr>
<td width="100%" valign="top">

### APEX — Authorized Security Assessment Platform

**Evidence-based attack-surface and vulnerability-research platform · Python · v0.12.0**

APEX combines active and passive assessment with local source analysis, strict scope enforcement, and evidence-driven reporting. Rather than treating scanner output as proof, it separates observations from verified findings and explicitly reports what was — and was not — tested.

- **Hard safety boundaries:** domain/CIDR allowlists, exclusions, rate and concurrency limits, request budgets, five execution modes (`PASSIVE` to `LAB_ONLY`), emergency stop, and audit logging.
- **Broad coverage:** web/API/WordPress checks, DNS/TLS/port reconnaissance, SAST, SCA, IaC review, and local source-to-sink research tooling.
- **Evidence-first reporting:** Markdown, HTML, PDF, DOCX, and SARIF output, plus persisted scan history and provenance rules.
- **Developer workflow:** Typer CLI, FastAPI API and web dashboard, scan-as-code (`apex.yaml`) with dry-run planning, and a `pytest` test suite.

`Python 3.11+` · `FastAPI` · `Typer` · `SQLAlchemy` · `Pydantic` · `SARIF` · `SAST / SCA / IaC`

**[Explore APEX →](https://github.com/doummas/apex-web-scanner/tree/main/repo/apex-platform)** &nbsp;·&nbsp; [Repository root](https://github.com/doummas/apex-web-scanner)

</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">

### [SentinelRecon](https://github.com/doummas/sentinel_recon)

**Modular asynchronous reconnaissance & OSINT framework**

Maps externally visible attack surface by combining passive intelligence sources with explicitly confirmed active discovery.

- Subdomain discovery via Certificate Transparency and optional VirusTotal, SecurityTrails, and Shodan integrations
- Historical URL collection from Wayback Machine, Common Crawl, and AlienVault OTX with root-domain filtering
- Hybrid-mode DNS resolution, limited TCP/service checks, fingerprinting, and depth-limited crawling
- Structured JSON datasets and Markdown reports, rate limiting, and `--confirm-scope` gating

`Python` · `Async` · `OSINT` · `Reconnaissance`

</td>
<td width="50%" valign="top">

### [ACME Corporation](https://github.com/doummas/ACME)

**Enterprise infrastructure & cybersecurity lab — in development**

A simulated company designed end to end to study how enterprise infrastructure is architected, attacked, and secured.

- Role-based access-control matrix across seven departments, including least-privilege and request-based access concepts
- Corporate web application prototype in HTML/CSS
- 12-phase roadmap covering network design, virtualization, Windows Server, Active Directory, databases, monitoring, penetration testing, and remediation
- Phase 1 (company planning and access model) complete; infrastructure phases in progress

`Enterprise Lab` · `RBAC` · `Active Directory` · `Blue / Red Team`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Ai-scripts](https://github.com/doummas/Ai-scripts)

**Security research scripts & packaged tooling**

An evolving collection of reconnaissance and WordPress assessment utilities.

- `WPRecon`, `deep_recon`, and `recon-framework` packages
- `subprobe.py` and web/WordPress active and passive scanning scripts
- Dorking and enumeration helpers for authorized assessments

`Python` · `WordPress` · `Automation`

</td>
<td width="50%" valign="top">

### [network_scanner](https://github.com/doummas/network_scanner)

**Lightweight TCP port scanner built from first principles**

Written to understand how network reconnaissance tools work under the hood using Python sockets rather than heavy frameworks.

- Single-port and custom-range TCP connect scanning with service mapping
- Reverse DNS resolution, MAC discovery, and vendor lookup
- Optional text-file reporting

[Read the companion engineering write-up →](https://medium.com/@doummas/building-a-lightweight-tcp-port-scanner-in-python-sockets-service-detection-and-vendor-lookups-c81c12642b2e)

`Python` · `Sockets` · `Networking`

</td>
</tr>
</table>

<details>
<summary><b>More repositories &amp; foundations</b></summary>
<br>

| Repository | What it contains |
| :--- | :--- |
| [`tools`](https://github.com/doummas/tools) | Offensive scripting experiments, including directory filtering, SID filtering, hash cracking, and reverse-shell generation helpers |
| [`bash_script`](https://github.com/doummas/bash_script) | Practical shell utilities for CTF directory setup, IP checks, and virtual-host fuzzing |
| [`Learning-c`](https://github.com/doummas/Learning-c) | C programming exercises supporting my low-level and memory-corruption learning path |
| [`python_school`](https://github.com/doummas/python_school) | Python fundamentals practice: arithmetic, matrices, sorting, and approximations |

</details>

## 03 / Research & Writing

I document both **how exploits work** and **how defenses fail** — from HTB / TryHackMe kill chains to LLM guardrail testing and networking fundamentals.

| Domain | Article | What it covers |
| :--- | :--- | :--- |
| **AI Safety** | [I Tricked an AI Into Writing Malware. Then I Made It My Project.](https://medium.com/@yahya.sammoud66/i-tricked-an-ai-into-writing-malware-then-i-made-it-my-project-e522a61460cb) | Context fragmentation and guardrail bypass research explored inside a sealed VM, plus lessons for LLM application defenses |
| **Tool Development** | [Building a Lightweight TCP Port Scanner in Python](https://medium.com/@doummas/building-a-lightweight-tcp-port-scanner-in-python-sockets-service-detection-and-vendor-lookups-c81c12642b2e) | TCP handshakes, socket timeouts, service identification, and MAC/vendor enrichment |
| **Linux Internals** | [Linux Privilege Escalation: A Practical Guide from Enumeration to Root](https://medium.com/@doummas/linux-privilege-escalation-a-practical-guide-from-enumeration-to-root-32c022547a0e) | SUID, sudo misconfigurations, cron, PATH abuse, groups, and enumeration priorities |
| **Web → Binary** | [Dave’s Blog — TryHackMe Writeup](https://medium.com/@doummas/daves-blog-tryhackme-writeup-dcc759f75baa) | NoSQL injection, JWT analysis, command execution, and an x86-64 stack-based buffer overflow |
| **Full Kill Chain** | [Hack The Box: TwoMillion — Full Walkthrough](https://medium.com/@doummas/hack-the-box-twomillion-full-walkthrough-from-enumeration-to-root-7224ec69d63b) | JavaScript analysis, API authorization flaws, command injection, and CVE-2023-0386 |
| **Service Exploitation** | [Solar Flare Walkthrough](https://medium.com/@doummas/solar-flare-walkthrough-663473586be9) | Exposed Memcached session recovery, log poisoning, and post-access credential discovery |

Also published on Medium: **Building SentinelRecon**, **Computer Networking for Beginners: From IP Addresses to Firewalls**, and additional **TryHackMe walkthroughs**.

**[Read everything on Medium →](https://medium.com/@doummas)**

## 04 / Toolkit & Domains

<p align="center">
<img src="https://skillicons.dev/icons?i=python,bash,c,js,html,css,linux,git&theme=dark" alt="Python, Bash, C, JavaScript, HTML, CSS, Linux, Git" />
</p>

<table>
<tr>
<td width="33%" valign="top">

**Offensive Security**

- Web & API vulnerability assessment
- Reconnaissance & attack-surface mapping
- Bug bounty methodology & reporting
- Linux privilege escalation
- Memory-corruption fundamentals
- LLM prompt-injection research

</td>
<td width="33%" valign="top">

**Engineering**

- Python security automation
- Async reconnaissance pipelines
- REST APIs & CLI applications (`FastAPI`, `Typer`)
- Static analysis & report generation (`SARIF`, HTML, PDF)
- Bash scripting & Git workflows

</td>
<td width="33%" valign="top">

**Platforms & Tools**

- Burp Suite · Nmap · Metasploit
- Gobuster · Dirsearch · Nuclei integration
- Linux & Windows environments
- Docker & isolated lab VMs
- Windows Server / Active Directory *(lab focus)*

</td>
</tr>
</table>

## 05 / Current Trajectory

```text
RECON & WEB  ──►  EXPLOITATION  ──►  SECURITY ENGINEERING  ──►  RED TEAM & VULN RESEARCH
```

<table>
<tr>
<td width="33%" valign="top">

**Now — deepening**

- Bug bounty hunting and web/API exploitation
- APEX and reconnaissance tooling
- HTB and TryHackMe attack chains
- C fundamentals and low-level security

</td>
<td width="33%" valign="top">

**Next — building**

- ACME network architecture and virtualization
- Windows Server and Active Directory deployment
- Internal applications, databases, and monitoring
- Purple-team style testing and remediation loops

</td>
<td width="33%" valign="top">

**Long-term — mastering**

- Red teaming and adversary simulation
- Enterprise security architecture
- Deep vulnerability research and coordinated disclosure

</td>
</tr>
</table>

## 06 / Collaborate

I'm actively looking to connect with other **bug bounty hunters**, **security tool builders**, and **CTF players**. If you want to collaborate on an in-scope research project, review security tooling, or work through labs together, reach out:

<div align="center">
<br>

<a href="https://hackerone.com/doummas1?type=user">
<img src="https://img.shields.io/badge/Find_me_on_HackerOne-CC2936?style=for-the-badge&logo=hackerone&logoColor=white" alt="HackerOne" />
</a>
<a href="https://tryhackme.com/p/sammoud666">
<img src="https://img.shields.io/badge/Add_me_on_TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=white" alt="TryHackMe" />
</a>
<a href="https://medium.com/@doummas">
<img src="https://img.shields.io/badge/Read_my_Medium-111111?style=for-the-badge&logo=medium&logoColor=white" alt="Medium" />
</a>
<a href="https://github.com/doummas?tab=repositories">
<img src="https://img.shields.io/badge/Browse_Repositories-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="Repositories" />
</a>

<br><br>

<sub>All security tooling and research shared here are intended for education, owned environments, and explicitly authorized assessments.</sub>

</div>

<img src="https://capsule-render.vercel.app/api?type=rounded&color=0:5B1326,50:161B22,100:0D1117&height=90&section=footer" width="100%" alt="" />
