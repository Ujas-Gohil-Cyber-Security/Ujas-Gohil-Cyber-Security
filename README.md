<a name="top"></a>

<div align="center">

<sub><code>CYBER INTELLIGENCE INTERFACE</code></sub>

# GHOST PROTOCOL

## Ujas Gohil

<kbd>Cybersecurity Student</kbd> <kbd>Python Security Development</kbd> <kbd>Network Security</kbd> <kbd>AI Security</kbd>

**THINK LIKE AN ATTACKER. BUILD LIKE A DEFENDER.**

<a href="https://ujas-gohil-cyber-security.me"><img src="https://img.shields.io/badge/WEBSITE-OPEN%20PORTFOLIO-00E599?style=for-the-badge&labelColor=0D1117&logo=googlechrome&logoColor=white" alt="Open portfolio website"></a>
<a href="https://github.com/Ujas-Gohil-Cyber-Security?tab=repositories"><img src="https://img.shields.io/badge/GITHUB-BROWSE%20CODE-22D3EE?style=for-the-badge&labelColor=0D1117&logo=github&logoColor=white" alt="Browse GitHub repositories"></a>
<a href="https://www.linkedin.com/in/ujasgohil-cybersecurity/"><img src="https://img.shields.io/badge/LINKEDIN-CONNECT-FFB000?style=for-the-badge&labelColor=0D1117" alt="Connect on LinkedIn"></a>

---

<a href="#identity"><img src="https://img.shields.io/badge/01-IDENTITY-21262D?style=flat-square&labelColor=0D1117" height="28" alt="Identity"></a>
<a href="#projects"><img src="https://img.shields.io/badge/02-PROJECT%20ARCHIVE-21262D?style=flat-square&labelColor=0D1117" height="28" alt="Project Archive"></a>
<a href="#ai-security"><img src="https://img.shields.io/badge/03-AI%20SECURITY-21262D?style=flat-square&labelColor=0D1117" height="28" alt="Ai Security"></a>
<a href="#tech-stack"><img src="https://img.shields.io/badge/04-TECH%20STACK-21262D?style=flat-square&labelColor=0D1117" height="28" alt="Tech Stack"></a>
<a href="#research-log"><img src="https://img.shields.io/badge/05-RESEARCH%20LOG-21262D?style=flat-square&labelColor=0D1117" height="28" alt="Research Log"></a>
<a href="#github-intel"><img src="https://img.shields.io/badge/06-GITHUB%20INTEL-21262D?style=flat-square&labelColor=0D1117" height="28" alt="Github Intel"></a>
<a href="#connect"><img src="https://img.shields.io/badge/07-CONNECT-21262D?style=flat-square&labelColor=0D1117" height="28" alt="Connect"></a>

</div>

<a name="identity"></a>

## `01` Operator profile

I'm a diploma IT student learning cybersecurity by building the tools: capturing packets, writing detection rules, auditing web targets and putting a checkpoint between AI agents and the actions they request.

