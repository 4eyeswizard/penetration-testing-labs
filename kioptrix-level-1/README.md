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
- Validated privileged-access impact in the guided lab, then checked administrative rights and recorded the defensive implications.
- Practised documenting obstacles and evidence rather than relying on scanner output alone.

## Assessment progression and validation status

| Phase | Work performed | Outcome | Evidence |
|---|---|---|---|
| Host discovery | ARP-based discovery with arp-scan and Netdiscover | Two responding hosts observed; the training appliance was subsequently identified | E06–E07 |
| Network enumeration | Nmap TCP and targeted UDP service inventory | Exposed services identified; results were compared across scans | E08–E09 |
| Web enumeration | Browser inspection and DirBuster | Default Apache page observed; directory enumeration produced partial results and errors | E10–E11 |
| Vulnerability assessment | Nikto and Nessus | Multiple scanner observations; legacy TLS and SSL support independently corroborated | E12, E01, E02, E05 |
| Vulnerability research | Vendor advisories and assessment-tool research | Potential weaknesses investigated; version and platform applicability require corroboration | E13 |
| Controlled validation | Guided Samba security validation in the lab VM | Root-level remote access demonstrated; earlier attempts did not produce a usable session | E03–E04 |
| Post-access checks | Verified identity, host and effective administrative rights | Root already held; separate privilege escalation was not required or demonstrated | E04, E14 |

### Other validation attempts

- **Legacy web/SSL stack:** a separate manual test reached a shell prompt but subsequent execution failed because an external dependency could not be retrieved. Root access was not verified for this route. Host-only networking may have contributed to the unavailable external resource; the exact cause was not conclusively established.
- **SSH:** authentication testing was attempted; legacy encryption negotiation prevented one tool from continuing, and the alternative test did not establish valid credentials. No SSH access was verified.
- **Research limitations:** the exact Samba and Webalizer versions in the instructor's notes were not both independently established in my own initial enumeration. Nessus did report a Webalizer XSS finding. A scanner result or an advisory is not proof of successful exploitation.
- **Scope:** this is a local lab, not an external OSINT engagement. Separate OSINT, SearchSploit output and Meterpreter-specific checks are not represented as independently verified milestones. Meterpreter process migration belongs to my separate Windows lab.

## Findings and recommendations

The priorities below are qualitative training-lab assessments, not formal CVSS scores. Recommendations are for an equivalent real deployment; remediation was not performed on the intentionally vulnerable guest.

| ID | Observation | Risk | Recommended remediation |
|---|---|---|---|
| KIO-01 | Obsolete operating system and network-service stack | Critical | Replace unsupported software with supported versions; apply vendor updates and maintain an asset and patch inventory. |
| KIO-02 | Legacy Samba file-sharing service: remote code execution and root-level access demonstrated (E03–E04) | Critical | Replace the obsolete Samba implementation, disable legacy protocol support, restrict file-sharing access and review service privileges. |
| KIO-03 | Legacy web service and insecure transport configuration, including observed SSLv2 and weak cipher support (E02, E05) | High | Upgrade the web and TLS stack, disable obsolete protocols and weak ciphers, and enforce modern encrypted transport. |
| KIO-04 | Unnecessary service and implementation information exposed (E10–E11) | Medium | Reduce the exposed service footprint, restrict administrative access, and minimise unnecessary server information. |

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

The following screenshots document my own lab assessment in phase order. The existing evidence identifiers E01–E05 have been retained so the findings table remains consistent. Additional captures use E06–E14. Crops and redactions remove unnecessary operational details and identifiers; selected scan rows or summary strips are explicitly noted.

### Discovery and enumeration

**E06 — ARP discovery completion**

![ARP discovery summary showing two responding hosts](evidence/arp-discovery-summary.png)

ARP discovery completed on the isolated lab network and returned two responding hosts.

**E07 — Netdiscover cross-check**

![Redacted Netdiscover results showing two captured hosts](evidence/netdiscover-summary.png)

A second discovery tool corroborated the number of responding hosts. Addresses have been obscured.

**E08 — Nmap TCP service inventory**

![Selected Nmap TCP inventory rows](evidence/nmap-tcp-inventory.png)

Selected rows from the initial TCP scan show the host's exposed services. The banner details and host identifiers are excluded.

**E09 — Nmap UDP service inventory**

![Selected Nmap UDP inventory rows](evidence/nmap-udp-inventory.png)

A targeted UDP assessment complemented TCP enumeration. The screenshot contains selected output rows.

**E10 — Default Apache web page**

![Apache default test page](evidence/apache-default-page.png)

Manual browser inspection confirmed a default web page was exposed, supporting the information-exposure finding.

**E11 — Directory enumeration and limitations**

![DirBuster status showing partial results and errors](evidence/dirbuster-summary.png)

DirBuster identified directory and file entries but recorded errors and was stopped. Its results were treated as incomplete; the screenshot combines the tool title, summary and status strips.

### Vulnerability assessment and research

**E12 — Nikto assessment summary**

![Nikto completion summary reporting 24 items](evidence/nikto-assessment-summary.png)

The scan reported 24 items. Findings still required review and corroboration; this is a cropped tool title and completion summary.

**E01 — Nessus vulnerability assessment summary**

![Cropped Nessus scan summary and severity breakdown](evidence/nessus-scan-summary.png)

The completed local scan records findings across multiple severity categories. Scanner output is an input to the assessment, not proof that all reported issues are exploitable.

**E02 — Legacy TLS compatibility warning**

![Redacted Firefox secure connection failure](evidence/legacy-tls-warning.png)

The browser could not negotiate a secure connection with the legacy service.

**E05 — Specific insecure transport finding**

![Cropped Nessus protocol and weak cipher observation](evidence/legacy-ssl-verification.png)

The detailed scan result reports SSLv2 and low-strength cipher support, independently corroborating the transport finding.

**E13 — Vendor advisory review**

![Historical Oracle security advisory reviewed during research](evidence/vendor-advisory-review.png)

The archived advisory concerns a specific Sun Cobalt product. It illustrates research into legacy SSH risk, not confirmation that the advisory applies to the Kioptrix host.

### Controlled validation and post-access confirmation

**E03 — Samba service identification**

![Cropped service identification for the Kioptrix training appliance](evidence/samba-service-identification.png)

Enumeration identified the appliance as a Samba server. Service presence alone does not establish exploitability.

**E04 — Validated impact: privileged remote access**

![Redacted remote-shell confirmation and root identity on Kioptrix Level 1](evidence/privileged-access.png)

The remote command session was established within the authorised guest. Its identity check returned `root` and the hostname identified the Kioptrix training appliance. This demonstrates the impact of the validated Samba finding.

**E14 — Post-access verification of administrative rights**

![Cropped privilege verification showing unrestricted root permissions](evidence/post-access-privilege-check.png)

A subsequent privilege check confirmed unrestricted administrative rights. This corroborates the root session; it is not evidence of a separate privilege-escalation technique.

The original screenshots remain private. Public captures are limited to assessment outcomes, excerpts and non-sensitive documentation, and image metadata has been stripped.

## Skills demonstrated

VirtualBox networking • Linux fundamentals • host and service inventory • vulnerability assessment • evidence handling • risk communication • remediation planning • technical troubleshooting

## Next steps

- Practise producing consistent, independently reproducible assessment notes.
- Extend lab work into defensive monitoring and incident analysis.
- Revisit remediation verification in a separate supported-system lab.

This was a guided educational exercise rather than an independent professional penetration test. Public evidence is limited to non-sensitive lab observations; raw exploitation output and course materials are not included.
