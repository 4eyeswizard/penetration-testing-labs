# Dev — Linux security assessment

**Course:** TCM Security Practical Ethical Hacking (PEH)  
**Status:** Completed training lab; root access confirmed  
**Initial assessment:** 18 December 2026

## Scope and methodology

Authorised virtual training environment, assessed from Kali Linux. Evidence includes Nmap service discovery, Gobuster and FFUF web enumeration, browser observations, vulnerability research, SSH session evidence and Linux permissions assessment.

## Findings

| Observation | Indicative severity | Evidence status |
|---|---|---|
| Excessive sudo privileges | Critical | Root access confirmed |
| Authenticated local file inclusion | High | Local file disclosure confirmed |
| Plaintext credential exposure | High | Exposure confirmed; credential validity not established |
| Incorrect web document root | Medium | Confirmed by application diagnostic page |
| PHP diagnostic information disclosure | Medium | Confirmed |
| Directory indexing | Low | Confirmed |
| Missing HttpOnly session cookie attribute | Low | Scanner observation |
| NFS service exposure | Not rated | Service identified; export permissions not documented |

Severity labels are qualitative, not formal CVSS assessments.

## Assessment observations

Initial service discovery identified SSH, HTTP, RPC and NFS services. The web assessment revealed application deployment and information disclosure issues. Automated vulnerability research returned candidate CVEs, but version matches alone do not establish exploitability, particularly on distributions that backport security fixes. Web file disclosure and excessive local privileges were demonstrated in the lab. The supplied terminal evidence confirms root identity and lab completion. The precise relationship between exposed configuration data and SSH authentication is not established by the available screenshots.

## Remediation

- Configure the web server to serve only the intended public document root and disable unnecessary directory indexing.
- Restrict access to diagnostic pages and configuration files; remove exposed secrets and rotate affected credentials.
- Patch affected applications and validate file access against an explicit allowlist.
- Apply secure session cookie attributes and HTTPS where appropriate.
- Restrict NFS access to authorised clients and review export permissions.
- Enforce least privilege in sudo policies and monitor privileged activity.
- Verify package patch status against distribution advisories rather than relying on version banners alone.

## Lessons learned

Cross-validation with multiple enumeration tools, interpreting scanner results critically, distinguishing confirmed findings from hypotheses, understanding filesystem paths and temporary files, and recognising the risks of excessive privileges in ordinary utilities.

## Evidence handling

Original screenshots are retained privately. Credentials, executable payloads and unnecessary identifying details are excluded from this public summary. Screenshots are pending a separate sanitisation and publication review.

All testing was conducted within an authorised educational environment.
