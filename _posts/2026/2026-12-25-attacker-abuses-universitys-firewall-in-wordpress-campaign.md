---
title: Attacker Abuses University's Firewall in WordPress Campaign
date: 2026-12-25
categories: [CYBERSECURITY]
tags: [CYBERSECURITY,WORDPRESS,FIREWALL,ATTACK,VULNERABILITIES]
---

## Attacker Abuses University's Firewall in WordPress Campaign

Cybersecurity researchers have disclosed details of a large-scale campaign in which a threat actor used a firewall belonging to an Indonesian university's network as attack infrastructure to target WordPress websites. 🚨

The addresses 103.69.197[.]43 and 103.69.197[.]44 belong to an Indonesian university network and are one FreeBSD-based OPNsense firewall. From December 22, 2026, the firewall served the operator's working directory, web shell payloads, and callback listeners.

More than **351,000 websites** are said to have been scanned in a single operation targeting the **Drag and Drop Multiple File Upload for Contact Form 7** plugin for WordPress, followed by **54,029 websites** for **Forminator** and **24,995 websites** for **File Manager**.

At a high level, the attack is designed to find WordPress sites running vulnerable plugins, exploit weaknesses in how those plugins handle file uploads, and use them to gain a foothold and deploy a web shell named **Alfa Team** for persistent remote access. 🔍

In the final stage, details of the compromised site are sent to the operator through **Telegram**. According to data from Censys, the attacker managed to successfully establish a web shell on six websites associated with five organizations, including a DNA testing company, a workplace consulting firm, a science communication project, a software company (with two demo sites), and one Ukrainian site.

The attacker's toolkit references **14 vulnerabilities** disclosed in 2026, as well as attacks targeting plugins without assigned CVEs. Each attack sends unauthenticated requests to a public plugin endpoint. 

The operation surfaced after the attack surface management platform discovered **1,103 publicly accessible files** belonging to the attacker, including **424 Python scripts**, **50 shell scripts**, **15 compiled scanners**, web shell payloads, target lists, and records of successful compromises.

The tooling, Censys noted, has some hallmarks of an **artificial intelligence (AI)-assisted operation**, with seven of the attacker's 15 compiled scanners referencing a temporary path associated with **OpenCode**, an open-source AI coding agent.

Exactly who is behind the campaign is not known. However, build paths name an Apple macOS workstation user "/Users/alireza/anbar/" and a server path "/root/anbar/." An archive created by the operator on December 22, 2026, records a clock offset of UTC+03:30, which overlaps with the **Iran Standard Time (IRST)**.

Additionally, the disclosure coincides with the discovery of an AI-augmented intrusion campaign targeting U.S. policy organizations, defense-related research institutions, and organizations involved in cross-strait affairs between July 22 and October 26, 2026.

The activity, codenamed **Cinnabar Starling** by Acronis Threat Research Unit (TRU), is believed to be aligned with **Chinese strategic intelligence** interests, given the targeting patterns and Chinese-language operational tooling.

The operator's exposed staging server hosted two AI-driven penetration testing platforms: **CyberStrike AI (CSAI)** and **Xalgorix**. The defining aspect of the operation is the use of AI for reconnaissance, vulnerability assessment, and vulnerability-specific exploitation attempts, while maintaining operational control over target selection, task management, and review of agent output.

**Cinnabar Starling** demonstrates how threat actors can integrate publicly available AI-driven security testing platforms into their offensive operations. 

[Read full article](https://thehackernews.com/2026/12/attacker-abuses-universitys-firewall-in.html)