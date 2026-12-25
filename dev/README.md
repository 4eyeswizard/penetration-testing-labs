# Dev — Linux security assessment

**Course:** TCM Security Practical Ethical Hacking (PEH)  
**Status:** Completed training lab — root access and completion message confirmed  
**Initial assessment:** 18 December 2026  
**Scope:** Authorised, isolated virtual lab; Kali Linux assessment workstation and Debian Linux target.

This report documents the findings, evidence, validation limits and recommended mitigations from my Dev lab. It is a portfolio summary rather than an exploitation walkthrough.

## Findings summary

| Finding | Indicative severity | Validation |
|---|---|---|
| Excessive sudo privileges | Critical | Privilege assessment and root identity confirmed |
| Authenticated local file inclusion (LFI) | High | Local account information disclosed to an authenticated web user |
| Plaintext configuration credential exposure | High | Exposure confirmed; credential reuse not established |
| Incorrect web document root | Medium | Application diagnostic page confirmed |
| Public PHP diagnostic information | Medium | Confirmed |
| Missing HttpOnly session cookie attribute | Low | Scanner observation; independent verification recommended |
| Directory indexing | Low | Confirmed |
| Broad NFS export access scope | Medium (provisional) | Export listing advertises three broad private-network ranges; effective mount access and file permissions not independently verified |

These are qualitative training-lab ratings rather than formal CVSS scores. The impact and likelihood of each finding would depend on the environment, configuration and access requirements.

## 1. Service discovery

Nmap identified SSH, two HTTP services (ports 80 and 8080), RPC and NFS. Service banners provided useful starting points for assessment. They are not proof that any particular CVE applies.

![Service discovery in the authorised lab](evidence/01-service-discovery.webp)

## 2. Web application assessment

The primary web application displayed a Bolt installation warning indicating an incorrect document root. The secondary HTTP service exposed PHP diagnostic information, including version and environment details.

**Web document root warning**

![Bolt application installation warning](evidence/02-web-document-root.webp)

**PHP diagnostic page**

![Public PHP diagnostic page](evidence/03-php-diagnostics.webp)

Gobuster and FFUF were both used for content discovery. Comparing the results helped distinguish consistent application resources from redirects, forbidden responses and noisy results. A successful HTTP response alone does not establish a security issue; the response content must be assessed in context.

<details>
<summary>Service and content discovery evidence — four screenshots</summary>

**Gobuster — primary HTTP service**

![Gobuster enumeration results for HTTP](evidence/04-gobuster-http.webp)

**Gobuster — secondary HTTP service**

![Gobuster enumeration results for the second HTTP service](evidence/05-gobuster-secondary-http.webp)

**FFUF — primary HTTP service**

![FFUF enumeration results for HTTP](evidence/06-ffuf-http.webp)

**FFUF — secondary HTTP service**

![FFUF enumeration results for the second HTTP service](evidence/07-ffuf-secondary-http.webp)

</details>

## 3. Information exposure and web vulnerabilities

### Directory indexing and exposed configuration

Directory indexing exposed internal application resources. A configuration file also disclosed plaintext credential fields. These credentials are redacted in the public evidence; the supplied evidence does not establish whether they were valid or reused.

![Directory listing excerpt](evidence/08-directory-index.png)

![Configuration excerpt with username and password redacted](evidence/09-configuration-redacted.png)

### Session cookie security

The scanner reported that the PHP session cookie was missing the HttpOnly attribute. This is a hardening issue: the flag helps prevent client-side scripts from reading the cookie. This observation should be checked independently before formal reporting; it does not, by itself, demonstrate session compromise.

![Scanner observation of missing HttpOnly flag](evidence/10-cookie-flag.png)

### Vulnerability research and local file disclosure

Public vulnerability research identified an authenticated local file inclusion issue related to BoltWire. The lab evidence showed that local Linux account information could be disclosed through the web application.

The resulting account records are not plaintext passwords or password hashes. This finding demonstrates improper access to local files, distinct from the credential exposure in the application configuration.

