---
title: From Edge Appliances to Fileless Windows Residency - PLUME CASTLE Deploys FLASHHILL Bootkit and COLDSTART Memory-Only Framework
date: 2026-12-10
categories: [CYBERSECURITY]
tags: [PLUME CASTLE,CYBER ESPIONAGE,MALWARE,SECURITY,MICROSOFT SHAREPOINT]
---

## From Edge Appliances to Fileless Windows Residency

**PLUME CASTLE** has deployed the **FLASHHILL Bootkit** and **COLDSTART** memory-only framework, marking a significant evolution in cyber espionage techniques. 🚀

Between July 2025 and July 2026, the **Google Threat Intelligence Group (GTIG)** and **Mandiant Consulting** investigated a series of intrusions attributed to the suspected **People's Republic of China (PRC)**-nexus cyber espionage cluster known as PLUME CASTLE (previously tracked as UNC6851). These intrusions targeted various sectors, including telecommunications and aerospace, across North America and Europe. The group's sophisticated methods and long-term access indicate a focus on intelligence gathering rather than financial gain. 

### Key Findings:
- PLUME CASTLE engineered a custom, cross-platform malware ecosystem that operates at the **FreeBSD bootloader level** on **Citrix NetScaler** perimeter appliances, evading conventional endpoint detection and response (EDR) controls. 
- On Windows servers, the threat actor primarily operated in volatile process memory, allowing them to evade detection.
- The group exploited a **Microsoft SharePoint** authentication bypass vulnerability (CVE-2026-56164) as a zero-day in May 2026, facilitating fileless access to compromised SharePoint servers.

### Technical Details:
- Following a suspected NetScaler vulnerability, PLUME CASTLE deployed the **FLASHHILL bootkit**, which re-infects the volatile RAM root filesystem on boot with a PHP webshell and other malicious components. 
- They also installed **WINDHILL** as a malicious Apache module and utilized **REGEORG.NEO** tunneling scripts to proxy external traffic into backend servers, masking their activities.
- PLUME CASTLE exploited vulnerabilities affecting Microsoft SharePoint servers to execute code directly in the web server's memory, leading to the deployment of the **COLDSTART** framework.

### Conclusion:
The activities of PLUME CASTLE highlight the evolving landscape of cyber threats, emphasizing the need for robust security measures to counteract sophisticated attacks. 

For more detailed insights, [Read full article](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework) 
