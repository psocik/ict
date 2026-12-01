---
title: ThreatLabz 2026 Report Routers, Cameras, and Decade-Old Bugs
date: 2026-11-30
categories: [TECHNOLOGY]
tags: [IOT,SECURITY,MALWARE,VULNERABILITIES]
---

## ThreatLabz 2026 Report: Routers, Cameras, and Decade-Old Bugs

The **internet of things (IoT)** and **operational technology (OT)** attack surface isn't diminishing; it's accelerating in lockstep with adoption. ThreatLabz blocked over **7.4 million IoT malware transactions** during the reporting period—from September 2025 through August 2026—a **53.8% year-over-year increase** in unique payload transactions. In October 2026, threat actors forced supermarket refrigeration systems across Europe into continuous defrost cycles, spoiling tens of millions of dollars in perishable food and exposing how quickly a digital OT compromise can turn into physical damage. 🚨

Several key trends emerged from this year's data:
- The **Mirai botnet** is bigger and more concentrated, accounting for **92.9%** of unique payloads.
- The device battleground is shifting, with **routers** topping device-targeted attacks at **69.7%**, while **cameras**, driven almost exclusively by **Hikvision exploitation**, rose to **23.9%**. Together, these make up over **93%** of all device-targeted attacks.
- **Command injection** remains the easiest avenue for attackers, driving **95.4%** of exploitation, with the oldest CVE exploited being **13 years old**, suggesting patching debt is the real story behind this year's growth.
- **Germany** emerged as the top IoT target, absorbing **22.5%** of all IoT attack activity in 2026—a **78.8% jump** over 2025, fueled by sustained campaigns against its industrial, chemical, and manufacturing base.
- **Manufacturing and Technology sectors** dominate industry targeting, accounting for over **74%** of all observed IoT malware attacks. **Finance & Insurance** also saw a sharp rise of **703.6% YoY**.

Despite first surfacing 10 years ago, **Mirai** remains the most dominant force in the IoT threat landscape. Mirai was responsible for a staggering **92.9%** of payloads—translating to **5,304,260 blocked IoT attacks**—far outweighing traffic from botnets **Gafgyt** and **Mozi**. Command injection remains the path of least resistance for attackers because it's easy, scalable, and delivers remote code execution on devices that are rarely patched or monitored; a single exploit against an exposed web interface can compromise thousands of identical devices at once. 

The concentration of exploitation around **Hikvision devices**, specifically **CVE-2021-36260**, suggests attackers are following the single largest, most exposed vendor footprint. **CVE-2022-29303**, a critical remote OS command injection vulnerability affecting **Contec SolarView Compact** solar-monitoring devices, is notable because it's OT/critical-infrastructure-adjacent, signaling attacker interest reaching into energy-monitoring infrastructure.

The oldest CVE in the dataset, **CVE-2013-3307 (Linksys)**, is **13 years old**. This is a patching/end of life (EOL) device problem as much as a new threat problem: any systems like these that are past their EOL dates are likely to be targeted eventually, supporting the need for their replacement. At the other end of the timeline, **CVE-2024-58314**, an authenticated command injection vulnerability (CVSS 8.8) in **ATCOM 100M IP Phone firmware**, was disclosed in December 2025 and weaponized fast once a public proof of concept appeared. Attackers are running both playbooks simultaneously, harvesting ancient, unpatched devices that should have been retired years ago, and racing to weaponize new disclosures within weeks of a PoC landing.

[Read full article](https://www.zscaler.com/blogs/security-research/threatlabz-2026-report-routers-cameras-and-decade-old-bugs-inside-2026-iot)