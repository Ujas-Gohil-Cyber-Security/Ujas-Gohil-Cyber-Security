<div align="center">
  <img src="./assets/ghost-protocol-banner.svg" alt="GHOST PROTOCOL — Ujas Gohil, Cybersecurity Student specializing in Python Security Development, Network Security, and AI Security. Tagline: Think Like an Attacker. Build Like a Defender." width="100%" />
</div>

<p align="center">
  <a href="https://ujas-gohil-cyber-security.me">
    <img src="https://img.shields.io/badge/WEBSITE-ujas--gohil--cyber--security.me-0B0F14?style=flat-square&labelColor=00E599&color=111822" alt="Personal Website" />
  </a>
  &nbsp;
  <a href="https://github.com/Ujas-Gohil-Cyber-Security">
    <img src="https://img.shields.io/badge/GITHUB-Ujas--Gohil--Cyber--Security-0B0F14?style=flat-square&labelColor=38BDF8&color=111822" alt="GitHub Profile" />
  </a>
  &nbsp;
  <a href="https://www.linkedin.com/in/ujasgohil-cybersecurity/">
    <img src="https://img.shields.io/badge/LINKEDIN-ujasgohil--cybersecurity-0B0F14?style=flat-square&labelColor=94A3B8&color=111822" alt="LinkedIn Profile" />
  </a>
</p>

<br />

## `02` // OPERATOR PROFILE

I am **Ujas Gohil**, a cybersecurity student and Python developer based in Ahmedabad, India. I learn security by building from first principles—writing packet sniffers, intrusion detectors, reconnaissance utilities, web auditors, and zero-trust guardrails to understand how systems fail and how defenses hold up under real conditions.

My work sits at the intersection of **network defense, offensive reconnaissance, Python security automation, and emerging AI agent security**. Every public repository here is a working record of concepts tested in code rather than left on paper.

