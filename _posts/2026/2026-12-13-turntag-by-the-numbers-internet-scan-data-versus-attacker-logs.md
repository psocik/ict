---
title: Turntag By The Numbers Internet Scan Data Versus Attacker Logs
date: 2026-12-13
categories: [CYBERSECURITY]
tags: [TURNTAG,INTERNET SCAN,ATTACKER LOGS,CYBERSECURITY,ICS]
---

## Turntag By The Numbers: Internet Scan Data Versus Attacker Logs

On December 9, Dragos published a report on the tooling used to tamper with these systems during the July attacks, dubbing it **"TURNTAG,"** the tenth known ICS-specific malware. Censys researchers obtained TURNTAG scripts, logs, and data associated with the July attacks and have analyzed them against our dataset to better understand the actual impact compared with the actor's claims and other public reporting. 🚀

The July attacks came in two waves: the first targeted Rockwell's MicroLogix 1100 and 1400 controllers (July 26-27), and the second targeted Rockwell CompactLogix controllers (July 28-31). The first wave, carried out against MicroLogix controllers, put the PLC in program mode and stopped control logic, erased memory, set or changed device passwords, and changed device IPs, resulting in a loss of visibility and, in some cases, function. The second wave of attacks targeted CompactLogix controllers and wrote new tag values to PLCs, set alarm-silence and bypass flags, changed pump and valve commands, and changed alarm notification recipient contact information.

Throughout 2026, global exposure of the affected MicroLogix and CompactLogix device families have each fallen by roughly half, though they followed different trajectories. CompactLogix devices were on a downward trajectory beginning in April, with a **49.7%** total decline from January to December. In contrast, MicroLogix controller exposure was relatively steady until the July attacks, then dropped **26.7%** from July to August alone, leading to a total decline of **52.1%** by December.

Given the nature of files shared by the actor—target IP addresses, attack logs, and other target host metadata—Censys was able to assess their data against our own ground truth Internet scan data. Actor view: **1,551 logs** of **1,932** listed targets record a PLC serial number. Censys view: Censys recorded the same serial number at the same IP address for all **1,551**. 

Actor view: No timestamps on logs from the first wave. Censys view: Over **500** of the first-wave PLCs stopped answering at their logged addresses for at least five days, starting July 28 or 29. Censys last saw them before that gap on July 26 or 27. By December, **128** of those had reappeared at the same address. 

Actor view: No explicit controller model name in logs. Censys view: Censys identified **300** of the **305** target devices, and all are CompactLogix controllers. 

Actor view: "Over **1,480** Allen-Bradley MicroLogix Programmable Logic Controllers (PLCs) across more than **40** US states...." Censys view: **1,197** of the **1,482** successfully targeted controllers in the first wave are in the U.S.; **235** of the **305** addresses from the second wave are in the US, **39** are in Canada, and **27** are in **12** other countries. Based on the Censys view of these questions, the data shared in the Telegram channel appears to be real telemetry data of attacks carried out against real PLCs.

Dragos assessed with low confidence that the tooling, along with some of the tag values and configurations, may have been written with LLM assistance. Following our own review of the code, logs, and other data, we believe it is possible that AI assistance was used for code generation. While this particular attack and tooling did not lead to a broad catastrophe, it should serve as a loud warning for those responsible for protecting critical infrastructure and other industrial systems. ICS attack tactics and knowledge once thought to be limited to APTs or nation-state actors may become more accessible through the proliferation of AI tooling and, as with so many things in cybersecurity today, it may happen quickly. ⚠️

[Read full article](https://censys.com/blog/turntag-by-the-numbers-internet-scan-data-versus-attacker-logs/) 