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

### E01 — Scanner finding (EB-01)

Nmap flagged MS17-010 on the Windows guest. The highlighted result shows the scanner’s **High** risk rating. It identifies a potential weakness but does not establish that a remote session was possible.

![Nmap report with the MS17-010 finding and High risk rating highlighted](evidence/Nmap-vuln-scan-part02.png)

### E02 — Observed access and affected system (EB-01, EB-02)

The computer name below matches the host in E01. The session reported `NT AUTHORITY\SYSTEM` on Windows 7 SP1 (64-bit). I rated EB-01 **Critical** because of the level of access demonstrated in the lab.

![Highlighted SYSTEM identity, enabled privileges and Windows 7 SP1 x64 details on the same guest](evidence/Post-exploit-recon-highlighted.png)

### E03 — Credential exposure and confidentiality impact (EB-03)

The lab session exposed local account credential material and allowed me to list the Administrator profile directory. The screenshot retains the account names and directory listing, with the hashed password values removed. 

![Obscured local account records and Administrator profile directory listing](evidence/credential-harvesting.png)

### Additional observations

- **Change of identity:** The session later reported the local Administrator account rather than SYSTEM. The longer list of enabled privileges did not establish privilege escalation.

## Operational risk and professional considerations

Certain vulnerability validation techniques carry a risk of system instability or unexpected service termination. In production environments, particularly healthcare and critical infrastructure, such disruption could have significant operational and safety consequences.

Assessment activities should therefore consider asset criticality, agreed rules of engagement, acceptable downtime, recovery procedures and explicit authorisation before conducting potentially disruptive testing. Where appropriate, non-disruptive validation methods should be prioritised.

## Defensive monitoring considerations

In an equivalent production environment, investigate unusual SMB traffic, unexpected privileged process activity, abnormal credential-access events and unexplained service instability. Network segmentation, timely patching, least privilege and centralised logging help reduce exposure and improve incident response.

## Skills demonstrated

Independent lab assessment • vulnerability evidence interpretation • Windows security context • risk communication • technical troubleshooting • secure evidence handling • remediation planning

## Status and next steps

- Completed the core vulnerability validation and documented security impact.
- Recommended: close lab sessions, restore the clean VM snapshot and ensure the deliberately vulnerable guest is not exposed beyond the test environment.
- Optional follow-up: apply an appropriate fix in a separate test snapshot and verify that the vulnerability is no longer reported.

I have not documented cleanup or a remediation retest here.

This was an independent educational home-lab exercise, not a professional penetration test.
