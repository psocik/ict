---
title: Sunhillo Sureline Vulnerabilities Exposed
date: 2026-12-10
categories: [SECURITY]
tags: [SUNHILLO,VULNERABILITIES,SECURITY,CISA]
---

## Sunhillo Sureline Vulnerabilities Exposed

**Date Published:** December 10, 2026  

Successful exploitation of these vulnerabilities could result in unauthenticated access, execution of arbitrary commands, and data exfiltration on the target device. The following versions of Sunhillo Sureline are affected: Sureline <9.1.5 (CVE-2026-105819, CVE-2026-112350, CVE-2026-112351, CVE-2026-112352, CVE-2026-119676, CVE-2026-91031). These issues impact critical infrastructure sectors within Transportation Systems deployed worldwide. 🚨

Sunhillo Sureline devices ship with a hard-coded secret used to compute the expected response to a challenge in the text-based technical support menu. Because the secret is a single static value identical across all firmware builds and devices, any user who can reach the menu, regardless of permission level, can compute the required response string and break out to an interactive shell running as root. This menu can be accessed through SSH, telnet, or serial console. 🔓

Sunhillo SureLine before 9.1.5 contains a path traversal vulnerability in the radarUpdater.cgi endpoint that allows unauthenticated remote attackers to read arbitrary files with root privileges due to missing authentication checks and insufficient sanitization of the filename parameter. Attackers can use directory traversal sequences to access sensitive files such as /etc/shadow, the web user database, the root SSH private key, and the device's TLS private key, leading to full system compromise. ⚠️

Additionally, Sunhillo SureLine before 9.1.5 contains an authentication bypass vulnerability that allows an unauthenticated remote attacker to impersonate any user with an active web session by forging a session cookie containing only a cleartext username with no random identifier or integrity protection. 

Sunhillo SureLine before 9.1.5 contains an OS command injection vulnerability in the networkDiag.cgi endpoint that allows an authenticated remote attacker with any web account to execute arbitrary commands as root by injecting shell metacharacters into the ipAddr or dnsAddr parameters. Furthermore, an attacker can execute arbitrary commands as root by placing a malicious configuration file on the target device, achieved either by uploading a malicious XML file through the web management application or by tricking an operator into importing a malicious configuration file. 

The affected product is also vulnerable to command injection as root through a vulnerable Common Gateway Interface script that can be exploited by an unauthenticated user. Sunhillo states that all vulnerabilities are patched in version 9.1.5 and recommends that users upgrade to address them. 

For more details, you can read the complete article here: [Read full article](https://www.cisa.gov/news-events/ics-advisories/icsa-26-344-05) 
