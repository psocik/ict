---
title: Ics Attacks
date: 2026-12-02
categories: [CYBERSECURITY]
tags: [ICS,CYBERATTACKS,INFRASTRUCTURE,TGR-STA-1128]
---

## Ics Attacks 🚨

We identified and analyzed a sustained campaign by a group we have identified as **TGR-STA-1128** (aka **CyberAv3ngers**, **Storm-0784**). This group targeted internet-exposed industrial control systems (ICS) for water, wastewater, and energy organizations in the U.S. and the UK.

Our research shows the group's evolution from highly visible human-machine interface (HMI) defacement to manipulation of safety controls. Actors rely on programmable logic controllers (PLCs) and other endpoints being internet-facing. When these devices are internet-facing, it enables unintended actors to manipulate control logic, alarms, and other operational functions.

We observed an OT intrusion campaign by TGR-STA-1128 targeting internet-exposed ICS in critical infrastructure in the U.S. water and wastewater systems and the UK energy sector. This campaign involved hands-on-keyboard interference with the control and safety logic that governs physical processes.

The attack pattern is notable because it relied only on PLCs being internet-facing. The actor identified internet-exposed PLCs. Once connected, the actor could extract device project files, modify and delete the project logic, including add-on instructions (AOIs), and manipulate the values presented on HMI as well as supervisory control and data acquisition (SCADA) displays.

Unlike earlier TGR-STA-1128 operations, recent threat activity marks a significant escalation from late-2023 opportunistic attacks that posted splash-screen defacements of OT systems with an ideological message. The actor now employs a methodical, multi-vendor campaign targeting internet-exposed devices across major manufacturers.

According to the CISA advisory CSA AA26-097A, the actors also modified and rewrote underlying control and safety logic. This degraded the alarm mechanisms and induced a loss of view and control, which poses serious physical safety consequences.

TGR-STA-1128 relies on a consistent set of servers leased from European VPS providers to stage and operate this campaign. We have identified a recurring provider footprint spanning several autonomous systems: **BelCloud** (AS44901), **Ultahost** (AS214036), **MivoCloud** (AS39798), **CDNEXT/Datacamp** (AS212238), **WorldStream** (AS49981), and **M247** (AS9009).

This infrastructure reflects deliberate, long-term pre-positioning rather than opportunistic activity. Within the BelCloud 88[.]80.150[.]0/24 block, the host 88[.]80.150[.]200 had been under the actor's control since January 2024, more than two years before the associated public advisory.

Our certificate analysis independently places actor activity on this block as early as February 2024. At least one node, 185[.]225.17[.]225 (MivoCloud), remains active as of late September and is tied to targeting port 44818.

TGR-STA-1128 transitioned from a single-vendor footprint into multi-vendor industrial control system tooling over the 18-month period of February 2025-August 2026. The attacks connected to exposed PLCs, likely via standard engineering workstation software suites rather than custom malware.

[Read full article](https://unit42.paloaltonetworks.com/cyberav3ngers-ics-attacks/) 
