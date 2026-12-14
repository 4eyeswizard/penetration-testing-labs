# Kioptrix Level 1 — authorised home-lab assessment

**Assessment period:** December 2026  
**Learning pathway:** TCM Security Practical Ethical Hacking (PNPT preparation)  
**Environment:** Kali Linux host, Oracle VirtualBox, deliberately vulnerable Kioptrix Level 1 training VM  
**Scope:** My own virtual training environment only; no production or third-party systems.

## Executive summary

I completed a guided assessment of Kioptrix Level 1 to practise identifying exposed services, interpreting vulnerability evidence, troubleshooting network configuration and translating technical observations into practical recommendations.

The exercise demonstrated how an obsolete Linux system and legacy network services can create severe security risk. Remote code execution through the legacy Samba service was validated within the permitted training VM, establishing a shell running as Linux root. Legacy SSLv2 support was also observed independently of the remote-access finding. This report records the learning outcome and defensive implications rather than an exploitation walkthrough.

## Lab architecture

```mermaid
flowchart LR
  A[Kali Linux lab workstation] <-->|Isolated virtual network| B[Kioptrix training VM]
  A --> C[Assessment notes and evidence]
  B --> D[Legacy services]
```

The vulnerable guest was kept in a dedicated lab network. Host-only networking and NAT network behaviour were studied as part of troubleshooting; the deliberately vulnerable guest should not be exposed to the internet.

## Assessment activities

- Configured and checked VirtualBox network connectivity.
- Practised host discovery and service inventory using ARP-based tools and Nmap.
- Inspected the web service and reviewed results from web and network vulnerability-assessment tooling, including Nikto and Nessus.
- Investigated service age, unsupported software, information exposure and the risks associated with legacy file-sharing protocols.
- Compared automated findings with direct observations, distinguishing a reported vulnerability from demonstrated impact.
- Validated privileged-access impact in the guided lab, then recorded the defensive implications.
- Practised documenting obstacles and evidence rather than relying on scanner output alone.

## Findings and recommendations

The priorities below are qualitative training-lab assessments, not formal CVSS scores. Recommendations are for an equivalent real deployment; remediation was not performed on the intentionally vulnerable guest.

| ID | Observation | Risk | Recommended remediation |
|---|---|---|---|
| KIO-01 | Obsolete operating system and network-service stack | Critical | Replace unsupported software with supported versions; apply vendor updates and maintain an asset and patch inventory. |
| KIO-02 | Legacy Samba file-sharing service: remote code execution and root-level access demonstrated (E03–E04) | Critical | Replace the obsolete Samba implementation, disable legacy protocol support, restrict file-sharing access and review service privileges. |
| KIO-03 | Legacy web service and insecure transport configuration, including observed SSLv2 and weak cipher support (E02, E05) | High | Upgrade the web and TLS stack, disable obsolete protocols and weak ciphers, and enforce modern encrypted transport. |
| KIO-04 | Unnecessary service and implementation information exposed | Medium | Reduce the exposed service footprint, restrict administrative access, and minimise unnecessary server information. |

## Troubleshooting and learning outcomes

| Challenge | Lesson |
|---|---|
| Initial host discovery and network connectivity | Confirm virtual network mode, interface and scope before interpreting scanning results. |
| Different scan and service-enumeration outputs | A single tool's output is not conclusive; corroborate findings and record uncertainty. |
| Automated vulnerability assessment findings | Prioritise evidence and business impact, not just scanner severity labels. |
| Guided validation did not succeed on the first attempt | Distinguish network configuration and tooling problems from security findings. |
| Reviewing an older Linux environment | Unsupported software and inappropriate service privileges can magnify the impact of a compromise. |

## Defensive monitoring considerations

In a production environment, defenders could monitor unusual inbound connection attempts, unexpected service failures, changes to privileged accounts, new listening services and suspicious process activity. Network segmentation, timely patching, least privilege and centralised logs reduce risk and improve incident investigation.

## Selected evidence

The following screenshots are from my own lab. They are cropped or redacted to remove identifying information and unnecessary technical details.

**E01 — Nessus vulnerability assessment summary**

![Cropped Nessus scan summary and severity breakdown](evidence/nessus-scan-summary.png)

The completed local scan records findings across multiple severity categories. Scanner output is an input to the assessment, not proof that all reported issues are exploitable.

**E02 — Legacy TLS compatibility warning**

![Redacted Firefox secure connection failure](evidence/legacy-tls-warning.png)

The browser could not negotiate a secure connection with the legacy service. This supports the recommendation to upgrade the transport security stack.

**E03 — Samba service identification**

![Cropped service identification for the Kioptrix training appliance](evidence/samba-service-identification.png)

Service enumeration identified the Kioptrix appliance as a Samba server. This establishes that the service was present; service identification alone does not establish exploitability.

**E04 — Validated impact: privileged remote access**

![Redacted remote-shell confirmation and root identity on Kioptrix Level 1](evidence/privileged-access.png)

A remote command session was established in the authorised guest. The identity check returned `root`, and the appliance's standard hostname identifies the Kioptrix training VM. The original assessment capture associates this outcome with validation of the legacy Samba vulnerability. This is evidence of demonstrated impact, not merely a scanner-reported issue.

**E05 — Specific insecure transport finding**

![Cropped Nessus protocol and weak cipher observation](evidence/legacy-ssl-verification.png)

The detailed scan result reports that SSLv2 was enabled and that low-strength cipher support was observed. This corroborates the transport security finding; it is not evidence of a separate successful cryptographic attack.

The original screenshots remain private. E03–E05 are tightly cropped and, where needed, redacted to exclude personal identifiers, network addresses, connection details, exploit configuration and logs, session identifiers and unrelated account information. The standard training-appliance name is retained solely to identify the lab guest. Image metadata has been stripped.

## Skills demonstrated

VirtualBox networking • Linux fundamentals • host and service inventory • vulnerability assessment • evidence handling • risk communication • remediation planning • technical troubleshooting

## Next steps

- Practise producing consistent, independently reproducible assessment notes.
- Extend lab work into defensive monitoring and incident analysis.
- Revisit remediation verification in a separate supported-system lab.

This was a guided educational exercise rather than an independent professional penetration test. Public evidence is limited to non-sensitive lab observations; raw exploitation output and course materials are not included.
