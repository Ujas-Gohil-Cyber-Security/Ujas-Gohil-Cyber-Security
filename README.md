<p align="center">
  <strong>GHOST PROTOCOL</strong><br />
  <sub>CYBER INTELLIGENCE INTERFACE&nbsp; // &nbsp;UJAS GOHIL</sub>
</p>

<h1 align="center">UJAS GOHIL</h1>

<p align="center">
  <strong>Cybersecurity Student&nbsp; · &nbsp;Python Security Development&nbsp; · &nbsp;Network Security&nbsp; · &nbsp;AI Security</strong>
</p>

<p align="center">
  <em>THINK LIKE AN ATTACKER. BUILD LIKE A DEFENDER.</em>
</p>

<p align="center">
  <a href="https://ujas-gohil-cyber-security.me/">
    <img alt="Open portfolio website" src="https://img.shields.io/badge/PORTFOLIO-OPEN-16A36A?style=for-the-badge&logo=googlechrome&logoColor=white" />
  </a>
  <a href="https://github.com/Ujas-Gohil-Cyber-Security">
    <img alt="Open GitHub profile" src="https://img.shields.io/badge/GITHUB-REPOSITORIES-161B22?style=for-the-badge&logo=github&logoColor=white" />
  </a>
  <a href="https://www.linkedin.com/in/ujasgohil-cybersecurity/">
    <img alt="Connect on LinkedIn" src="https://img.shields.io/badge/LINKEDIN-CONNECT-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
</p>

<p align="center">
  <sub>INDEPENDENT BUILDS&nbsp; · &nbsp;PRACTICAL SECURITY ENGINEERING&nbsp; · &nbsp;CONTINUOUS LEARNING</sub>
</p>

---

## Navigation // System Index

<p align="center">
  <a href="#01-ghost-protocol"><img alt="01 Identity" src="https://img.shields.io/badge/01-IDENTITY-123B32?style=for-the-badge" /></a>
  <a href="#02-operator-profile"><img alt="02 Profile" src="https://img.shields.io/badge/02-PROFILE-123B32?style=for-the-badge" /></a>
  <a href="#03-security-project-archive"><img alt="03 Projects" src="https://img.shields.io/badge/03-PROJECTS-123B32?style=for-the-badge" /></a>
  <a href="#04-ai-security-intelligence"><img alt="04 AI Security" src="https://img.shields.io/badge/04-AI_SECURITY-123B32?style=for-the-badge" /></a>
  <a href="#05-cybersecurity-domain-map"><img alt="05 Domains" src="https://img.shields.io/badge/05-DOMAINS-123B32?style=for-the-badge" /></a>
  <a href="#06-technical-arsenal"><img alt="06 Tech Stack" src="https://img.shields.io/badge/06-TECH_STACK-123B32?style=for-the-badge" /></a>
</p>
<p align="center">
  <a href="#07-engineering-principles"><img alt="07 Principles" src="https://img.shields.io/badge/07-PRINCIPLES-164E63?style=for-the-badge" /></a>
  <a href="#08-current-operations"><img alt="08 Operations" src="https://img.shields.io/badge/08-OPERATIONS-164E63?style=for-the-badge" /></a>
  <a href="#09-github-intelligence"><img alt="09 GitHub" src="https://img.shields.io/badge/09-GITHUB-164E63?style=for-the-badge" /></a>
  <a href="#10-research-and-development-log"><img alt="10 R and D" src="https://img.shields.io/badge/10-R%26D_LOG-164E63?style=for-the-badge" /></a>
  <a href="#11-secure-connection"><img alt="11 Connect" src="https://img.shields.io/badge/11-CONNECT-164E63?style=for-the-badge" /></a>
</p>

---

## 01 Ghost Protocol

> **GHOST PROTOCOL // BUILD. OBSERVE. VERIFY.**
>
> A personal engineering portfolio focused on practical cybersecurity tools, Python development, network visibility and safer AI-agent workflows.

I am **Ujas Gohil**, a cybersecurity-focused Information Technology student who learns by building, testing and documenting security-oriented software. My work so far centres on Python-based tools for network monitoring, reconnaissance, web security checks and AI-agent action governance.

The goal is not to claim expertise before earning it. It is to make the work visible, explain what each project actually does and keep improving the engineering behind it.