| Mission | Built with |
|---|---|
| **Observe** traffic | [Packet Sniffer](https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer) |
| **Detect** scans | [Mini IDS](https://github.com/Ujas-Gohil-Cyber-Security/mini-ids) |
| **Probe** targets | [Recon Tool](https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool) · [Web Scanner](https://github.com/Ujas-Gohil-Cyber-Security/advanced-web-security-scanner) |
| **Govern** AI agents | [AgentGuard V3](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3) |

<a name="projects"></a>

## `02` Security project archive

<table width="100%"><tr><td>

<sub><code>FILE 01</code> &nbsp; <b>FLAGSHIP · AI SECURITY</b> &nbsp; <code>STATUS: LEARNING PROTOTYPE</code></sub>

## [AgentGuard V3 ↗](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3)

**A zero-trust style checkpoint for AI agent tool calls.** An agent sends its request to AgentGuard, which checks policy, scores the risk, records it and returns a verdict.

<sub><b>STACK</b> &nbsp; Python · FastAPI · Pydantic · SQLAlchemy · SQLite · Streamlit · JWT</sub>

<a href="https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3"><img src="https://img.shields.io/badge/REPOSITORY-OPEN%20AGENTGUARD%20V3-00E599?style=flat-square&labelColor=0D1117&logo=github&logoColor=white" height="28" alt="Open the AGENTGUARD V3 repository"></a>

</td></tr></table>

```mermaid
flowchart TD
    A([Agent tool call]) --> B[Policy rules and risk score]
    B --> C{Verdict}
    C -->|score below 40| G[GREEN: run]
    C -->|score 40 to 74| Y[YELLOW: run and warn]
    C -->|score 75+ or violation| R[RED: hold]
    R --> H([Human approves or rejects])
    classDef g fill:#0d1117,stroke:#00e599,stroke-width:2px,color:#e6edf3
    classDef y fill:#0d1117,stroke:#ffb000,stroke-width:2px,color:#e6edf3
    classDef r fill:#0d1117,stroke:#ff6b6b,stroke-width:2px,color:#e6edf3
    class G g
    class Y y
    class R r
```

<details>
<summary><code>01 // OPEN THE AGENTGUARD ARCHITECTURE FILE</code></summary>
<br>

| Component | Role |
|---|---|
| [Proxy API](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3/blob/main/backend/api/routers/proxy.py) | Receives each tool request and enforces the verdict |
| [Policy engine](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3/blob/main/backend/engines/policy_engine.py) | Rules for filesystem changes, destructive queries and privileged commands |
| [Risk engine](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3/blob/main/backend/engines/risk_engine.py) | Heuristic 0 to 100 score with MITRE ATT&CK and OWASP LLM tags |
| [Decision engine](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3/blob/main/backend/engines/decision_engine.py) | Turns violations and score into GREEN, YELLOW or RED |
| [Dashboard](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3/tree/main/dashboard) | KPIs, incident queue and logs |
| [Simulator](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3/blob/main/simulator/agent_sim.py) | Generates sample agent traffic |

</details>

<table width="100%"><tr><td>

<sub><code>FILE 02</code> &nbsp; <b>RECONNAISSANCE</b> &nbsp; <code>STATUS: BUILT</code></sub>

### [Advanced Recon Tool ↗](https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool)

Takes a single domain name and builds a picture of what it exposes to the internet, from its DNS records and certificate to its open ports.

- DNS records, WHOIS data and TLS certificate details
- Scored audit of nine security headers, plus technology fingerprinting
- Threaded TCP connect scan of 19 common ports, with JSON and text reports

<sub><b>STACK</b> &nbsp; Python · Requests · dnspython · python-whois · Rich · <code>socket</code> · <code>ssl</code></sub>

<details>
<summary><code>02 // VIEW A HEADER AUDIT</code></summary>
<br>

<a href="https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool/blob/main/screenshots/security.png"><img src="https://raw.githubusercontent.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool/main/screenshots/security.png" width="100%" alt="Output of the recon tool security header audit, listing each header with status and severity"></a>

More captures: [port scan](https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool/blob/main/screenshots/ports.png) · [recon run](https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool/blob/main/screenshots/recon.png) · [sample report](https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool/tree/main/reports)

</details>

<a href="https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool"><img src="https://img.shields.io/badge/REPOSITORY-OPEN%20RECON%20TOOL-22D3EE?style=flat-square&labelColor=0D1117&logo=github&logoColor=white" height="28" alt="Open the RECON TOOL repository"></a>

</td></tr></table>

<table width="100%"><tr><td>

<sub><code>FILE 03</code> &nbsp; <b>NETWORK DEFENSE</b> &nbsp; <code>STATUS: IN DEVELOPMENT</code></sub>

### [Mini IDS ↗](https://github.com/Ujas-Gohil-Cyber-Security/mini-ids)

My study of how intrusion detection rules work, built as a multi-threaded pipeline that passes captured packets to a detection engine and dashboard.

- Port scan rule: 10+ destination ports from one source in 30 seconds
- Ping sweep rule: 15+ echo requests from one source in 30 seconds
- Rich terminal dashboard, with alerts logged as JSON and text

<sub><b>STACK</b> &nbsp; Python · Scapy · Rich · <code>threading</code> · <code>queue</code></sub>

<details>
<summary><code>03 // TRACE THE DETECTION PIPELINE</code></summary>
<br>

```mermaid
flowchart TD
    A[Capture thread] --> B[Packet queue]
    B --> C[Detection thread]
    C --> D[Alert queue]
    D --> E[Dashboard and alert logs]
```

**Open work:** live capture currently stops after one second and needs a continuous loop. Traffic spike detection is written but not yet wired in.

</details>

<a href="https://github.com/Ujas-Gohil-Cyber-Security/mini-ids"><img src="https://img.shields.io/badge/REPOSITORY-OPEN%20MINI%20IDS-22D3EE?style=flat-square&labelColor=0D1117&logo=github&logoColor=white" height="28" alt="Open the MINI IDS repository"></a>

</td></tr></table>

<table width="100%"><tr><td>

<sub><code>FILE 04</code> &nbsp; <b>TRAFFIC INTELLIGENCE</b> &nbsp; <code>STATUS: BUILT</code></sub>

### [Advanced Packet Sniffer ↗](https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer)

Shows what is moving across a network interface, packet by packet, so that protocols, endpoints and connection attempts can be read in the terminal.

- Labels TCP, UDP, ICMP, DNS and port 80 traffic
- Shows addresses, ports, length and TCP flags, and marks SYN packets
- Writes a packet log and prints protocol counts on exit

<sub><b>STACK</b> &nbsp; Python · Scapy · Colorama</sub>

<details>
<summary><code>04 // VIEW CAPTURE OUTPUT</code></summary>
<br>

<a href="https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer/blob/main/screenshots/code-output.png"><img src="https://raw.githubusercontent.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer/main/screenshots/code-output.png" width="100%" alt="Packet sniffer terminal output showing captured packets with source, destination and length"></a>

**Noise filtering:** loopback traffic, TCP port 443 and ports 1900, 5353 and 5355 are skipped.

</details>

<a href="https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer"><img src="https://img.shields.io/badge/REPOSITORY-OPEN%20PACKET%20SNIFFER-22D3EE?style=flat-square&labelColor=0D1117&logo=github&logoColor=white" height="28" alt="Open the PACKET SNIFFER repository"></a>

</td></tr></table>

<table width="100%"><tr><td>

<sub><code>FILE 05</code> &nbsp; <b>WEB SECURITY</b> &nbsp; <code>STATUS: EARLY PROTOTYPE</code></sub>

### [Advanced Web Security Scanner ↗](https://github.com/Ujas-Gohil-Cyber-Security/advanced-web-security-scanner)

A small crawler that makes a first pass over a website for common weaknesses, then records what it found so that each lead can be checked by hand.

- Reflected XSS and error-based SQL injection probes
- Checks for CSP, HSTS and X-Frame-Options
- Follows a few links under the target URL and writes a JSON report

<sub><b>STACK</b> &nbsp; Python · Requests · Beautiful Soup</sub>

<details>
<summary><code>05 // READ THE LIMITS</code></summary>
<br>

Probes use fixed query parameters (<code>q</code> and <code>id</code>) and simple text matching, so false positives and misses are expected. Treat each result as a lead to verify by hand.

</details>

<a href="https://github.com/Ujas-Gohil-Cyber-Security/advanced-web-security-scanner"><img src="https://img.shields.io/badge/REPOSITORY-OPEN%20WEB%20SCANNER-22D3EE?style=flat-square&labelColor=0D1117&logo=github&logoColor=white" height="28" alt="Open the WEB SCANNER repository"></a>

</td></tr></table>

> **Rules of engagement:** run these tools only against systems you own or have written permission to test.

<p align="right"><a href="#top">Back to navigation</a></p>

<a name="ai-security"></a>

## `03` AI security intelligence

**The question behind AgentGuard:** when software can act on its own, who checks the action before it happens?

| Idea | Implemented today | Not there yet |
|---|---|---|
| **Mediation** | Requests sent to the proxy get a verdict and an audit entry | Authenticating the calling agent |
| **Least agency** | Three tool types have policy rules | Deny by default for unknown tools |
| **Prompt injection** | Match on two known phrases | Broader detection |
| **Human oversight** | RED requests wait for approve or reject | Hardened reviewer accounts |
| **Execution** | Simulated tool responses | Real tool connectors |

<p align="right"><a href="#top">Back to navigation</a></p>

## Cybersecurity domain map

| Domain | Evidence in code |
|---|---|
| **AI security** | AgentGuard V3 |
| **Defensive security** | Mini IDS, AgentGuard V3 |
| **Network security** | Packet Sniffer, Mini IDS, Recon Tool |
| **Web application security** | Web Security Scanner, Recon Tool |
| **Reconnaissance and testing** | Recon Tool, Web Security Scanner |

<a name="tech-stack"></a>

## `04` Technical arsenal

Used in the projects above. This is what I have built with, not a claim of mastery. Each badge opens its documentation.

**Programming**<br>
<a href="https://docs.python.org/3/"><img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python documentation"></a>

**Cybersecurity references**<br>
<a href="https://attack.mitre.org/"><img src="https://img.shields.io/badge/MITRE%20ATT%26CK-B45309?style=flat-square" alt="MITRE ATT&CK documentation"></a> <a href="https://genai.owasp.org/llm-top-10/"><img src="https://img.shields.io/badge/OWASP%20LLM%20Top%2010-B45309?style=flat-square&logo=owasp&logoColor=white" alt="OWASP LLM Top 10 documentation"></a>

**Networking**<br>
<a href="https://scapy.readthedocs.io/"><img src="https://img.shields.io/badge/Scapy-0E7490?style=flat-square" alt="Scapy documentation"></a> <a href="https://docs.python.org/3/library/socket.html"><img src="https://img.shields.io/badge/socket-0E7490?style=flat-square" alt="socket documentation"></a> <a href="https://docs.python.org/3/library/ssl.html"><img src="https://img.shields.io/badge/ssl-0E7490?style=flat-square" alt="ssl documentation"></a> <a href="https://dnspython.readthedocs.io/"><img src="https://img.shields.io/badge/dnspython-0E7490?style=flat-square" alt="dnspython documentation"></a>

**Defensive security**<br>
Threshold-based detection · policy enforcement · audit logging · human review

**Development**<br>
<a href="https://fastapi.tiangolo.com/"><img src="https://img.shields.io/badge/FastAPI-047857?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI documentation"></a> <a href="https://docs.pydantic.dev/"><img src="https://img.shields.io/badge/Pydantic-047857?style=flat-square&logo=pydantic&logoColor=white" alt="Pydantic documentation"></a> <a href="https://docs.sqlalchemy.org/"><img src="https://img.shields.io/badge/SQLAlchemy-047857?style=flat-square&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy documentation"></a> <a href="https://www.sqlite.org/docs.html"><img src="https://img.shields.io/badge/SQLite-047857?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite documentation"></a> <a href="https://docs.streamlit.io/"><img src="https://img.shields.io/badge/Streamlit-047857?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit documentation"></a> <a href="https://docs.docker.com/"><img src="https://img.shields.io/badge/Docker-047857?style=flat-square&logo=docker&logoColor=white" alt="Docker documentation"></a> <a href="https://git-scm.com/doc"><img src="https://img.shields.io/badge/Git-047857?style=flat-square&logo=git&logoColor=white" alt="Git documentation"></a>

**Automation and web tooling**<br>
<a href="https://requests.readthedocs.io/"><img src="https://img.shields.io/badge/Requests-4B5563?style=flat-square" alt="Requests documentation"></a> <a href="https://www.crummy.com/software/BeautifulSoup/bs4/doc/"><img src="https://img.shields.io/badge/Beautiful%20Soup-4B5563?style=flat-square" alt="Beautiful Soup documentation"></a> <a href="https://www.python-httpx.org/"><img src="https://img.shields.io/badge/HTTPX-4B5563?style=flat-square" alt="HTTPX documentation"></a> <a href="https://docs.python.org/3/library/asyncio.html"><img src="https://img.shields.io/badge/asyncio-4B5563?style=flat-square" alt="asyncio documentation"></a> <a href="https://rich.readthedocs.io/"><img src="https://img.shields.io/badge/Rich-4B5563?style=flat-square" alt="Rich documentation"></a>

## Engineering principles

| Principle | In practice |
|---|---|
| **Verify before trusting** | A tool that says "safe" has to earn it |
| **Understand before automating** | Learn the protocol, then script it |
| **Test assumptions** | Run it, break it, read what happened |
| **Document the limits** | Say what a tool cannot do |

## Current operations

| State | Work |
|---|---|
| ■ **BUILT** | Agent action gating, domain recon, packet display, web probes |
| ◧ **IN DEVELOPMENT** | Mini IDS continuous capture |
| ◇ **EXPLORING** | AI agent security, network defense |
| ○ **FUTURE** | Agent authentication, automated tests, PCAP export, subdomain enumeration |

<p align="right"><a href="#top">Back to navigation</a></p>

<a name="research-log"></a>

## `05` Research and development log

First published to GitHub, newest first.

| 2026 | Entry | Question explored |
|---|---|---|
| **30 Jun** | [AgentGuard V3](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3/commits/main) | Can an agent's action be checked first? |
| **18 May** | [Mini IDS](https://github.com/Ujas-Gohil-Cyber-Security/mini-ids/commits/main) | What does a scan look like to a defender? |
| **11 May** | [Recon Tool](https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool/commits/main) | What does a domain reveal? |
| **10 May** | [Packet Sniffer](https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer/commits/main) | What is on the wire? |
| **05 May** | [Web Scanner](https://github.com/Ujas-Gohil-Cyber-Security/advanced-web-security-scanner/commits/main) | Which web flaws can a script spot? |

<a name="github-intel"></a>

## `06` GitHub intelligence

Live last-commit dates. Select one to open that repository's history.

| Repository | Latest activity |
|---|---|
| AgentGuard V3 | <a href="https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3/commits/main"><img src="https://img.shields.io/github/last-commit/Ujas-Gohil-Cyber-Security/AgentGuard-V3?style=flat-square&labelColor=0D1117&color=22D3EE&label=last%20commit" alt="AgentGuard V3 commit history"></a> |
| Mini IDS | <a href="https://github.com/Ujas-Gohil-Cyber-Security/mini-ids/commits/main"><img src="https://img.shields.io/github/last-commit/Ujas-Gohil-Cyber-Security/mini-ids?style=flat-square&labelColor=0D1117&color=22D3EE&label=last%20commit" alt="Mini IDS commit history"></a> |
| Recon Tool | <a href="https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool/commits/main"><img src="https://img.shields.io/github/last-commit/Ujas-Gohil-Cyber-Security/advanced-recon-tool?style=flat-square&labelColor=0D1117&color=22D3EE&label=last%20commit" alt="Recon Tool commit history"></a> |
| Packet Sniffer | <a href="https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer/commits/main"><img src="https://img.shields.io/github/last-commit/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer?style=flat-square&labelColor=0D1117&color=22D3EE&label=last%20commit" alt="Packet Sniffer commit history"></a> |
| Web Scanner | <a href="https://github.com/Ujas-Gohil-Cyber-Security/advanced-web-security-scanner/commits/main"><img src="https://img.shields.io/github/last-commit/Ujas-Gohil-Cyber-Security/advanced-web-security-scanner?style=flat-square&labelColor=0D1117&color=22D3EE&label=last%20commit" alt="Web Scanner commit history"></a> |

[View all repositories](https://github.com/Ujas-Gohil-Cyber-Security?tab=repositories) · [View contribution calendar](https://github.com/Ujas-Gohil-Cyber-Security)

<p align="right"><a href="#top">Back to navigation</a></p>

<a name="connect"></a>

## `07` Secure connection

<div align="center">

Interested in network defense, security tooling or AI agent safety? Let's compare notes.

<a href="https://ujas-gohil-cyber-security.me"><img src="https://img.shields.io/badge/WEBSITE-OPEN%20PORTFOLIO-00E599?style=for-the-badge&labelColor=0D1117&logo=googlechrome&logoColor=white" alt="Open portfolio website"></a>
<a href="https://github.com/Ujas-Gohil-Cyber-Security?tab=repositories"><img src="https://img.shields.io/badge/GITHUB-BROWSE%20CODE-22D3EE?style=for-the-badge&labelColor=0D1117&logo=github&logoColor=white" alt="Browse GitHub repositories"></a>
<a href="https://www.linkedin.com/in/ujasgohil-cybersecurity/"><img src="https://img.shields.io/badge/LINKEDIN-CONNECT-FFB000?style=for-the-badge&labelColor=0D1117" alt="Connect on LinkedIn"></a>

---

<code>GHOST PROTOCOL</code> &nbsp; <b>Think like an attacker. Build like a defender.</b>

<a href="#top">Back to navigation</a>

</div>