| Dimension | Profile |
| :--- | :--- |
| **Role** | Cybersecurity Student & Python Security Developer |
| **Primary Stack** | Python · Linux · TCP/IP Networking |
| **Core Interests** | Network Security · Web Application Auditing · AI Agent Governance |
| **Background** | Diploma in IT (2024–Present) · Python Development & Ethical Hacking Internships (2025) |
| **Portfolio** | [ujas-gohil-cyber-security.me](https://ujas-gohil-cyber-security.me) |

<div align="center">
  <img src="./assets/ghost-protocol-divider.svg" alt="" width="100%" />
</div>

## `03` // SECURITY PROJECT ARCHIVES

A curated archive of my primary public security tools, organized by technical domain.

### Flagship // AI Security & Agent Governance

> ### [AgentGuard V3](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3)
> **Zero-Trust Enforcement Architecture for Autonomous AI Agents**
>
> Autonomous AI agents introduce an execution-layer attack surface where unintended tool calls or unsafe actions can bypass conventional security checks. **AgentGuard V3** explores a zero-trust mediation layer between an agent's intent and real-world execution—evaluating action risk, enforcing explicit security policies, and routing sensitive operations through human-in-the-loop approval workflows.
>
> | Architectural Pillar | Implemented Scope |
> | :--- | :--- |
> | **Core Capabilities** | Risk evaluation engine · Policy enforcement gate · Human-in-the-loop (HITL) approval workflows |
> | **System Surface** | Enforcement backend · Monitoring & approval dashboard · Interactive policy simulator |
> | **Security Model** | Zero-trust verification · Risk-based authorization · Least-privilege action boundaries |
> | **Repository** | [github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3) |

---

### Core Security Tooling by Domain

| Domain | Project | Technical Summary & Verified Capabilities | Stack / Focus |
| :--- | :--- | :--- | :--- |
| **Network Defense & Monitoring** | [**Mini IDS**](https://github.com/Ujas-Gohil-Cyber-Security/mini-ids)<br />`In Active Development` | Lightweight signature-based Intrusion Detection System built to inspect live traffic, match suspicious patterns against detection rules, raise real-time alerts, and surface events in a terminal dashboard. | `Python` `Scapy` `Networking` |
| **Network Defense & Monitoring** | [**CyberWatch**](https://github.com/Ujas-Gohil-Cyber-Security/cyberwatch) | Real-time TCP connection monitoring and network analysis utility designed to observe active socket state and track host-level connection activity. | `Python` `TCP/IP` `Network Analysis` |
| **Reconnaissance & Attack Surface** | [**Advanced Recon Tool**](https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool) | Automated website reconnaissance utility performing DNS analysis, SSL/TLS certificate inspection, HTTP security header auditing, and web technology fingerprinting. | `Python` `DNS` `SSL/TLS` `HTTP` |
| **Network Traffic Analysis** | [**Advanced Packet Sniffer**](https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer) | Real-time packet capture and protocol inspection tool for observing live network frames, dissecting transport/network layers, and monitoring traffic flows. | `Python` `Packet Capture` `Protocols` |
| **Web Application Security** | [**Advanced Web Security Scanner**](https://github.com/Ujas-Gohil-Cyber-Security/advanced-web-security-scanner) | Automated OWASP-oriented web auditing tool that crawls target pages, checks for missing security headers, flags reflected XSS entry points and insecure forms, and outputs readable reports. | `Python` `Requests` `BeautifulSoup` `OWASP` |

<div align="center">
  <img src="./assets/ghost-protocol-divider.svg" alt="" width="100%" />
</div>

## `04` // AI SECURITY INTELLIGENCE

As software shifts from deterministic scripts to autonomous AI agents capable of invoking tools, modifying state, and interacting with external systems, classical security engineering becomes even more critical—not obsolete.

<div align="center">
  <img src="./assets/agentguard-architecture.svg" alt="AgentGuard V3 Zero-Trust Execution Boundary: Autonomous Agent sends Proposed Action Request to Risk Evaluation, then Policy Gate, branching to Allow, Escalate for Human-in-the-Loop Dashboard Approval, or Deny. Supported by Backend Engine, Dashboard, and Simulator." width="100%" />
</div>

### Engineering Focus vs. Open Research

* **What Is Built (`AgentGuard V3`):** A deterministic enforcement architecture applying zero-trust principles—risk scoring, explicit policy rules, human-in-the-loop (HITL) escalation, a backend service, a dashboard, and a simulator—to govern autonomous agent actions before execution.
* **What I Do Not Claim:** `AgentGuard V3` is a security engineering and governance architecture project, not a custom foundation model, machine-learning detector, or production autonomous SOC.
* **Where My Research Is Heading:** Translating classical access control, auditability, and least-privilege patterns to agentic workflows—specifically modeling tool-call risk, preventing unintended privilege escalation, and designing low-friction human oversight.

<div align="center">
  <img src="./assets/ghost-protocol-divider.svg" alt="" width="100%" />
</div>

## `05` // SECURITY DOMAIN MAP

How my verified repositories connect across core cybersecurity domains:

```mermaid
flowchart LR
    CORE["Python Security Engineering<br/>& Linux Fundamentals"]

    CORE --> AI["AI Security &<br/>Agent Governance"]
    CORE --> DEF["Network Defense &<br/>Monitoring"]
    CORE --> TRAF["Network Traffic<br/>Analysis"]
    CORE --> REC["Reconnaissance &<br/>Attack Surface"]
    CORE --> WEB["Web Application<br/>Security"]

    AI --> P1["AgentGuard-V3<br/>Zero-Trust · HITL · Policy Gate"]
    DEF --> P2["mini-ids<br/>Scapy · Rules · Alerts"]
    DEF --> P3["cyberwatch<br/>Real-Time TCP Monitoring"]
    TRAF --> P4["advanced-packet-sniffer<br/>Capture · Protocol Analysis"]
    REC --> P5["advanced-recon-tool<br/>DNS · SSL · Headers · Tech"]
    WEB --> P6["advanced-web-security-scanner<br/>Crawling · XSS · OWASP Reports"]

    style CORE fill:#0B0F14,stroke:#00E599,stroke-width:2px,color:#F8FAFC
    style AI fill:#111822,stroke:#00E599,stroke-width:1.5px,color:#E2E8F0
    style DEF fill:#111822,stroke:#38BDF8,stroke-width:1.5px,color:#E2E8F0
    style TRAF fill:#111822,stroke:#38BDF8,stroke-width:1.5px,color:#E2E8F0
    style REC fill:#111822,stroke:#F59E0B,stroke-width:1.5px,color:#E2E8F0
    style WEB fill:#111822,stroke:#F59E0B,stroke-width:1.5px,color:#E2E8F0
    style P1 fill:#0B1A17,stroke:#00E599,stroke-width:1px,color:#F8FAFC
    style P2 fill:#0F172A,stroke:#334155,stroke-width:1px,color:#CBD5E1
    style P3 fill:#0F172A,stroke:#334155,stroke-width:1px,color:#CBD5E1
    style P4 fill:#0F172A,stroke:#334155,stroke-width:1px,color:#CBD5E1
    style P5 fill:#0F172A,stroke:#334155,stroke-width:1px,color:#CBD5E1
    style P6 fill:#0F172A,stroke:#334155,stroke-width:1px,color:#CBD5E1
