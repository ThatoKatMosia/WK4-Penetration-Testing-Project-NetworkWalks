<div align="center">

# Web Application Security Assessment

### A hands-on penetration testing portfolio project

**By Thato Katleho Mosia** · NetworkWalks

[![Focus: Web App Security](https://img.shields.io/badge/FOCUS-Web%20App%20Security-0b7285?style=for-the-badge)](#assessment-highlights)
[![Methodology: OWASP WSTG](https://img.shields.io/badge/METHODOLOGY-OWASP%20WSTG-6741d9?style=for-the-badge)](#methodology-and-tools)
[![Portfolio Project](https://img.shields.io/badge/TYPE-Portfolio%20Project-2b8a3e?style=for-the-badge)](#project-overview)

**Turning security observations into clear, prioritized remediation.**

[Read the assessment summary](./SECURITY_ASSESSMENT_SUMMARY.md) · [Download the PDF](./SECURITY_ASSESSMENT_SUMMARY.pdf)

</div>

---

## Project overview

This project documents a web application security assessment, from reviewing application exposure and document protections to communicating practical remediation. It demonstrates a structured, evidence-led approach to identifying security risks and presenting them in a way that technical teams can act on.

The public materials are intentionally anonymized. They are a portfolio summary, **not** a complete assessment report or a statement about the current security of any system.

## Assessment highlights

| Area reviewed | Security takeaway |
| --- | --- |
| Backup and server exposure | Keep backups outside public web roots, restrict access, and disable directory browsing. |
| Sensitive document protection | Use current cryptographic protections and secure access controls; never rely on predictable shared passwords. |
| Document metadata | Remove unnecessary personal and internal technical details before documents are distributed. |

### From observation to action

The assessment translated these themes into clear defensive priorities:

1. **Reduce exposure:** protect backup storage and harden web-server configuration.
2. **Strengthen document security:** use modern protections and securely manage access to sensitive files.
3. **Minimize information leakage:** strip unnecessary metadata and add automated checks to document publishing workflows.

## Skills demonstrated

- Web application security testing and surface review
- Recognition of information exposure and security misconfiguration risks
- Review of document encryption and metadata handling
- Risk-focused technical writing and actionable remediation guidance
- Responsible handling and redaction of sensitive assessment evidence

## Methodology and tools

The report references the **OWASP Web Security Testing Guide (WSTG)** and **CVSS 3.1** for structured testing and risk communication. Tools documented in the assessment include:

`Kali Linux` · `Chrome / Firefox` · `qpdf` · `ExifTool`

## Explore the deliverables

| Deliverable | Description |
| --- | --- |
| [Security assessment summary (PDF)](./SECURITY_ASSESSMENT_SUMMARY.pdf) | A polished, downloadable overview of the anonymized assessment themes and remediation guidance. |
| [Security assessment summary (Markdown)](./SECURITY_ASSESSMENT_SUMMARY.md) | The same public-safe summary in a readable, accessible format. |

## Responsible publication

The original assessment was marked confidential. It, along with screenshots, target identifiers, personal or health information, credentials, and raw datasets, is intentionally **not** included here. This repository shares only general defensive lessons; remediation and retesting status are not established by the public summary.

---

<div align="center">

**Interested in application security and practical risk reduction?**

[Connect with Thato on GitHub](https://github.com/ThatoKatMosia)

</div>
