# EternalBlue (MS17-010) — independent home-lab assessment

**Assessment date:** 14 December 2026  
**Learning pathway:** TCM Security Practical Ethical Hacking (PNPT preparation)  
**Environment:** Kali Linux and a deliberately vulnerable Windows 7 SP1 (x64) guest in VirtualBox  
**Scope:** My own authorised virtual training environment only; no third-party or production systems.

## Executive summary

I completed my first independent EternalBlue lab without following a walkthrough. I identified a vulnerable legacy Windows service, corroborated the scanner finding and demonstrated the resulting impact within the permitted virtual machine.

The assessment showed that the MS17-010 vulnerability can result in remote code execution with SYSTEM-level access. This report focuses on the findings, evidence interpretation and defensive recommendations rather than exploitation instructions.

## Findings and recommendations

Priorities are qualitative training-lab assessments, not formal CVSS scores.

| ID | Observation | Priority | Recommended remediation |
|---|---|---|---|
| EB-01 | MS17-010 (CVE-2017-0143): remote code execution affecting legacy SMB | Critical | Apply the relevant vendor security updates, disable SMBv1 where possible, and restrict SMB access to authorised systems. |
| EB-02 | Unsupported Windows operating system | High | Migrate to a supported operating system and maintain a regular patching and asset lifecycle process. |
| EB-03 | Sensitive local credential material exposed following system compromise | High | Protect credentials, minimise privileged access, monitor for suspicious credential-access activity, and rotate affected credentials following an actual compromise. |

## Selected evidence

The following evidence summaries and tightly cropped images are from my own lab screenshots. They are not a reproduction guide. Raw screenshots remain private.

| Evidence | Observed result | Interpretation |
|---|---|---|
| E01 — Vulnerability assessment | `State: VULNERABLE` (MS17-010) | The scanner reported the vulnerability; this alone was not proof of remote execution. |
| E02 — Impact validation | A remote session was established in the training VM. | Demonstrated remote code execution rather than relying solely on scanner output. |
| E03 — Security context | `NT AUTHORITY\SYSTEM` | Confirmed highly privileged execution on the test system. |
| E04 — System information | Windows 7 SP1, x64 | Confirmed the legacy platform in scope. |
| E05 — Access impact | Local credential material and an administrator profile were accessible; sensitive values withheld. | Demonstrated a confidentiality risk. |
| E06 — Security context observation | The reported identity changed from SYSTEM to a local administrator during session testing. | A change in execution context, not evidence of privilege escalation. A longer privilege list alone does not prove increased access. |

### E01 — Vulnerability assessment

![Cropped MS17-010 vulnerability finding](evidence/vulnerability-finding.png)

The assessment reported MS17-010 and the associated CVE. The scanner's high-risk label is distinct from the qualitative critical priority assigned in this report.

### E02 — Impact validation

![Redacted remote session confirmation](evidence/session-confirmation.png)

A remote session was established in the authorised test VM. The session identifier and connection details are withheld.

### E03 — Security context

![Cropped SYSTEM identity result](evidence/system-access.png)

The observed identity verifies SYSTEM-level access.

### E04 — System information

![Cropped Windows version and architecture](evidence/windows-platform.png)

The guest was running Windows 7 SP1 on x64.

Evidence E05 and E06 is summarised above rather than published as screenshots because the source captures contain sensitive details.

## Defensive monitoring considerations

In an equivalent production environment, investigate unusual SMB traffic, unexpected privileged process activity, abnormal credential-access events and unexplained service instability. Network segmentation, timely patching, least privilege and centralised logging help reduce exposure and improve incident response.

## Skills demonstrated

Independent lab assessment • vulnerability evidence interpretation • Windows security context • risk communication • technical troubleshooting • secure evidence handling • remediation planning

## Status and next steps

- Completed the core vulnerability validation and documented security impact.
- Recommended: close lab sessions, restore the clean VM snapshot and ensure the deliberately vulnerable guest is not exposed beyond the test environment.
- Optional follow-up: apply an appropriate fix in a separate test snapshot and verify that the vulnerability is no longer reported.

Cleanup and remediation retesting were not evidenced in the supplied assessment.

## Evidence-handling note

To keep this public portfolio safe, the report excludes raw credential hashes, account identifiers other than the standard SYSTEM identity, hostnames, IP and MAC addresses, session identifiers, command sequences, payload settings and exploit logs. Original images are retained privately; only non-sensitive cropped screenshots and observations are included here. The published images have been stripped of metadata.

This was an independent educational home-lab exercise, not a professional penetration test.
