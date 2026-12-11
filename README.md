<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="assets/ghost-protocol-banner-mobile.svg">
  <img src="assets/ghost-protocol-banner.svg" width="100%" alt="Ghost Protocol: Ujas Gohil, security engineering dossier. Think like an attacker. Build like a defender. An AI agent call passes policy and risk checks, then is allowed, flagged, or held for a human.">
</picture>

**Cybersecurity student** | Python security development | Network security | AI security

<a href="https://ujas-gohil-cyber-security.me"><img src="assets/link-website.svg" height="40" alt="Website"></a>
<a href="https://github.com/Ujas-Gohil-Cyber-Security?tab=repositories"><img src="assets/link-github.svg" height="40" alt="GitHub repositories"></a>
<a href="https://www.linkedin.com/in/ujasgohil-cybersecurity/"><img src="assets/link-linkedin.svg" height="40" alt="LinkedIn"></a>

</div>

## Operator profile

I'm Ujas, a diploma student learning cybersecurity by building the tools: capturing packets, writing detection rules, auditing web targets, and putting a checkpoint between AI agents and the actions they request.

Building is how I test whether I understand something. My current ground is network security, Python automation, and the security problems that appear when software starts acting on its own.

## Flagship: AgentGuard V3

**A zero-trust style checkpoint for AI agent tool calls.** An agent doesn't run a tool directly. It sends the request to AgentGuard, which scores it, checks it against policy, records it, and returns a verdict.

```mermaid
flowchart TD
    A[Agent tool call] --> B{Policy rules and<br>risk score 0 to 100}
    B -->|under 40| G[GREEN: run]
    B -->|40 to 74| Y[YELLOW: run and warn]
    B -->|75+ or violation| R[RED: hold]
    R --> H[Human approves or rejects]
```

| Idea | What the code does today |
|---|---|
| Agent governance | Every request sent to the proxy gets a verdict and an audit log entry |
| Policy enforcement | Rules for filesystem writes, destructive database queries and privileged terminal commands |
| Risk-based decisions | Heuristic scoring with MITRE ATT&CK and OWASP LLM Top 10 tags |
| Human in the loop | RED requests wait in a queue to be approved or rejected |
| Prompt injection | A simple phrase match, not a trained detector |

**Includes:** FastAPI backend, Streamlit dashboard (KPIs, incident queue, logs), SQLite audit log, and an agent traffic simulator.<br>
**Status:** learning prototype. Tool execution is simulated, and authentication is not ready for real deployment.<br>
**Built with:** Python, FastAPI, SQLAlchemy, SQLite, Streamlit, JWT

[**Open AgentGuard V3**](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3)

## Project archive

### Reconnaissance and attack surface

**[Advanced Recon Tool](https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool)** takes one domain and builds a picture of what it exposes.

- DNS records, WHOIS data and TLS certificate details
- Security header audit with a score, plus technology fingerprinting
- Threaded TCP connect scan of common ports, with JSON and text reports

**Built with:** Python, Rich, Requests, dnspython, python-whois

<details>
<summary>See a real header audit from the tool</summary>
<br>
<img src="https://raw.githubusercontent.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool/main/screenshots/security.png" width="100%" alt="Terminal output of the recon tool's security header audit, listing each header with its status and severity">
</details>

### Network defense

