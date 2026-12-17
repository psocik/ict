---
title: Holiday Incident Response Planning and Security Updates
date: 2026-12-16
categories: [SECURITY]
tags: [HOLIDAY,INCIDENT RESPONSE,SECURITY PATCHES,ORACLE,ICLOUD,WORM]
---

## Holiday Incident Response Planning and Security Updates 🎉

Oracle's December 2026 Critical Security Patch Update (CSPU) has been released, containing **305 new security patches**. Among these, **110 patches** are specifically for Oracle Communications, with **90** of them potentially being remotely exploitable without authentication. Notably, the **CVSS 10.0 vulnerability** is identified as **CVE-2026-78662** in the Go crypto SSH component of Oracle Communications Unified Assurance.

Additionally, Mysk reports that **iOS 27.3** has reintroduced a regression where **iCloud Private Relay** leaks the device's real IP address through WebTransport. This issue was originally fixed in **iOS 26.6.1** and had remained resolved until **iOS 27.2.1**. The earlier problem allowed bypassing iCloud Private Relay when no compatible HTTP/3 relay was available, and the fix was to refuse the connection, forcing HTTP/3 to fall back to HTTP/2.

Furthermore, ESET Research has identified a self-spreading worm named **NemesIIS Autohunt**, which exploits the **NemesIIS vulnerability (CVE-2026-142748)** in internet-facing Microsoft IIS web servers. This worm appears to be more targeted, scanning specific parts of the internet as directed by its operators. Breach notifications have been issued for incidents caused by the NemesIIS vulnerability, prompting a call to action for organizations to check for systems that may have been overlooked and signs of exploitation.

In his ISC diary, Russell Eubanks raises a critical question regarding who is authorized to declare an incident and initiate containment measures that could impact business continuity, particularly during significant ransomware outbreaks. Johannes emphasizes the importance of addressing this incident response question before the holidays, including identifying who first-line SOC incident responders or analysts should contact. This is a crucial consideration that organizations need to resolve now or reflect on in the coming days.

For more details, you can read the complete article here: [Read full article](https://isc.sans.edu/podcastdetail/10220) 
