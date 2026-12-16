---
title: Siemens COMOS Vulnerabilities and Recommendations
date: 2026-12-15
categories: [SECURITY]
tags: [SIEMENS,COMOS,VULNERABILITIES,SECURITY,PDFIUM]
---

## Siemens COMOS Vulnerabilities and Recommendations

**Date Published:** December 15, 2026  
**Source:** CISA  

Siemens COMOS is affected by multiple heap-based buffer overflows in the third-party component **PDFium**. An attacker could exploit these vulnerabilities to achieve arbitrary code execution by tricking a user into importing or opening a crafted PDF file. Siemens has released a new version for COMOS and recommends updating to the latest version. The following versions of Siemens COMOS are affected: COMOS < V10.6.2 (CVE-2026-2648, CVE-2026-4455, CVE-2026-6305, CVE-2026-6306, CVE-2026-6361).

### Reported Vulnerabilities
- **CVE-2026-2648**: A heap buffer overflow in PDFium in Google Chrome prior to 145.0.7632.109 that allowed a remote attacker to perform an out-of-bounds memory write via a crafted PDF file.
- **CVE-2026-4455**: A heap buffer overflow in PDFium in Google Chrome prior to 146.0.7680.153 that allowed a remote attacker to potentially exploit heap corruption via a crafted PDF file.
- **CVE-2026-6305** and **CVE-2026-6306**: Involve heap buffer overflows in PDFium in Google Chrome prior to 147.0.7727.101, which allowed a remote attacker to execute arbitrary code inside a sandbox via a crafted PDF file.
- **CVE-2026-6361**: A heap buffer overflow in PDFium in Google Chrome on Windows prior to 147.0.7727.101 that allowed a remote attacker who convinced a user to engage in specific UI gestures to execute arbitrary code inside a sandbox via a crafted PDF file.

All of these vulnerabilities share the relevant **CWE-122 Heap-based Buffer Overflow**.

### Recommendations
To address these issues, Siemens recommends updating to V10.6.2 or a later version. Users should also ensure that all files, particularly PDF documents, imported into or opened with COMOS originate from trusted sources and are transmitted over secure channels. As a general security measure, Siemens strongly recommends protecting network access to devices with appropriate mechanisms. To operate the devices in a protected IT environment, Siemens recommends configuring the environment according to Siemens' operational guidelines for Industrial Security and following the recommendations in the product manuals.

Siemens ProductCERT reported these vulnerabilities to CISA.

[Read full article](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-07)  

🚀 Stay safe and keep your systems updated!