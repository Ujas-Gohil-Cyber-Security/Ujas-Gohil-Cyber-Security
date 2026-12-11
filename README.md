<p align="center">
  <img src="assets/ghost-protocol-banner.svg" width="100%" alt="Ghost Protocol — Ujas Gohil, Security Engineering Dossier. Think like an attacker. Build like a defender." />
</p>

<p align="center">
  <a href="https://ujas-gohil-cyber-security.me">PORTFOLIO</a>
  &nbsp; / &nbsp;
  <a href="https://github.com/Ujas-Gohil-Cyber-Security">GITHUB</a>
  &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/ujasgohil-cybersecurity/">LINKEDIN</a>
</p>

# Ujas Gohil

<p align="center"><strong>CYBERSECURITY STUDENT · PYTHON SECURITY TOOLING · NETWORK &amp; AI SECURITY</strong></p>
<p align="center"><em>Think like an attacker. Build like a defender.</em></p>

---

<sub>01 / OPERATOR PROFILE</sub>

## Building to understand security

I'm a Diploma IT student interested in how systems behave, where trust breaks down, and how practical tools can make security problems easier to observe and reason about.

I learn by building and documenting Python projects across **AI-agent governance, network visibility, reconnaissance, and web application security**. My focus is hands-on experimentation: understand the signal, make the logic explainable, and be clear about what a tool does—and what it does not do.

---

<sub>02 / PROJECT ARCHIVE</sub>

## Selected engineering work

The projects below are selected from the public repositories that could be matched to this GitHub account during the portfolio review. Descriptions are grounded in their published project documentation and, where accessible, source files and dependency manifests.

### 01 — [AgentGuard V3](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3)

**AI security · Zero-trust agent governance · Flagship project**

A Python enforcement layer designed to sit between autonomous AI agents and the systems they can act on. The documented flow authenticates an agent request, scores its risk, evaluates policy, and routes the action to an allow, block, or human-review decision.

`Python` `FastAPI` `Streamlit` `SQLAlchemy` `SQLite` `JWT`

**Documented components:** Risk Engine · Policy Engine · Decision Engine · Human-in-the-Loop review · Incident Queue · Synthetic Agent Simulator.

**Decision path:** `Agent action → Authentication → Risk scoring → Policy evaluation → Allow / Block / Human review → Incident record`

> AgentGuard is an agent-governance and enforcement project—not an AI model, an ML detector, or a certified production security product.

### 02 — [Mini IDS](https://github.com/Ujas-Gohil-Cyber-Security/mini-ids)

**Network defense · Intrusion monitoring**

A Python and Scapy network-monitoring project. Its README documents live packet capture, port-scan and ICMP ping-sweep detection, suspicious-activity alerts, protocol statistics, configurable rules, and JSON/TXT alert logging through a Rich terminal interface.

`Python` `Scapy` `Rich` `Threading` `Queue` `JSON`

### 03 — [CyberWatch](https://github.com/Ujas-Gohil-Cyber-Security/cyberwatch)

**Network visibility · TCP connection monitoring**

A terminal-based TCP connection viewer that reports process names, listening ports, external IP visibility, and suspicious-port warnings, with live dashboard updates.

`Python` `psutil` `Rich`