**[Mini IDS](https://github.com/Ujas-Gohil-Cyber-Security/mini-ids)** is my study of how intrusion detection rules work.

- Port scan rule: 10 or more destination ports from one source in 30 seconds
- Ping sweep rule: 15 or more echo requests from one source in 30 seconds
- Rich terminal dashboard, with alerts logged as JSON and text

**Status:** in progress. The two rules are implemented; continuous live capture still needs a fix.<br>
**Built with:** Python, Scapy, Rich

### Network traffic analysis

**[Advanced Packet Sniffer](https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer)** shows what is moving across an interface, packet by packet.

- Labels TCP, UDP, ICMP, DNS and port 80 traffic
- Shows addresses, ports, length and TCP flags
- Filters out some noisy traffic (including port 443) and logs the rest

**Built with:** Python, Scapy, Colorama | [Screenshot](https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer/blob/main/screenshots/code-output.png)

### Web application security

**[Advanced Web Security Scanner](https://github.com/Ujas-Gohil-Cyber-Security/advanced-web-security-scanner)** is a small crawler that probes for first-pass web weaknesses.

- Reflected XSS and error-based SQL injection probes
- Checks for CSP, HSTS and X-Frame-Options
- Follows a few links under the target URL and writes a JSON report

**Status:** early prototype. Treat every result as a lead to verify by hand.<br>
**Built with:** Python, Requests, Beautiful Soup

> Run these tools only against systems you own or have written permission to test.

## Security domain map

| Domain | Where it shows up |
|---|---|
| **AI security** | AgentGuard V3 |
| **Defensive security** | Mini IDS, AgentGuard V3 |
| **Network security** | Packet Sniffer, Mini IDS, Recon Tool |
| **Web application security** | Web Security Scanner, Recon Tool |
| **Offensive security** (recon and testing) | Recon Tool, Web Security Scanner |
| **Python security automation** | All five projects |

## Technical arsenal

Technologies used in the projects above. This lists what I have built with, not a claim of mastery.

| Area | In my code |
|---|---|
| Language | Python |
| Packets and networking | Scapy, `socket`, `ssl`, dnspython, python-whois |
| Web | Requests, Beautiful Soup, HTTPX |
| Backend and data | FastAPI, Pydantic, SQLAlchemy, SQLite |
| Interfaces | Streamlit, Rich, Colorama |
| Tooling | Git, GitHub, Dockerfiles |

## How I work

- **Verify before trusting.** A tool that says "safe" has to earn it.
- **Understand before automating.** Learn the protocol, then script it.
- **Test assumptions.** Run it, break it, read what actually happened.
- **Design with security in mind.** Including in the security tool itself.
- **Document what you build.** Limits included.

## Current focus

| Stage | Work |
|---|---|
| **Built** | Agent action gating, web recon, packet capture and display, detection rules |
| **Next fixes** | Mini IDS continuous capture; AgentGuard authentication and tests |
| **Exploring** | AI agent security, network defense |
| **Later ideas** | Subdomain enumeration, PCAP export, form-based web testing |

## Connect

Interested in network defense, security tooling or AI agent safety? Compare notes with me.

- **Website:** [ujas-gohil-cyber-security.me](https://ujas-gohil-cyber-security.me)
- **GitHub:** [Ujas-Gohil-Cyber-Security](https://github.com/Ujas-Gohil-Cyber-Security)
- **LinkedIn:** [ujasgohil-cybersecurity](https://www.linkedin.com/in/ujasgohil-cybersecurity/)

<div align="center">

**Think like an attacker. Build like a defender.**

</div>
<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="assets/ghost-protocol-banner-mobile.svg">
  <img src="assets/ghost-protocol-banner.svg" width="100%" alt="Ghost Protocol: Ujas Gohil, security engineering dossier. Think like an attacker. Build like a defender. An AI agent call passes policy and risk checks, then is allowed, flagged, or held for a human.">
</picture>

**Cybersecurity student** | Python security development | Network security | AI security

<a href="https://ujas-gohil-cyber-security.me"><img src="assets/link-website.svg" height="40" alt="Website"></a>
<a href="https://github.com/Ujas-Gohil-Cyber-Security?tab=repositories"><img src="assets/link-github.svg" height="40" alt="GitHub repositories"></a>
<a href="https://www.linkedin.com/in/ujasgohil-cybersecurity/"><img src="assets/link-linkedin.svg" height="40" alt="LinkedIn"></a>

</div>

## Operator profile

I'm Ujas, a diploma student learning cybersecurity by building the tools: capturing packets, writing detection rules, auditing web targets, and putting a checkpoint between AI agents and the actions they request.

Building is how I test whether I understand something. My current ground is network security, Python automation, and the security problems that appear when software starts acting on its own.

## Flagship: AgentGuard V3

**A zero-trust style checkpoint for AI agent tool calls.** An agent doesn't run a tool directly. It sends the request to AgentGuard, which scores it, checks it against policy, records it, and returns a verdict.

```mermaid
flowchart TD
    A[Agent tool call] --> B{Policy rules and<br>risk score 0 to 100}
    B -->|under 40| G[GREEN: run]
    B -->|40 to 74| Y[YELLOW: run and warn]
    B -->|75+ or violation| R[RED: hold]
    R --> H[Human approves or rejects]
```

| Idea | What the code does today |
|---|---|
| Agent governance | Every request sent to the proxy gets a verdict and an audit log entry |
| Policy enforcement | Rules for filesystem writes, destructive database queries and privileged terminal commands |
| Risk-based decisions | Heuristic scoring with MITRE ATT&CK and OWASP LLM Top 10 tags |
| Human in the loop | RED requests wait in a queue to be approved or rejected |
| Prompt injection | A simple phrase match, not a trained detector |

**Includes:** FastAPI backend, Streamlit dashboard (KPIs, incident queue, logs), SQLite audit log, and an agent traffic simulator.<br>
**Status:** learning prototype. Tool execution is simulated, and authentication is not ready for real deployment.<br>
**Built with:** Python, FastAPI, SQLAlchemy, SQLite, Streamlit, JWT

[**Open AgentGuard V3**](https://github.com/Ujas-Gohil-Cyber-Security/AgentGuard-V3)

## Project archive

### Reconnaissance and attack surface

**[Advanced Recon Tool](https://github.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool)** takes one domain and builds a picture of what it exposes.

- DNS records, WHOIS data and TLS certificate details
- Security header audit with a score, plus technology fingerprinting
- Threaded TCP connect scan of common ports, with JSON and text reports

**Built with:** Python, Rich, Requests, dnspython, python-whois

<details>
<summary>See a real header audit from the tool</summary>
<br>
<img src="https://raw.githubusercontent.com/Ujas-Gohil-Cyber-Security/advanced-recon-tool/main/screenshots/security.png" width="100%" alt="Terminal output of the recon tool's security header audit, listing each header with its status and severity">
</details>

### Network defense

**[Mini IDS](https://github.com/Ujas-Gohil-Cyber-Security/mini-ids)** is my study of how intrusion detection rules work.

- Port scan rule: 10 or more destination ports from one source in 30 seconds
- Ping sweep rule: 15 or more echo requests from one source in 30 seconds
- Rich terminal dashboard, with alerts logged as JSON and text

**Status:** in progress. The two rules are implemented; continuous live capture still needs a fix.<br>
**Built with:** Python, Scapy, Rich

### Network traffic analysis

**[Advanced Packet Sniffer](https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer)** shows what is moving across an interface, packet by packet.

- Labels TCP, UDP, ICMP, DNS and port 80 traffic
- Shows addresses, ports, length and TCP flags
- Filters out some noisy traffic (including port 443) and logs the rest

**Built with:** Python, Scapy, Colorama | [Screenshot](https://github.com/Ujas-Gohil-Cyber-Security/advanced-packet-sniffer/blob/main/screenshots/code-output.png)

### Web application security

**[Advanced Web Security Scanner](https://github.com/Ujas-Gohil-Cyber-Security/advanced-web-security-scanner)** is a small crawler that probes for first-pass web weaknesses.

- Reflected XSS and error-based SQL injection probes
- Checks for CSP, HSTS and X-Frame-Options
- Follows a few links under the target URL and writes a JSON report

**Status:** early prototype. Treat every result as a lead to verify by hand.<br>
**Built with:** Python, Requests, Beautiful Soup

> Run these tools only against systems you own or have written permission to test.

## Security domain map

| Domain | Where it shows up |
|---|---|
| **AI security** | AgentGuard V3 |
| **Defensive security** | Mini IDS, AgentGuard V3 |
| **Network security** | Packet Sniffer, Mini IDS, Recon Tool |
| **Web application security** | Web Security Scanner, Recon Tool |
| **Offensive security** (recon and testing) | Recon Tool, Web Security Scanner |
| **Python security automation** | All five projects |

## Technical arsenal

Technologies used in the projects above. This lists what I have built with, not a claim of mastery.

| Area | In my code |
|---|---|
| Language | Python |
| Packets and networking | Scapy, `socket`, `ssl`, dnspython, python-whois |
| Web | Requests, Beautiful Soup, HTTPX |
| Backend and data | FastAPI, Pydantic, SQLAlchemy, SQLite |
| Interfaces | Streamlit, Rich, Colorama |
| Tooling | Git, GitHub, Dockerfiles |

## How I work

- **Verify before trusting.** A tool that says "safe" has to earn it.
- **Understand before automating.** Learn the protocol, then script it.
- **Test assumptions.** Run it, break it, read what actually happened.
- **Design with security in mind.** Including in the security tool itself.
- **Document what you build.** Limits included.

## Current focus

| Stage | Work |
|---|---|
| **Built** | Agent action gating, web recon, packet capture and display, detection rules |
| **Next fixes** | Mini IDS continuous capture; AgentGuard authentication and tests |
| **Exploring** | AI agent security, network defense |
| **Later ideas** | Subdomain enumeration, PCAP export, form-based web testing |

## Connect

Interested in network defense, security tooling or AI agent safety? Compare notes with me.

- **Website:** [ujas-gohil-cyber-security.me](https://ujas-gohil-cyber-security.me)
- **GitHub:** [Ujas-Gohil-Cyber-Security](https://github.com/Ujas-Gohil-Cyber-Security)
- **LinkedIn:** [ujasgohil-cybersecurity](https://www.linkedin.com/in/ujasgohil-cybersecurity/)

<div align="center">

**Think like an attacker. Build like a defender.**

</div>
