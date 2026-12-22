---
title: Apache Patches Max-Severity Traffic Server Bugs That Could Expose Protected Resources
date: 2026-12-21
categories: [SECURITY]
tags: [APACHE,TRAFFIC-SERVER,VULNERABILITIES,SECURITY,UPDATES]
---

## Apache Patches Critical Vulnerabilities 🚨

Apache has addressed **39 vulnerabilities** in Traffic Server, with **two** of them receiving a maximum severity score of **10**. Among these, five are labeled as **important**, while 33 are classified as moderate, and one is low.

### Key Vulnerabilities
1. **CVE-2026-150543**: This issue affects ATS versions **10.2.0 to 10.2.1**. It involves access rules related to client IP addresses, where Apache Traffic Server skips IP-based remap ACL rules, allowing unauthorized access to protected resources. The advisory states: "Remap ACLs fail open when the PLUGIN subject has no verified client address."

2. **CVE-2026-150577**: Another critical flaw, this HTTP request smuggling vulnerability affects ATS versions **9.2.15 to 9.2.16**, **10.1.4 to 10.1.5**, and **10.2.0 to 10.2.1**. It mishandles requests with two `Transfer-Encoding: chunked` headers, treating the request as having no body and misinterpreting the actual body as new requests.

### Additional Vulnerabilities
- **CVE-2026-150536**: Scores **9.3** and is another smuggling bug where ATS misinterprets a crafted header as a trusted one.
- Other important flaws include **CVE-2026-150534** (buffer overflow) and **CVE-2026-150582** (bypass of the ip_allow method ACLs).

### Recommendations
The affected versions range from **9.0.0 to 10.2.1**. Users are urged to upgrade promptly to **9.2.17** and **10.2.2**. For those on the **10.2 branch**, the advisory recommends upgrading to **10.2.2 or later versions**.

For more details, read the full article here: [Read full article](https://securityaffairs.com/206122/security/apache-patches-max-severity-traffic-server-bugs-that-could-expose-protected-resources.html) 