[View the repository screenshot](https://github.com/Ujas-Gohil-Cyber-Security/cyberwatch/blob/main/screenshot.png)

### 04 — [Advanced Packet Sniffer](https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer)

**Network traffic analysis · Packet inspection**

A Scapy-based packet sniffer for observing TCP, UDP, ICMP, DNS, and HTTP traffic. The implementation displays source and destination details, ports, packet length, TCP flags, protocol counters, and packet logs; Colorama is used for terminal output.

`Python` `Scapy` `Colorama`

### 05 — [Advanced Recon Tool](https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool)

**Reconnaissance · Attack-surface discovery**

A command-line reconnaissance tool documented to perform DNS record enumeration, SSL/TLS inspection, security-header checks, CMS/framework/server fingerprinting, port enumeration, WHOIS lookups, and JSON/TXT report generation.

`Python` `requests` `Rich` `dnspython` `python-whois` `Colorama`

### 06 — [Advanced Web Security Scanner](https://github.com/Ujas-Gohil-Cyber-Security/advanced-web-security-scanner)

**Web application security · Basic vulnerability checks**

A Python scanner that crawls a limited set of internal links, checks for selected security headers, and looks for possible XSS and SQL-injection patterns. It produces a JSON report and terminal results. These are heuristic checks, not proof that a vulnerability is exploitable.

`Python` `requests` `BeautifulSoup`

[View the repository output image](https://github.com/Ujas-Gohil-Cyber-Security/advanced-web-security-scanner/blob/main/output.png)

---

<sub>03 / AI SECURITY INTELLIGENCE</sub>

## Governing the actions of AI agents

AgentGuard V3 is the clearest expression of my interest in AI security. As agents gain access to tools, APIs, and infrastructure, the security question is not only what a model can generate—it is **which actions an agent should be allowed to take, under which conditions, and with whose approval**.

The project explores that boundary through request authentication, risk-based evaluation, policy decisions, and human escalation. Its simulator creates synthetic agent traffic so the documented decision path can be exercised without presenting the project as a trained AI model or an autonomous security operations platform.

---

<sub>04 / SECURITY DOMAIN MAP</sub>

## Where the work connects

```mermaid
flowchart TB
    ROOT[Python-based security tooling]
    ROOT --> AI[AI agent governance]
    ROOT --> NET[Network visibility and defense]
    ROOT --> RECON[Reconnaissance]
    ROOT --> WEB[Web application checks]
    AI --> AG[AgentGuard V3]
    NET --> IDS[Mini IDS]
    NET --> CW[CyberWatch]
    NET --> PS[Advanced Packet Sniffer]
    RECON --> RT[Advanced Recon Tool]
    WEB --> WS[Advanced Web Security Scanner]
```

---

<sub>05 / TECHNICAL TOOLKIT</sub>

## Technologies found in the projects

| Area | Project-backed technologies |
|---|---|
| **Programming** | Python |
| **AI security & APIs** | FastAPI, Uvicorn, Pydantic, SQLAlchemy, Streamlit, JWT |
| **Network analysis** | Scapy, psutil, TCP/IP, DNS, TLS |
| **Recon & web testing** | requests, BeautifulSoup, dnspython, python-whois |
| **Terminal & reporting** | Rich, Colorama, JSON, TXT reports |
| **Data & test dependencies** | SQLite, pytest, pytest-asyncio |

*This inventory reflects technologies documented or declared by the reviewed projects. It is not a claim of equal proficiency across every tool.*

---

<sub>06 / ENGINEERING PRINCIPLES</sub>

## How I approach a security problem

- **Verify before trusting.** Treat inputs, signals, and agent actions as things to evaluate—not assumptions to accept.
- **Understand before automating.** Know what a tool observes and which blind spots remain.
- **Make decisions explainable.** Prefer clear rules, visible reasoning, and useful logs.
- **Build with safe boundaries.** Test only against systems and networks where permission has been granted.
- **Document the limits.** A finding is a signal to investigate, not automatically proof of compromise.

---

<sub>07 / CURRENT AREAS OF EXPLORATION</sub>

## Questions I'm working through

**Built in public projects:** agent-action governance, network monitoring, packet inspection, infrastructure reconnaissance, and basic web-security checks.

**Continuing interests:** least-privilege access for AI agents, risk-based policy enforcement, defensive detection logic, and practical Python security automation.

---

<sub>08 / CONNECTION TERMINAL</sub>

## Let's connect

I'm always interested in thoughtful feedback, responsible security research, and conversations with people who build and learn in public.

<p align="center">
  <a href="https://ujas-gohil-cyber-security.me"><strong>PERSONAL WEBSITE</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/Ujas-Gohil-Cyber-Security"><strong>GITHUB</strong></a>
  &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/ujasgohil-cybersecurity/"><strong>LINKEDIN</strong></a>
</p>

<p align="center"><sub>GHOST PROTOCOL // UJAS GOHIL</sub><br /><strong>Think like an attacker. Build like a defender.</strong></p>

---

<sub>Security tools and testing projects are shared for educational purposes. Use them only on systems you own or are explicitly authorized to assess.</sub>
