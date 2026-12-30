<div align="center">

<img src="./assets/hero-banner.svg" alt="ZOSAR — Hussain Mohamed, Core Mobile Network Engineer" width="100%" />

### Core Mobile Network Engineer · CS / IMS Voice · C++17 Telecom & Security Tooling

**I work at the intersection of voice-core engineering, protocol analysis, and practical security research.**

[Portfolio](https://humo8dy.github.io/) · [SCCP GT Inspector](https://github.com/humo8dy/sccp-gt-inspector) · [CTF Research](https://github.com/humo8dy/CTF) · [LinkedIn](https://www.linkedin.com/in/hussain-mohamed-eg/)

</div>

---

## 01 / Engineering Focus

<table>
<tr>
<td width="50%" valign="top">

**TELECOM CORE**

CS Core · IMS · SIP · SS7 · MAP · TCAP · SCCP · ISUP · BICC · CAMEL · Diameter · Voice-service troubleshooting

</td>
<td width="50%" valign="top">

**SOFTWARE & SYSTEMS**

C++17 · CMake · Win32 · Linux · Python · Git · protocol tooling · reproducible builds · self-hosted systems and backups

</td>
</tr>
<tr>
<td width="50%" valign="top">

**SECURITY & REVERSE ENGINEERING**

Ghidra · radare2 · gdb · FTK Imager · nmap · network analysis · malware analysis · digital forensics

</td>
<td width="50%" valign="top">

**RESEARCH PRACTICE**

CyberTalents · Root-Me · authorized labs · methodical troubleshooting · clear technical write-ups

</td>
</tr>
</table>

<img src="./assets/stack-matrix.svg" alt="Signaling and Core, Systems and Tooling, and Security and Reverse Engineering stack matrix" width="100%" />

## 02 / Featured Engineering

<table>
<tr>
<td width="50%" valign="top">

### [SCCP Global Title Inspector](https://github.com/humo8dy/sccp-gt-inspector)

<sub>FLAGSHIP · C++17 · RELEASE v1.0.1</sub>

A multi-platform toolkit for inspecting, decoding, validating, and auditing SCCP Global Title data and signaling traces.

- Shared C++17 parsing and analysis core.
- Linux command-line interface and optional loopback-only localhost GUI.
- Native Windows GUI built around the same core.
- Longest-prefix routing analysis, duplicate detection, and ping-pong loop auditing.
- Markdown and Mermaid report generation.
- **335 core and GUI validation checks** passed in the v1.0.1 release validation.

[Source](https://github.com/humo8dy/sccp-gt-inspector) · [v1.0.1 Release](https://github.com/humo8dy/sccp-gt-inspector/releases/tag/v1.0.1) · [Engineering Case Study](https://humo8dy.github.io/case-studies/sccp-gt-inspector/)

</td>
<td width="50%" valign="top">

### [CyberTalents & Root-Me Research](https://github.com/humo8dy/CTF)

<sub>CTF · REVERSE ENGINEERING · FORENSICS</sub>

A structured collection of challenge investigations, reproducible steps, analysis notes, and supporting code.

- CyberTalents: Malware Reverse Engineering, Web Exploitation, and Digital Forensics, alongside other challenge areas.
- Root-Me: network analysis, WPA3-SAE traffic work, and PNG EMD steganography.
- Write-ups focus on the reasoning, evidence, commands, and validation—not just the final result.

[CTF Repository](https://github.com/humo8dy/CTF) · [Root-Me Write-ups](https://github.com/humo8dy/CTF/tree/main/Root-me) · [Portfolio Knowledge Base](https://humo8dy.github.io/ctfs/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Telecom & Systems Utilities

<sub>PROTOCOL TOOLING · LINUX · HOMELAB</sub>

I build focused C++17 utilities around telecom signaling and protocol inspection, with an emphasis on a shared core, predictable behavior, portable builds, and useful reports. The SCCP GT Inspector is the current flagship example.

I also value self-hosted systems discipline: Linux administration, repeatable workflows, and backup practices using tools such as Restic.

[Engineering Portfolio](https://humo8dy.github.io/) · [SCCP GT Inspector](https://github.com/humo8dy/sccp-gt-inspector)

</td>
<td width="50%" valign="top">

### How I Approach Engineering

<sub>OBSERVE · REASON · VERIFY</sub>

- Start from traces, logs, protocol fields, and reproducible evidence.
- Separate parsing, analysis, presentation, and platform-specific code.
- Validate behavior with focused test checks and realistic edge cases.
- Document findings so another engineer or student can follow the path.

</td>
</tr>
</table>

### SCCP / Global Title Inspection Flow

<img src="./assets/signal-flow.svg" alt="PCAP or hex input flows through M3UA, SCCP, TCAP, and MAP decoding, routing and loop audit, then Markdown and Mermaid reports" width="100%" />

## 03 / Experience & Domain Snapshot

**Core Mobile Network Engineering** — CS and IMS voice services, core-network integration and delivery, back-office voice-core support, KPI and service troubleshooting, and live operational environments.

**Regional telecom delivery context** — Ericsson Egypt, alongside earlier Huawei Egypt/Tunisia engagements and project exposure involving Orange Egypt, Tunisie Telecom, Huawei ETAC, and Telecom Egypt. Work has covered multi-vendor CS/IMS environments, delivery coordination, and customer-facing technical support.

**Education**

- BSc — Communications & Electronics Engineering, CIC.
- BSc — Electrical & Control Engineering, Cape Breton University, Canada.
- Diploma — Information Security, Ain Shams University.

## 04 / Selected Research Paths

| Area | What I investigate |
|---|---|
| Malware Reverse Engineering | Static/dynamic triage, Windows binaries, program behavior, and indicators. |
| Web Exploitation | Request handling, application behavior, input validation, and practical web vulnerabilities in labs. |
| Digital Forensics | Memory and disk artifacts, timelines, metadata, and evidence-led investigation. |
| Network Analysis | Packet captures, protocol flows, authentication exchanges, and signaling behavior. |
| Steganography | File structure, image properties, and extraction logic. |

[Browse all write-ups →](https://github.com/humo8dy/CTF)

## 05 / System View

```mermaid
flowchart LR
    A[Observe: PCAP / Hex / Logs] --> B[Decode: Protocols & Structures]
    B --> C[Analyze: Routing / Behavior / Artifacts]
    C --> D[Validate: Tests / Evidence / Reproduction]
    D --> E[Document: Markdown / Mermaid]
    classDef signal fill:#12352d,stroke:#39a889,color:#e8fff6,stroke-width:1.5px;
    classDef analysis fill:#332819,stroke:#c99a4d,color:#fff1d4,stroke-width:1.5px;
    class A,B signal;
    class C,D analysis;
    class E signal;
```

## 06 / Links & Activity

<div align="center">

[![Portfolio](https://img.shields.io/badge/PORTFOLIO-0F8B78?style=for-the-badge&logo=githubpages&logoColor=white)](https://humo8dy.github.io/)
[![SCCP Release](https://img.shields.io/badge/SCCP_GT_INSPECTOR-v1.0.1-C28A3D?style=for-the-badge)](https://github.com/humo8dy/sccp-gt-inspector/releases/tag/v1.0.1)
[![CTF Research](https://img.shields.io/badge/CTF-CyberTalents_%2F_Root--Me-315D72?style=for-the-badge)](https://github.com/humo8dy/CTF)
<a href="https://ko-fi.com/humo8dy" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Support%20on-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support on Ko-fi"></a>

[GitHub](https://github.com/humo8dy) · [Portfolio](https://humo8dy.github.io/) · [Engineering Case Study](https://humo8dy.github.io/case-studies/sccp-gt-inspector/) · [CTF Knowledge Base](https://humo8dy.github.io/ctfs/) · [LinkedIn](https://www.linkedin.com/in/hussain-mohamed-eg/)

</div>

---

If my open-source tools or CTF write-ups helped you, you can <a href="https://ko-fi.com/humo8dy" target="_blank" rel="noopener noreferrer">support my work on Ko-fi</a>.

<div align="center">

*Engineering reliable networks. Building useful tools. Investigating systems with evidence.*

**Hussain Mohamed · `humo8dy` · ZOSAR**

</div>