**Operating mindset:** understand the system, observe its behaviour, define the security boundary and make decisions that can be reviewed.

[Explore the project archive](#03-security-project-archive) · [View GitHub activity](https://github.com/Ujas-Gohil-Cyber-Security?tab=overview) · [Connect](#11-secure-connection)

---

## 02 Operator Profile

| FIELD | PROFILE |
|:--|:--|
| **Identity** | Cybersecurity Student & Python Developer |
| **Primary build language** | Python |
| **Security focus** | AI-agent security, network monitoring, reconnaissance and web security testing |
| **Build approach** | Hands-on tools, observable output, practical experiments and documentation |
| **Current direction** | Security engineering with an emphasis on defensive visibility and trustworthy automation |

I am especially interested in the point where software behaviour becomes a security decision: what an agent is allowed to do, what network activity should raise attention, what a web response reveals and how useful evidence can be collected without overstating a finding.

---

## 03 Security Project Archive

A selection of public repositories, ordered by the technical themes they demonstrate. Project descriptions below are based on the repositories' published READMEs, visible source files and dependency manifests; they describe documented functionality, not a claim of production certification.

### 01 // [AgentGuard V3](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3)

<p>
  <img alt="Flagship project" src="https://img.shields.io/badge/FLAGSHIP-AI_AGENT_SECURITY-0B8063?style=flat-square" />
  <img alt="Python project" src="https://img.shields.io/badge/BUILT_WITH-PYTHON-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="FastAPI" src="https://img.shields.io/badge/API-FASTAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img alt="Streamlit" src="https://img.shields.io/badge/INTERFACE-STREAMLIT-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />
</p>

A zero-trust enforcement layer designed to sit between autonomous AI agents and the systems they interact with. Agent actions are authenticated, assessed by a risk engine and evaluated against policy before the decision path allows, blocks or escalates an action for human review. The repository also includes a simulator for sending synthetic agent-tool requests through the API.

**Documented components:** JWT-based authentication, risk scoring, policy evaluation, decision handling, human-in-the-loop review, an incident queue and an agent simulator.

<details>
  <summary>OPEN PROJECT DOSSIER // ARCHITECTURE & IMPLEMENTATION</summary>

  **Request path**

  ```text
  Agent action
      ↓
  Authentication
      ↓
  Risk evaluation
      ↓
  Policy evaluation
      ↓
  Decision
      ├── Allow / continue
      ├── Block
      └── Escalate for human review
      ↓
  Incident / review record
  ```

  **Verified dependency manifest:** Python, FastAPI, Uvicorn, SQLAlchemy, Pydantic, python-jose, Passlib, HTTPX, Streamlit, pytest and pytest-asyncio. The repository contains an `agentguard.db` file; the project description also identifies SQLite and JWT authentication.

  **Why it matters:** it explores a security control point that becomes important when AI agents can invoke tools, APIs or other privileged actions. Instead of treating an agent's output as automatically trustworthy, the design introduces an explicit verification and decision layer.

  **Maturity note:** this is a learning and engineering project, not a certified compliance product or a claim of production readiness. Review the repository's own disclaimer before considering any deployment.

  **Inspect implementation:** [FastAPI application entry point](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3/blob/main/backend/main.py) · [Agent simulator](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3/blob/main/simulator/agent_sim.py)

  <p>
    <a href="https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3">
      <img alt="Open AgentGuard V3 repository" src="https://img.shields.io/badge/OPEN_REPOSITORY-AGENTGUARD_V3-161B22?style=for-the-badge&logo=github&logoColor=white" />
    </a>
    <a href="https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3/blob/main/README.md">
      <img alt="Read AgentGuard documentation" src="https://img.shields.io/badge/READ-PROJECT_DOCS-0B8063?style=for-the-badge" />
    </a>
  </p>
</details>

---

### 02 // [Mini IDS](https://github.com/Ujas-Gohil-Cyber-Security/mini-ids)

<p>
  <img alt="Network defense" src="https://img.shields.io/badge/DOMAIN-NETWORK_DEFENSE-164E63?style=flat-square" />
  <img alt="Python" src="https://img.shields.io/badge/PYTHON-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="Scapy" src="https://img.shields.io/badge/PACKET_ENGINE-SCAPY-2E8B57?style=flat-square" />
  <img alt="Rich" src="https://img.shields.io/badge/TERMINAL_UI-RICH-444444?style=flat-square" />
</p>

A Python-based, real-time network intrusion detection project that monitors packets and looks for suspicious behaviour such as port scans and ICMP ping sweeps. It presents activity through a Rich terminal interface and documents alert logging and configurable detection rules.

**Documented components:** live packet capture, port-scan detection, ping-sweep detection, protocol statistics, suspicious-activity alerts, JSON/TXT logging, threading and attack-simulation support.

<details>
  <summary>OPEN PROJECT DOSSIER // DETECTION & TOOLING</summary>

  **Verified technologies:** Python, Scapy, Rich, threading, queues, JSON and TCP/IP networking.

  **What it demonstrates:** packet-driven monitoring, basic network behaviour detection and the presentation of security events in a terminal workflow.

  **Inspect implementation:** [Mini IDS entry point](https://github.com/Ujas-Gohil-Cyber-Security/mini-ids/blob/main/mini-ids/main.py)

  <p>
    <a href="https://github.com/Ujas-Gohil-Cyber-Security/mini-ids">
      <img alt="Open Mini IDS repository" src="https://img.shields.io/badge/OPEN_REPOSITORY-MINI_IDS-161B22?style=for-the-badge&logo=github&logoColor=white" />
    </a>
    <a href="https://github.com/Ujas-Gohil-Cyber-Security/mini-ids/blob/main/README.md">
      <img alt="Read Mini IDS documentation" src="https://img.shields.io/badge/READ-PROJECT_DOCS-164E63?style=for-the-badge" />
    </a>
  </p>
</details>

---

### 03 // [Advanced Recon Tool](https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool)

<p>
  <img alt="Reconnaissance" src="https://img.shields.io/badge/DOMAIN-RECONNAISSANCE-8A5A16?style=flat-square" />
  <img alt="Python" src="https://img.shields.io/badge/PYTHON-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="DNS and TLS" src="https://img.shields.io/badge/FOCUS-DNS_%2B_TLS-164E63?style=flat-square" />
  <img alt="Rich" src="https://img.shields.io/badge/OUTPUT-RICH_CLI-444444?style=flat-square" />
</p>

A Python reconnaissance and technology-fingerprinting tool for collecting basic information about a target's web-facing infrastructure. Its documented workflow covers DNS records, IP resolution, HTTP security headers, TLS certificate details, WHOIS information, technology identification, port scanning and report generation.

**Documented outputs:** JSON and TXT reports, presented through a Rich terminal interface.

<details>
  <summary>OPEN PROJECT DOSSIER // RECON WORKFLOW & STACK</summary>

  **Workflow**

  ```text
  Target input → IP resolution → HTTP header review
       → TLS inspection → DNS / WHOIS lookup
       → Technology fingerprinting → Port scan → Report
  ```

  **Verified technologies:** Python 3, Rich, Requests, dnspython, python-whois, socket and ssl.

  **Inspect implementation:** [Recon tool entry point](https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool/blob/main/main.py)

  <p>
    <a href="https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool">
      <img alt="Open Advanced Recon Tool repository" src="https://img.shields.io/badge/OPEN_REPOSITORY-ADVANCED_RECON-161B22?style=for-the-badge&logo=github&logoColor=white" />
    </a>
    <a href="https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool/blob/main/README.md">
      <img alt="Read Advanced Recon Tool documentation" src="https://img.shields.io/badge/READ-PROJECT_DOCS-8A5A16?style=for-the-badge" />
    </a>
  </p>
</details>

---

### 04 // [Advanced Packet Sniffer](https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer)

<p>
  <img alt="Traffic analysis" src="https://img.shields.io/badge/DOMAIN-TRAFFIC_ANALYSIS-164E63?style=flat-square" />
  <img alt="Python" src="https://img.shields.io/badge/PYTHON-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="Scapy" src="https://img.shields.io/badge/CAPTURE-SCAPY-2E8B57?style=flat-square" />
  <img alt="Colorama" src="https://img.shields.io/badge/OUTPUT-COLORAMA-444444?style=flat-square" />
</p>

A live packet-inspection tool built with Python and Scapy. It monitors TCP, UDP, ICMP, DNS and HTTP traffic, then displays packet metadata such as source and destination addresses, ports, packet length and TCP flags.

**Documented components:** real-time capture, protocol detection, packet statistics, terminal output, packet logging and noise filtering.

<details>
  <summary>OPEN PROJECT DOSSIER // PACKET VISIBILITY</summary>

  **Verified technologies:** Python, Scapy and Colorama.

  **What it demonstrates:** packet capture and protocol-level inspection as a foundation for understanding network traffic and security telemetry.

  **Inspect implementation:** [Packet capture and processing](https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer/blob/main/sniffer.py) · [Protocol colour mapping](https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer/blob/main/utils.py)

  <p>
    <a href="https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer">
      <img alt="Open Advanced Packet Sniffer repository" src="https://img.shields.io/badge/OPEN_REPOSITORY-PACKET_SNIFFER-161B22?style=for-the-badge&logo=github&logoColor=white" />
    </a>
    <a href="https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer/blob/main/README.md">
      <img alt="Read Advanced Packet Sniffer documentation" src="https://img.shields.io/badge/READ-PROJECT_DOCS-164E63?style=for-the-badge" />
    </a>
  </p>
</details>

---

### 05 // [Advanced Web Security Scanner](https://github.com/Ujas-Gohil-Cyber-Security/advanced-web-security-scanner)

<p>
  <img alt="Web security" src="https://img.shields.io/badge/DOMAIN-WEB_SECURITY-8A5A16?style=flat-square" />
  <img alt="Python" src="https://img.shields.io/badge/PYTHON-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="Requests" src="https://img.shields.io/badge/HTTP-REQUESTS-444444?style=flat-square" />
  <img alt="BeautifulSoup" src="https://img.shields.io/badge/PARSING-BEAUTIFULSOUP-2E8B57?style=flat-square" />
</p>

A Python-based web assessment tool that performs basic checks for possible XSS and SQL injection patterns, reviews selected HTTP security headers and crawls internal links to a limited depth. Scan results are presented in the terminal and written to a JSON report.

**Important distinction:** these are basic pattern-based checks; a scanner finding is not, by itself, proof that a vulnerability is exploitable.

<details>
  <summary>OPEN PROJECT DOSSIER // WEB CHECKS & STACK</summary>

  **Verified technologies:** Python, Requests and BeautifulSoup.

  **Documented scope:** potential XSS / SQLi pattern checks, security-header review, limited internal-link crawling and JSON reporting.

  **Inspect implementation:** [Web scanner entry point](https://github.com/Ujas-Gohil-Cyber-Security/advanced-web-security-scanner/blob/main/web_scanner.py)

  <p>
    <a href="https://github.com/Ujas-Gohil-Cyber-Security/advanced-web-security-scanner">
      <img alt="Open Advanced Web Security Scanner repository" src="https://img.shields.io/badge/OPEN_REPOSITORY-WEB_SCANNER-161B22?style=for-the-badge&logo=github&logoColor=white" />
    </a>
    <a href="https://github.com/Ujas-Gohil-Cyber-Security/advanced-web-security-scanner/blob/main/README.md">
      <img alt="Read Web Security Scanner documentation" src="https://img.shields.io/badge/READ-PROJECT_DOCS-8A5A16?style=for-the-badge" />
    </a>
  </p>
</details>

---

### 06 // [CyberWatch](https://github.com/Ujas-Gohil-Cyber-Security/cyberwatch)

<p>
  <img alt="Network visibility" src="https://img.shields.io/badge/DOMAIN-NETWORK_VISIBILITY-164E63?style=flat-square" />
  <img alt="Python" src="https://img.shields.io/badge/PYTHON-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="psutil" src="https://img.shields.io/badge/SYSTEM-PSUTIL-444444?style=flat-square" />
  <img alt="Rich" src="https://img.shields.io/badge/TERMINAL_UI-RICH-444444?style=flat-square" />
</p>

A real-time TCP connection monitor that connects network activity with local process information. The README documents process-name detection, listening-port visibility, external IP visibility, suspicious-port warnings and a live terminal dashboard.

<details>
  <summary>OPEN PROJECT DOSSIER // CONNECTION MONITORING</summary>

  **Verified technologies:** Python, psutil and Rich.

  **What it demonstrates:** a practical view of active TCP connections, the processes associated with them and selected network indicators.

  **Inspect implementation:** [Connection-monitoring entry point](https://github.com/Ujas-Gohil-Cyber-Security/cyberwatch/blob/main/main.py)

  <p>
    <a href="https://github.com/Ujas-Gohil-Cyber-Security/cyberwatch">
      <img alt="Open CyberWatch repository" src="https://img.shields.io/badge/OPEN_REPOSITORY-CYBERWATCH-161B22?style=for-the-badge&logo=github&logoColor=white" />
    </a>
    <a href="https://github.com/Ujas-Gohil-Cyber-Security/cyberwatch/blob/main/README.md">
      <img alt="Read CyberWatch documentation" src="https://img.shields.io/badge/READ-PROJECT_DOCS-164E63?style=for-the-badge" />
    </a>
  </p>
</details>

---

<details>
  <summary>07 // ADDITIONAL BUILD — Password Strength Checker</summary>

  ### [Password Strength Checker](https://github.com/Ujas-Gohil-Cyber-Security/password-strength-checker)

  A small Python CLI that classifies passwords as Weak, Medium or Strong using documented checks for length, uppercase and lowercase letters, digits and special characters. It provides suggestions for improving weak passwords.

  **Verified technologies:** Python and the `re` module.

  **Inspect implementation:** [Password scoring function](https://github.com/Ujas-Gohil-Cyber-Security/password-strength-checker/blob/main/password_checker.py)

  **Scope note:** an educational password-strength exercise, not a password-auditing or breach-checking service.

  [Open repository](https://github.com/Ujas-Gohil-Cyber-Security/password-strength-checker) · [Read project documentation](https://github.com/Ujas-Gohil-Cyber-Security/password-strength-checker/blob/main/README.md)
</details>

<p align="right"><a href="#01-ghost-protocol">↑ BACK TO TOP</a></p>

---

## 04 AI Security Intelligence

### AgentGuard V3 // The agent action control point

AI agents can interact with tools, APIs and systems. That creates a security question beyond the quality of a model's answer: **what should happen when an agent attempts an action?**

AgentGuard V3 explores that question through an enforcement workflow:

| CONTROL LAYER | ROLE |
|:--|:--|
| **Authentication** | Identifies and authenticates incoming agent requests |
| **Risk Engine** | Assigns a risk assessment to an attempted action |
| **Policy Engine** | Evaluates the action against defined policy rules |
| **Decision Engine** | Combines risk and policy outcomes into a decision |
| **Human Review** | Provides a review path for actions that should not be auto-approved |
| **Incident Queue** | Records flagged actions and review decisions |
| **Agent Simulator** | Generates synthetic tool-call scenarios for exercising the workflow |

The interesting engineering idea is the separation of **agent intent** from **permission to execute**. A model proposing an action should not automatically grant itself authority to perform it.

[Inspect AgentGuard V3](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3) · [Return to project dossier](#01-agentguard-v3)

---

## 05 Cybersecurity Domain Map

| DOMAIN | CURRENT PROJECT EVIDENCE |
|:--|:--|
| **AI Agent Security** | [AgentGuard V3](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3) — risk-based action review and policy enforcement |
| **Network Detection & Monitoring** | [Mini IDS](https://github.com/Ujas-Gohil-Cyber-Security/mini-ids) and [CyberWatch](https://github.com/Ujas-Gohil-Cyber-Security/cyberwatch) |
| **Packet Analysis** | [Advanced Packet Sniffer](https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer) — live packet and protocol inspection |
| **Reconnaissance** | [Advanced Recon Tool](https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool) — DNS, TLS, WHOIS, headers and technology discovery |
| **Web Application Security** | [Advanced Web Security Scanner](https://github.com/Ujas-Gohil-Cyber-Security/advanced-web-security-scanner) — basic XSS / SQLi pattern checks and header review |
| **Password Security Fundamentals** | [Password Strength Checker](https://github.com/Ujas-Gohil-Cyber-Security/password-strength-checker) — password composition feedback |

These are the areas represented in the public projects above. They should be read as hands-on learning and build areas, not as a claim of specialist or professional-level expertise.

---

## 06 Technical Arsenal

The badges below link to official documentation or project homepages. They represent technologies documented in the public repositories and their dependency lists.

### Programming

<a href="https://docs.python.org/3/">
  <img alt="Python documentation" src="https://img.shields.io/badge/PYTHON-3776AB?style=for-the-badge&logo=python&logoColor=white" />
</a>

### APIs, Data & AI Application Layer

<a href="https://fastapi.tiangolo.com/"><img alt="FastAPI documentation" src="https://img.shields.io/badge/FASTAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" /></a>
<a href="https://docs.streamlit.io/"><img alt="Streamlit documentation" src="https://img.shields.io/badge/STREAMLIT-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" /></a>
<a href="https://www.sqlalchemy.org/"><img alt="SQLAlchemy documentation" src="https://img.shields.io/badge/SQLALCHEMY-D71F00?style=for-the-badge" /></a>
<a href="https://docs.pydantic.dev/"><img alt="Pydantic documentation" src="https://img.shields.io/badge/PYDANTIC-E92063?style=for-the-badge" /></a>
<a href="https://www.sqlite.org/docs.html"><img alt="SQLite documentation" src="https://img.shields.io/badge/SQLITE-003B57?style=for-the-badge&logo=sqlite&logoColor=white" /></a>

### Network & Security Tooling

<a href="https://scapy.readthedocs.io/"><img alt="Scapy documentation" src="https://img.shields.io/badge/SCAPY-2E8B57?style=for-the-badge" /></a>
<a href="https://psutil.readthedocs.io/"><img alt="psutil documentation" src="https://img.shields.io/badge/PSUTIL-444444?style=for-the-badge" /></a>
<a href="https://docs.python.org/3/library/socket.html"><img alt="Python socket documentation" src="https://img.shields.io/badge/SOCKET-3776AB?style=for-the-badge&logo=python&logoColor=white" /></a>
<a href="https://docs.python.org/3/library/ssl.html"><img alt="Python SSL documentation" src="https://img.shields.io/badge/SSL_TLS-3776AB?style=for-the-badge&logo=python&logoColor=white" /></a>
<a href="https://dnspython.readthedocs.io/"><img alt="dnspython documentation" src="https://img.shields.io/badge/DNSPYTHON-164E63?style=for-the-badge" /></a>
<a href="https://pypi.org/project/python-whois/"><img alt="python-whois package" src="https://img.shields.io/badge/PYTHON_WHOIS-164E63?style=for-the-badge" /></a>

### HTTP, Parsing & Terminal Interfaces

<a href="https://requests.readthedocs.io/"><img alt="Requests documentation" src="https://img.shields.io/badge/REQUESTS-2CA5E0?style=for-the-badge" /></a>
<a href="https://www.crummy.com/software/BeautifulSoup/bs4/doc/"><img alt="BeautifulSoup documentation" src="https://img.shields.io/badge/BEAUTIFULSOUP-2E8B57?style=for-the-badge" /></a>
<a href="https://rich.readthedocs.io/"><img alt="Rich documentation" src="https://img.shields.io/badge/RICH-444444?style=for-the-badge" /></a>
<a href="https://pypi.org/project/colorama/"><img alt="Colorama package" src="https://img.shields.io/badge/COLORAMA-444444?style=for-the-badge" /></a>
<a href="https://www.python-httpx.org/"><img alt="HTTPX documentation" src="https://img.shields.io/badge/HTTPX-3776AB?style=for-the-badge" /></a>

---

## 07 Engineering Principles

| PRINCIPLE | HOW I APPLY IT |
|:--|:--|
| **Authorized scope** | Test only systems and networks I own or have explicit permission to assess. |
| **Verify before concluding** | Treat scanner output and suspicious indicators as evidence to investigate, not automatic proof. |
| **Policy before execution** | Make authority and decision boundaries explicit, especially for automated actions. |
| **Observable behaviour** | Prefer useful logs, reports and explainable decisions over hidden activity. |
| **Small, testable steps** | Build incrementally, exercise components and document limitations. |
| **Honest maturity labels** | Separate implemented functionality from proposed improvements and future ideas. |

---

## 08 Current Operations

**ACTIVE LEARNING THEMES**

- **Python security engineering** — structuring useful tools, handling inputs and producing actionable output.
- **Network visibility** — understanding packet flows, TCP connections, protocol behaviour and detection signals.
- **AI-agent security** — exploring authentication, risk scoring, policy gates and human review for agent actions.
- **Web security assessment** — reviewing HTTP behaviour, security headers and common vulnerability indicators.
- **Reconnaissance workflows** — learning how DNS, TLS, WHOIS and technology clues contribute to an attack-surface picture.

This section describes ongoing areas of study, not a promise that every planned enhancement is already implemented.

---

## 09 GitHub Intelligence

The most useful view of my work is the code and documentation in the repositories themselves. I keep this section intentionally independent of third-party statistics widgets so the profile remains readable even if an external analytics service is unavailable.

<p align="center">
  <a href="https://github.com/Ujas-Gohil-Cyber-Security?tab=repositories">
    <img alt="Browse public repositories" src="https://img.shields.io/badge/REPOSITORY_INDEX-BROWSE_ALL_PROJECTS-161B22?style=for-the-badge&logo=github&logoColor=white" />
  </a>
  <a href="https://github.com/Ujas-Gohil-Cyber-Security?tab=overview">
    <img alt="View profile and contributions" src="https://img.shields.io/badge/PROFILE_ACTIVITY-VIEW_OVERVIEW-0B8063?style=for-the-badge&logo=github&logoColor=white" />
  </a>
</p>

**Featured repository trail:** [AgentGuard V3](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3) · [Mini IDS](https://github.com/Ujas-Gohil-Cyber-Security/mini-ids) · [Advanced Recon Tool](https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool) · [Packet Sniffer](https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer) · [Web Security Scanner](https://github.com/Ujas-Gohil-Cyber-Security/advanced-web-security-scanner)

---

## 10 Research and Development Log

A project-based learning trail. Each entry points to a public implementation rather than claiming an unverified result or discovery.

<details>
  <summary>R&D 01 // GOVERNING AI AGENT ACTIONS</summary>

  **Reference build:** [AgentGuard V3](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3)

  **Focus:** authentication, action risk assessment, policy evaluation, decision paths, human review and synthetic agent requests.
</details>

<details>
  <summary>R&D 02 // OBSERVING NETWORK ACTIVITY</summary>

  **Reference builds:** [Mini IDS](https://github.com/Ujas-Gohil-Cyber-Security/mini-ids) · [CyberWatch](https://github.com/Ujas-Gohil-Cyber-Security/cyberwatch)

  **Focus:** packets, TCP connections, process-to-network context, scan indicators and terminal alert presentation.
</details>

<details>
  <summary>R&D 03 // MAPPING WEB-FACING INFRASTRUCTURE</summary>

  **Reference build:** [Advanced Recon Tool](https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool)

  **Focus:** DNS records, TLS metadata, HTTP security headers, WHOIS details, technology fingerprints and port visibility.
</details>

<details>
  <summary>R&D 04 // INSPECTING PACKETS & WEB INPUTS</summary>

  **Reference builds:** [Advanced Packet Sniffer](https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer) · [Advanced Web Security Scanner](https://github.com/Ujas-Gohil-Cyber-Security/advanced-web-security-scanner)

  **Focus:** protocol inspection, packet metadata, web response analysis, security headers and cautious interpretation of vulnerability indicators.
</details>

---

## 11 Secure Connection

<p align="center">
  <a href="https://ujas-gohil-cyber-security.me/">
    <img alt="Visit personal website" src="https://img.shields.io/badge/01-WEBSITE-16A36A?style=for-the-badge&logo=googlechrome&logoColor=white" />
  </a>
  <a href="https://github.com/Ujas-Gohil-Cyber-Security">
    <img alt="Visit GitHub profile" src="https://img.shields.io/badge/02-GITHUB-161B22?style=for-the-badge&logo=github&logoColor=white" />
  </a>
  <a href="https://www.linkedin.com/in/ujasgohil-cybersecurity/">
    <img alt="Connect on LinkedIn" src="https://img.shields.io/badge/03-LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
</p>

<p align="center">
  <strong>UJAS GOHIL</strong><br />
  <sub>GHOST PROTOCOL // THINK LIKE AN ATTACKER. BUILD LIKE A DEFENDER.</sub>
</p>

<p align="center">
  <a href="#01-ghost-protocol">RETURN TO TOP ↑</a>
</p>

---

<sub>Profile content is a snapshot of publicly documented projects and technologies. Project scope and maturity can change; consult each repository for the latest implementation details.</sub>
