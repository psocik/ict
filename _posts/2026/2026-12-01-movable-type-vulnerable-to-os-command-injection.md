---
title: Movable Type Vulnerable to OS Command Injection
date: 2026-12-01
categories: [SECURITY]
tags: [MOVABLE TYPE,VULNERABILITY,OS COMMAND INJECTION,SIX APART]
---

## Movable Type Vulnerable to OS Command Injection

**Source:** Japan Vulnerability Network  
**Date Published:** December 1, 2026  

Movable Type, provided by Six Apart Ltd., contains a critical OS command injection vulnerability. This vulnerability is identified as JVN#73624238 and CVE-2026-125615, categorized as OS command injection (CWE-78). The vulnerability has been assigned a CVSS score of 4.0 with a Base Score of 9.3, and a CVSS 3.0 score with a Base Score of 9.8. If a remote unauthenticated attacker sends a specially crafted request to `mt-wizard.cgi`, arbitrary OS commands may be executed.  

### Affected Versions  
Movable Type versions 9.3.1 and earlier (9.3.x series, including Advanced), 9.0.11 and earlier (9.0.x series, including Advanced), and 8.8.7 and earlier (8.8.x series, including Advanced) are affected. Additionally, Movable Type Premium versions 9.3.1 and earlier (9.3.x series, including Advanced Edition), 9.0.11 and earlier (9.0.x series, including Advanced Edition), and 2.19 and earlier (MT8 series, including Advanced Edition) are also vulnerable.  

### Recommended Actions  
To address this vulnerability, users should apply the appropriate updates as provided by the developer. The following versions that contain fixes for this vulnerability have been released:  
- Movable Type 9.3.2 (9.3.x series, including Advanced)  
- Movable Type 9.0.12 (9.0.x series, including Advanced)  
- Movable Type 8.8.8 (8.8.x series, including Advanced)  

For Movable Type Premium, updated versions include:  
- Movable Type 9.3.2 (9.3.x series, including Advanced Edition)  
- Movable Type 9.0.12 (9.0.x series, including Advanced Edition)  
- Movable Type 2.20 (MT8 series, including Advanced Edition)  

Alternatively, applying the following workaround can mitigate the impact of the vulnerability: **Delete `mt-wizard.cgi`.**  

Six Apart Ltd. reported this vulnerability to JPCERT/CC to notify users of its solution through JVN. JPCERT/CC and Six Apart Ltd. coordinated under the Information Security Early Warning Partnership.

[Read full article](https://jvn.jp/en/jp/JVN73624238/)  