![Vulnerability research title excerpt](evidence/11-vulnerability-research.png)

![Local file disclosure result showing account metadata](evidence/12-file-disclosure.png)

Automated vulnerability matches were treated as research candidates, not confirmed vulnerabilities. Distribution security backports can make version-only assessments misleading.

## 4. Linux security and privilege assessment

An authenticated non-root SSH session was documented. Review of local permissions identified excessive sudo privileges, and final terminal evidence confirmed successful root access and the lab completion message.

The specific authentication-material acquisition process and privilege-escalation reproduction details are not included in the public report.

**Authenticated non-root session**

![Non-root authenticated session and identity confirmation](evidence/13-authenticated-access.png)

**Root identity and lab completion**

![Root identity and lab completion confirmation](evidence/14-root-confirmation.png)

## 5. NFS security assessment

### Export discovery and access scope

The follow-up assessment on 25 December 2026 documented an advertised NFS export scoped to three broad private-network ranges. While network restrictions are present, granting access across large address ranges can expose a share to more hosts than intended. Effective access should be validated against the intended client policy before a formal severity is assigned.

![NFS export listing showing broad private-network access scope; export name omitted](evidence/15-nfs-export-discovery.png)

### Mount troubleshooting

A captured mount attempt returned an error about applying filesystem table options. This is included as troubleshooting evidence, not as proof of a successful mount.

![Mount diagnostic showing the recorded error](evidence/16-nfs-mount-diagnostic.png)

### Directory contents and potential information exposure

A separate capture shows a listing in the intended mount directory, including ordinary files and a filename suggestive of sensitive authentication material. The sensitive filename is withheld from public evidence; no contents were inspected or reproduced in this report.

![Directory listing excerpt with sensitive filename redacted](evidence/17-nfs-directory-listing.png)

The directory listing alone does not prove that the NFS share was mounted at the time, that remote files were readable, or that any authentication material was valid or reused. A verified mount status and ownership/permission evidence would be required to substantiate those claims.

The practical security lesson is to restrict network file-sharing access to the smallest necessary set of clients, review shared content and its permissions, and avoid storing sensitive authentication material on broadly accessible shares.

## Recommended remediation

| Area | Recommendation |
|---|---|
| Web deployment | Configure the intended public document root; disable unnecessary directory indexing and restrict access to application internals. |
| Secrets management | Remove plaintext secrets from exposed resources; restrict configuration permissions and rotate affected credentials. |
| Local file inclusion | Update affected applications, validate requested resources against an explicit allowlist and enforce file-access boundaries. |
| Diagnostics | Remove or restrict diagnostic pages in production. |
| Session security | Apply HttpOnly and appropriate Secure and SameSite attributes; use HTTPS. |
| Linux privileges | Enforce least privilege, minimise sudo grants and monitor privileged activity. |
| NFS | Restrict exports to specifically authorised clients and required access modes; review effective file permissions and ownership, remove unnecessary sensitive material from shares, and verify access controls. Rotate any confirmed exposed authentication secrets. |
| Vulnerability management | Check package patch status against vendor and distribution advisories; validate scanner findings before assigning severity. |

## Lessons learned

- Systematic service discovery and cross-validation using multiple tools.
- Interpreting HTTP response codes alongside content and response characteristics.
- Distinguishing scanner observations, candidate vulnerabilities and confirmed findings.
- Understanding Linux filesystem paths, temporary files, quoting and permissions when troubleshooting.
- Recognising how excessive privileges granted to ordinary utilities can undermine least privilege.
- Assessing network file-sharing access scope and separating advertised exports, mount diagnostics and verified remote filesystem access.
- Documenting impact, validation limits and practical remediation with clearly labelled evidence.

## Evidence handling and authorisation

Seventeen screenshots or focused excerpts are included. Sensitive credential values, detailed reproduction payloads, unnecessary exploit references and authentication material have been omitted. Cropped excerpts preserve the original visible evidence rather than recreating it. Original captures remain private.

All testing was conducted within an authorised educational environment as part of TCM Security's PEH course.

[Back to the lab index](../README.md)
